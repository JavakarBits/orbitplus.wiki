<html>
<body>
<!--StartFragment--><html><head></head><body><p>I’ll use the intended topology—<code>orbitplus.tripdetails.refresh.worker</code>—rather than inferring state from the screenshots. Paste the following into the project wiki.</p>
<hr>
<h1>OrbitPlus TripDetails Refresh Worker</h1>
<h2>Overview</h2>
<p><code>orbitplusworker</code> consumes proactive TripDetails refresh messages from RabbitMQ, retrieves TripDetails data from Bits, sends the raw Bits response to OrbitPlus, and acknowledges the RabbitMQ message only after a successful terminal outcome.</p>
<pre><code class="language-text">RabbitMQ
  → orbitplusworker
  → Bits Service
  → OrbitPlus TripDetails API
  → RabbitMQ ACK
</code></pre>
<p>For terminal processing failures, the Worker reports the failure to the OrbitPlus DLQ API. RabbitMQ DLX/DLQ queues are not used by this design.</p>
<h2>RabbitMQ Topology</h2>
<p>RabbitMQ topology is provisioned and managed outside the Worker. The Worker only verifies that the configured queue and exchange already exist; it does not create queues, exchanges, bindings, or dead-letter settings.</p>
<pre><code class="language-text">Exchange:    tripdetails.refresh
Type:        direct
Routing key: tripdetails.refresh
Queue:       orbitplus.tripdetails.refresh.worker
</code></pre>
<p>The queue must be durable and priority-enabled:</p>
<pre><code class="language-text">x-max-priority = 10
</code></pre>
<p>The <code>x-max-priority</code> value must be configured as a numeric/integer queue argument.</p>
<h2>Message Priority</h2>
<p>Priority is configured on each published RabbitMQ message.</p>
<pre><code class="language-text">priority = 10  High-priority refresh
priority = 1   Periodic refresh
</code></pre>
<p>For the strongest high-priority-first behavior, use:</p>
<pre><code class="language-env">RABBITMQ_PREFETCH=1
WORKER_CONCURRENCY=1
</code></pre>
<p>RabbitMQ delivers a ready priority <code>10</code> message before a ready priority <code>1</code> message in the same queue. It cannot interrupt a periodic message that the Worker already received and started processing.</p>
<h2>RabbitMQ Message Contract</h2>
<p>All messages require:</p>
<pre><code class="language-json">{
  "actionType": "search",
  "referenceId": "178a22ea6df5",
  "operatorCode": "bits"
}
</code></pre>
<p><code>referenceId</code> is operationally required for OrbitPlus DLQ reporting.</p>
<h3><code>search</code></h3>
<pre><code class="language-json">{
  "actionType": "search",
  "referenceId": "178a22ea6df5",
  "operatorCode": "bits",
  "fromCode": "STF17D51",
  "toCode": "STF17D52",
  "tripDate": "2026-08-20"
}
</code></pre>
<h3><code>searchbusmap</code></h3>
<pre><code class="language-json">{
  "actionType": "searchbusmap",
  "referenceId": "178a22ea6df5",
  "operatorCode": "bits",
  "fromCode": "STF17D51",
  "toCode": "STF17D52",
  "tripDate": "2026-08-20"
}
</code></pre>
<h3><code>busmap</code></h3>
<pre><code class="language-json">{
  "actionType": "busmap",
  "referenceId": "178a22ea6df5",
  "operatorCode": "bits",
  "tripCode": "TRIP_12345",
  "fromStationCode": "STF17D51",
  "toStationCode": "STF17D52",
  "travelDate": "2026-08-20"
}
</code></pre>
<h2>Bits Fetch Routes</h2>

Action | Bits route
-- | --
search | /busservices/api/3.0/json/{operatorCode}/{username}/{apiToken}/search/{fromCode}/{toCode}/{tripDate}
busmap | /busservices/api/3.0/json/{operatorCode}/{username}/{apiToken}/busmap/{tripCode}/{fromStationCode}/{toStationCode}/{travelDate}
searchbusmap | /busservices/api/3.0/json/{operatorCode}/{username}/{apiToken}/search/busmap/{fromCode}/{toCode}/{tripDate}


<p>The Worker currently performs one normal TripDetails processing attempt. It does not contain an intentional normal-ingestion retry loop.</p>
<h2>Runtime Configuration</h2>
<p>Example PowerShell environment configuration:</p>
<pre><code class="language-powershell">$env:APP_ENV = "development"

$env:RABBITMQ_URL = "amqp://localhost:5672"
$env:RABBITMQ_QUEUE = "orbitplus.tripdetails.refresh.worker"
$env:RABBITMQ_EXCHANGE = "tripdetails.refresh"
$env:RABBITMQ_ROUTING_KEY = "tripdetails.refresh"
$env:RABBITMQ_USERNAME = "&lt;rabbitmq-username&gt;"
$env:RABBITMQ_PASSWORD = "&lt;rabbitmq-password&gt;"
$env:RABBITMQ_PREFETCH = "1"

$env:BITS_BASE_URL = "https://bits.example.com"

$env:ORBITPLUS_URL = "http://localhost:8082"
$env:ORBITPLUS_BEARER_TOKEN = "&lt;orbitplus-worker-token&gt;"

$env:WORKER_CONCURRENCY = "1"
$env:WORKER_HTTP_TIMEOUT = "15s"

$env:HEALTH_API_HOST = "0.0.0.0"
$env:HEALTH_API_PORT = "8083"
</code></pre>
<p>Start the Worker from the module root:</p>
<pre><code class="language-powershell">go run ./cmd/orbitplusworker
</code></pre>
<h2>Security Rules</h2>
<ul>
<li>Never put Bits credentials, passwords, tokens, or secrets in RabbitMQ messages.</li>
<li>Never log authorization headers, request URLs containing credentials, or raw secrets.</li>
<li>Store RabbitMQ and OrbitPlus credentials in environment variables, mounted secret files, or an approved secret manager.</li>
<li>Treat <code>referenceId</code> as an idempotency identifier in OrbitPlus, because an accepted request followed by a RabbitMQ ACK failure can result in redelivery.</li>
<li>Driver, vehicle, GPS, and contact-data callback integrations are separate from this Worker’s TripDetails refresh scope and must have their own authenticated contracts and privacy review.</li>
</ul>
<h2>Validation</h2>
<p>Run the project test suite:</p>
<pre><code class="language-powershell">go test ./...
</code></pre>
<p>The Worker should log readiness after successfully connecting to RabbitMQ and verifying the externally provisioned queue and exchange:</p>
<pre><code class="language-text">INFO tripdetails refresh worker marked ready
</code></pre>
</body></html><!--EndFragment-->
</body>
</html>