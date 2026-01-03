# Applied Metrics Guide for IshmaelPHP

## Introduction

This guide takes the concept of metric testing and applies it directly to IshmaelPHP. Unlike general discussions of metrics, this document shows how to measure, analyze, and interpret key aspects of the framework in practice.

Metric testing helps you understand:
- How quickly the framework handles requests
- Memory usage and efficiency
- Database query performance
- Module loading and middleware overhead

IMPORTANT: Metrics are machine- and environment-specific. Your results will vary. The purpose of this guide is education and understanding, not competitive benchmarking.

---

## 1. Setting Up the Test Environment

### Requirements
- PHP 8.x
- Composer
- A local web server (Herd, Valet, Apache, Nginx, or PHP built-in server)
- SQLite (default) or MySQL/PostgreSQL

### Create a Fresh Starter App

```bash
composer create-project ishmael/ishmaelphp-starter ishmaelmetrics
cd ishmaelmetrics
```

The starter application automatically:
- Creates a `.env` file
- Generates an application key
- Creates a SQLite database at `storage/ishmael.sqlite` on first run

No manual configuration is required.

---

## 2. Metric Types and IshmaelPHP

### Execution Time
Measures how long the framework takes to resolve routes, run middleware, execute controllers, and return a response.

### Memory Usage
Tracks peak and average memory consumption per request.

### Routing and Middleware Overhead
Evaluates how additional routes and middleware layers affect performance.

### Database Metrics
Measures query execution time, number of queries, and efficiency.

### Framework-Specific Metrics
- Module discovery
- Dependency resolution
- Migration and seeding performance

---

## 3. Running Your First Metrics

### Basic Controller Timing (CLI)

Create a file called `metrics_basic.php` in the project root:

```php
<?php

use Ishmael\Core\Http\Request;
use Ishmael\Core\Http\Response;
use Home\Controllers\HomeController;

require 'vendor/autoload.php';

$start = microtime(true);

$request = new Request('GET', '/');
$response = new Response();

$controller = new HomeController();
$response = $controller->welcome($request, $response);

$end = microtime(true);

echo "Execution time: " . ($end - $start) . " seconds\n";
echo "Peak memory usage: " . (memory_get_peak_usage() / 1024) . " KB\n";
```

Run it with:

```bash
php metrics_basic.php
```

---

## 4. Repeated Request Metrics

```php
$iterations = 100;
$totalTime = 0;

for ($i = 0; $i < $iterations; $i++) {
    $start = microtime(true);
    $controller->welcome(new Request('GET', '/'), new Response());
    $totalTime += microtime(true) - $start;
}

echo "Average execution time: " . ($totalTime / $iterations) . " seconds\n";
```

---

## 5. Database Metrics

If your module performs database queries:

```php
$db = app('db');
$db->enableQueryLog();

$users = $db->table('users')->get();

foreach ($db->getQueryLog() as $query) {
    echo $query['sql'] . " took " . $query['time'] . " seconds\n";
}
```

---

## 6. Interpreting Results

- Look for trends, not single numbers
- Compare changes after adding modules or middleware
- Identify unusually expensive operations
- Expect variation between machines

---

## 7. Example Output (Author Machine)

```
Execution time: 0.0124 seconds
Peak memory usage: 1432 KB
Average execution time (100 runs): 0.0131 seconds
```

These results are specific to one machine and are provided only as an example.

---

## 8. Next Steps

- Add middleware layers and re-test
- Add database writes and measure impact
- Use profilers like Xdebug or Blackfire
- Create your own metrics relevant to your application

---

## Final Notes

This document is part of an open, honest, and educational approach to evaluating IshmaelPHP. You are encouraged to modify, extend, and share your own results.
