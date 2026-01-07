# Applied Metrics in IshmaelPHP

This document explains *applied, honest performance measurement* in IshmaelPHP.
The goal is **education**, not marketing benchmarks.

---

## 1. Philosophy of These Metrics

These benchmarks are designed to:

* Show **where framework cost actually lives**
* Distinguish **cold start** vs **warm execution**
* Teach developers **how to measure correctly**
* Avoid misleading “requests per second” claims

No web server, no PHP-FPM, no network — just PHP execution cost.

---

## 2. Basic Metric: Single Cold Execution

### File: `metrics_basic.php`

```php
<?php

use Ishmael\Core\Http\Request;
use Ishmael\Core\Http\Response;
use Modules\Home\Controllers\HomeController;

require 'vendor/autoload.php';

$start = microtime(true);

$request = new Request('GET', '/');
$response = new Response();

$controller = new HomeController();
$response = $controller->index($request, $response);

$end = microtime(true);

echo "Execution time: " . ($end - $start) . " seconds\n";
echo "Peak memory usage: " . (memory_get_peak_usage() / 1024) . " KB\n";
```

### What This Measures

* Composer autoload
* Opcode compilation
* Controller construction
* Request / response creation
* Controller method execution

This is effectively a **cold start** measurement.

### What Can Be Learned

* Startup cost of the framework
* Memory footprint of a minimal request
* Impact of autoloading and first execution

---

## 3. Integrated Metric: Warm Execution Average

### File: `metrics_integrated.php`

```php
<?php

use Ishmael\Core\Http\Request;
use Ishmael\Core\Http\Response;
use Modules\Home\Controllers\HomeController;

require 'vendor/autoload.php';

$iterations = 100;
$totalTime = 0;
$peakMemory = 0;

for ($i = 0; $i < $iterations; $i++) {
    $start = microtime(true);

    $controller = new HomeController();
    $request = new Request('GET', '/');
    $response = new Response();
    $controller->index($request, $response);

    $totalTime += microtime(true) - $start;
    $peakMemory = max($peakMemory, memory_get_peak_usage());
}

$averageSeconds = $totalTime / $iterations;
$averageMilliseconds = $averageSeconds * 1000;

echo "Average execution time: {$averageSeconds} seconds\n";
echo "Average execution time: {$averageMilliseconds} ms\n";
echo "Peak memory usage during iterations: " . ($peakMemory / 1024) . " KB\n";
```

This measures **steady-state performance** once classes and caches are loaded.

---

## 4. Running the Metrics

### Bash Script Example

```bash
#!/bin/bash

echo "Running basic metrics..."
php metrics_basic.php

echo ""
echo "Running integrated metrics..."
php metrics_integrated.php
```

---

## 5. Interpreting Results

These tests were run on an old Dell Workstation with Dual Xenon 1.67kHz processors and 32GB RAM. A capable machine but not a speed machine.

**Cold test output example:**

```bash
Execution time: 0.0055971145629883 seconds
Peak memory usage: 685.8984375 KB
```

**Integrated iterated test example:**

```bash
Average execution time: 5.673885345459E-5 seconds
Average execution time: 0.05673885345459 ms
Peak memory usage during iterations: 686 KB
```

> **Note:** The cold start (~5.6 ms) is much slower than the warm average (~0.056 ms) because the cold test includes autoloading and initial setup. Subsequent iterations benefit from warmed-up memory and opcode cache.

Hardware differences will change absolute values, but the pattern is consistent.

---

## 6. Enhancing Realism: Controller Work

### Suggested Additional Method

Add the following method to `HomeController`. It performs a simple computation:

```php
public function compute(): Response
{
    $sum = 0;
    for ($i = 0; $i < 1000; $i++) {
        $sum += sqrt($i);
    }

    return Response::json(['result' => $sum]);
}
```

---

## 7. Metrics for `compute()` Method

### Basic Cold Execution: `metrics_compute_basic.php`

```php
<?php

use Modules\Home\Controllers\HomeController;
use Ishmael\Core\Http\Request;
use Ishmael\Core\Http\Response;

require 'vendor/autoload.php';

$start = microtime(true);

$controller = new HomeController();
$response = $controller->compute();

$end = microtime(true);

echo "Execution time: " . ($end - $start) . " seconds\n";
echo "Peak memory usage: " . (memory_get_peak_usage() / 1024) . " KB\n";

// Optional: show result for verification
$data = $response->getBody();
echo "Response body: {$data}\n";
```

### Integrated Iterated Test: `metrics_compute_integrated.php`

```php
<?php

use Modules\Home\Controllers\HomeController;

require 'vendor/autoload.php';

$iterations = 100;
$totalTime = 0;
$peakMemory = 0;

for ($i = 0; $i < $iterations; $i++) {
    $controller = new HomeController();

    $start = microtime(true);
    $response = $controller->compute();
    $totalTime += microtime(true) - $start;
    $peakMemory = max($peakMemory, memory_get_peak_usage());
}

$averageSeconds = $totalTime / $iterations;
$averageMs = $averageSeconds * 1000;

echo "Average execution time: {$averageSeconds} seconds\n";
echo "Average execution time: {$averageMs} ms\n";
echo "Peak memory usage during iterations: " . ($peakMemory / 1024) . " KB\n";
```

Run them:

```bash
php metrics_compute_basic.php
php metrics_compute_integrated.php
```
**Cold test output example:**

```bash
Execution time: 0.0070037841796875 seconds
Peak memory usage: 686.046875 KB
Response body: {"result":21065.833110879048}
```

**Integrated iterated test example:**

```bash
Average execution time: 0.0001187539100647 seconds
Average execution time: 0.1187539100647 ms
Peak memory usage during iterations: 686.8203125 KB
```
### Interpretation of Results

* **Cold test:** Single execution includes controller creation, computation loop, and JSON encoding. Example: ~7 ms, ~686 KB memory. Shows the true cost of the request including object instantiation.

* **Integrated test:** Average per-call execution isolates the computation and response generation. Example: ~0.145 ms per iteration. Dramatically faster due to warmed-up memory and cached PHP classes.

* **Educational takeaways:**

  * Cold vs Warm execution demonstrates framework startup costs.
  * Micro-benchmarking isolates actual computation cost.
  * JSON response creation is lightweight relative to the computation itself.

---

## 8. Key Takeaways

* Always separate cold and warm metrics.
* Framework cost is usually minimal compared to actual logic.
* Measure realistically on your own hardware.
* Include peak memory in iterated tests to understand steady-state impact.
* Focus on developer productivity and maintainability: Ishmael may not be the fastest PHP framework, but it is designed to be reliable, easy to learn, and AI-friendly, helping developers become productive quickly.


---
