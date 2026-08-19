Use this as wiki content:

```markdown
# OrbitPlus Master

OrbitPlus Master is a Go HTTP microservice that receives Orionmax inventory events, queues Worker jobs, tracks queue lifecycle status, receives TripDetails results, and serves cached/persisted TripDetails data.

## Main responsibilities

- Receive Orionmax inventory events.
- Convert supported activities into Worker queue jobs.
- Publish queue jobs through RabbitMQ.
- Track queue status in Cassandra `queue_metrix`.
- Receive Worker TripDetails responses.
- Store Search metadata in Cassandra and TripDetails JSON in Dragonfly.
- Run periodic refresh jobs for configured and stale routes.
- Provide a protected operational UI for queue metrics and tables.
- Accept DLQ notifications and mark failed jobs as `DEAD`.

## Runtime configuration

| Environment variable | Default | Description |
|---|---:|---|
| `APP_ENV` | `development` | Runtime environment |
| `MASTER_API_PORT` | `8082` | HTTP port |
| `ORBITPLUS_UI_ACCESS_TOKEN` | — | Access token for the OrbitPlus UI |
| `PERIODIC_REFRESH_INTERVAL` | disabled | Periodic scheduler interval, for example `10m` |
| `CASSANDRA_HOSTS` | — | Cassandra host list |
| `CASSANDRA_PORT` | `9042` | Cassandra port |
| `CASSANDRA_KEYSPACE` | — | Cassandra keyspace |
| `DRAGONFLY_ADDRESS` | — | Dragonfly address |
| `RABBITMQ_URL` | — | RabbitMQ connection URL |
| `RABBITMQ_EXCHANGE` | — | RabbitMQ exchange |

## Cassandra table provisioning

OrbitPlus Master does **not** create Cassandra tables automatically at startup.

Create the required tables manually before starting the service:

```powershell
cqlsh
```

Then run:

```text
scripts/create_trip_details_metadata_tables.cql
```

Required tables include:

```text
trip_details_metadata_by_route
trip_details_metadata_by_schedule
queue_metrix
periodic_refresh_routes
```

## APIs

### Receive TripDetails

```http
POST /api/tripdetails
Content-Type: application/json
```

Example payload:

```json
{
  "referenceId": "ed1a859fee57",
  "actionType": "search",
  "operatorCode": "bits",
  "fromCode": "STF17D52",
  "toCode": "STF17D51",
  "tripDate": "2026-08-20",
  "orbitResponse": {
    "status": 1,
    "data": [
      {
        "tripCode": "2N38731S260820D",
        "tripStageCode": "2N38731S260820D2T1",
        "travelDate": "2026-08-20",
        "fromStation": {
          "code": "STF17D52"
        },
        "toStation": {
          "code": "STF17D51"
        }
      }
    ]
  }
}
```

Success response:

```json
{
  "status": 1,
  "message": "Trip details received successfully"
}
```

Error responses:

| Status | Response | Reason |
|---|---|---|
| `400` | `{"status":0,"message":"Invalid trip details JSON"}` | Invalid, empty, or multiple JSON values |
| `500` | `{"status":0,"message":"Internal server error"}` | Body-read, persistence, cache, Cassandra, or lifecycle update failure |

### Receive Orionmax inventory event

```http
POST /api/orionmax/inventory/events?activity_type=daily-job
Content-Type: application/json
```

Example payload:

```json
{
  "activity_type": "daily-job",
  "data": [
    {
      "refid": "ed1a859fee57",
      "doj": "2026-09-04 00:00:00",
      "source": "STF2CD129",
      "destination": "ST1984513H",
      "operatorcode": "aonetrans",
      "schedulecode": "NA"
    }
  ],
  "zone": "r3bits"
}
```

### Report a Worker DLQ failure

A Worker/DLQ consumer should call this API after RabbitMQ moves a message to the DLQ.

```http
POST /orbitplus/api/tripdetails/dlq
Content-Type: application/json
```

Example payload:

```json
{
  "referenceId": "ed1a859fee57",
  "failureMessage": "Worker could not process the searchbusmap job after retry attempts"
}
```

Success response:

```json
{
  "status": 1,
  "message": "Trip details dead-lettered successfully"
}
```

The API updates the matching `queue_metrix` row:

```text
queue_status = DEAD
dead_lettered_at = current UTC time
failure_message = supplied failureMessage
updated_at = current UTC time
```

### Health check

```http
GET /health
```

## Supported Orionmax activity types

| Activity type | Worker action type |
|---|---|
| `daily-job` | `searchbusmap` |
| `manual-refresh` | `searchbusmap` |
| `notify-schedule` | `searchbusmap` |
| `shift` | `searchbusmap` |
| `push_trip_info` | `searchbusmap` |
| `quick-fare-change` | `search` |
| `dp-fare-change` | `search` |
| `fare-change` | `search` |
| `not-travel` | `search` |
| `service_inactive` | `search` |
| `ticket-tentative-block-cancel` | `busmap` |
| `block-release` | `busmap` |
| `seat-block-release` | `busmap` |
| `phone-ticket-cancel` | `busmap` |
| `vsd_toggle` | `busmap` |
| `no_show` | `busmap` |
| `ticket-cancel` | `busmap` |

Unknown activity types are rejected and are not queued.

## Worker payload formats

### Search and SearchBusMap

```json
{
  "referenceId": "ed1a859fee57",
  "operatorCode": "aonetrans",
  "actionType": "searchbusmap",
  "fromCode": "STF2CD129",
  "toCode": "ST1984513H",
  "tripDate": "2026-09-04"
}
```

### BusMap

For `busmap` activities, Master resolves the trip code from schedule metadata before publishing.

```json
{
  "referenceId": "ed1a859fee57",
  "operatorCode": "aonetrans",
  "actionType": "busmap",
  "tripCode": "2N38731S260904D",
  "fromStationCode": "STF2CD129",
  "toStationCode": "ST1984513H",
  "travelDate": "2026-09-04"
}
```

## Queue lifecycle

Every queued job is tracked in `queue_metrix`.

| Status | Meaning |
|---|---|
| `RECEIVED` | Master accepted the event and created the lifecycle record |
| `QUEUED` | RabbitMQ publish completed |
| `COMPLETED` | Master received and persisted the Worker TripDetails response |
| `DEAD` | Job creation, publish, persistence, or DLQ notification failed |

The `referenceId` is the correlation key between Orionmax, RabbitMQ, Worker, TripDetails responses, DLQ notifications, and `queue_metrix`.

## Periodic refresh flow

The periodic scheduler is enabled only when:

```text
PERIODIC_REFRESH_INTERVAL
```

is configured, for example:

```powershell
$env:PERIODIC_REFRESH_INTERVAL="10m"
```

Each scheduler cycle performs the following steps:

1. Reads active routes from `periodic_refresh_routes`.
2. Queues every active route using `searchbusmap`.
3. Reads `trip_details_metadata_by_route`.
4. Groups metadata by:

   ```text
   operator_code + travel_date + from_station_code + to_station_code
   ```

5. Finds routes whose latest `updated_at` is older than one hour.
6. Skips routes already present in `periodic_refresh_routes`, including inactive routes.
7. Queues each missing stale route using `searchbusmap`.
8. Inserts each successfully published stale route into `periodic_refresh_routes` with:

   ```text
   ticket_count = 0
   is_active = true
   ```

The scheduler writes detailed logs for scheduler startup, each tick, route counts, stale-route discovery, queue publication, lifecycle tracking, failures, and cycle completion.

## Operational UI

After configuring `ORBITPLUS_UI_ACCESS_TOKEN`, open:

```text
http://localhost:8082/orbitplus/
```

Available protected pages:

```text
/orbitplus/reports/queue-jobs
/orbitplus/tables
/orbitplus/tables/periodic-refresh-routes
/orbitplus/tables/route-metadata
/orbitplus/tables/schedule-metadata
```

## Current limitation

`SEARCHBUSMAP` jobs can be queued, but the current TripDetails persistence path logs `SEARCHBUSMAP_TODO` and does not persist the returned response. Search responses are the primary source for rows in:

```text
trip_details_metadata_by_route
```

This table is used by the periodic stale-route discovery flow.
```

