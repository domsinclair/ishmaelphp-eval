# IshmaelPHP Metrics Guide

This guide explains how to run **metric tests** in IshmaelPHP, what they measure, and how to interpret the results. Metrics help developers understand **performance**, **resource usage**, and **behavior** under load in real-world scenarios.

## 1. What are Metric Tests?

Metric tests are designed to measure key aspects of your application:

* **Execution time** – How long actions, controllers, or middleware take to run.
* **Memory usage** – How much memory is consumed during request handling.
* **Response throughput** – How many requests can be processed per second.
* **Consistency** – Ensuring Request/Response behavior is predictable across requests.

These tests are particularly useful in IshmaelPHP because they allow you to **see the impact of your modules, middleware, and controllers** on overall performance.

## 2. Request & Response Overview

IshmaelPHP uses **lightweight Request and Response objects** in controllers and middleware. Metric tests often interact with these objects to simulate real requests and measure response performance.

### 2.1 Request Object

The Request object is **immutable**. Methods that modify state return a new instance.

**Common accessors:**

```php
$req->getMethod();          // 'GET', 'POST', ...
$req->getUri();             // '/blog/posts/42?draft=1'
$req->getPath();            // '/blog/posts/42'
$req->query('draft', '0');  // query parameter with default
$req->input('title');       // body input (form or JSON)
$req->all();                // merged query + body
$req->getHeader('Accept');  // header values
$req->file('image');        // uploaded files
```

**Attributes** allow sharing data between middleware and controllers:

```php
$req = $req->withAttribute('user', $user);
$user = $req->getAttribute('user');
```

**File uploads:**

```php
$file = $req->file('avatar');
$file->getClientMimeType();
$file->moveTo($targetPath);
```

### 2.2 Response Object

The Response is also **immutable**. Create or transform a response using helpers:

```php
$res->withStatus(302);
$res->withHeader('Location', '/login');
$res->withBody($stringOrStream);
```

**Common patterns:**

* HTML Response:

```php
$res = $res->withHeader('Content-Type', 'text/html; charset=UTF-8')
           ->withBody('<h1>Hello World</h1>');
```

* JSON Response:

```php
$payload = ['ok' => true];
$res = $res->withHeader('Content-Type', 'application/json')
           ->withBody(json_encode($payload, JSON_UNESCAPED_SLASHES));
```

* Redirect Response:

```php
$res = $res->withStatus(302)->withHeader('Location', '/dashboard');
```

* File streaming:

```php
$stream = fopen($path, 'rb');
$res = $res->withHeader('Content-Type', 'application/octet-stream')
           ->withHeader('Content-Disposition', 'attachment; filename="report.csv"')
           ->withBody($stream);
```

## 3. Why Request/Response Matter for Metrics

Metric tests often simulate **real HTTP requests**. By using Request/Response objects:

* You can measure **controller execution time**.
* Test middleware pipelines for **latency or bottlenecks**.
* Evaluate **JSON parsing and streaming performance**.
* Validate **redirects, headers, and body content** consistently.

## 4. Writing Metric Tests

IshmaelPHP includes simple tools for running metrics. A typical setup:

```php
use Ishmael\Core\Http\Request;
use Ishmael\Core\Http\Response;

$req = new Request('GET', '/blog/posts');
$res = new Response();

$start = microtime(true);
$res = $controller->index($req, $res);
$end = microtime(true);

$executionTime = $end - $start;
echo "Controller execution time: {$executionTime} seconds\n";

echo "Memory used: " . (memory_get_usage() / 1024) . " KB\n";
```

For middleware pipelines:

```php
$middlewarePipeline = [
    new Authenticate(),
    new RequireAuthor(),
];

$next = fn(Request $r) => new Response(200);

$start = microtime(true);
foreach ($middlewarePipeline as $middleware) {
    $next = fn($req) => $middleware->handle($req, $next);
}
$res = $next($req);
$end = microtime(true);

echo "Middleware pipeline execution time: " . ($end - $start) . " seconds\n";
```

## 5. Testing JSON Endpoints

Example: toggling a "like" on a post:

```php
$req = (new Request('POST', '/blog/posts/42/like'))
    ->withHeader('Content-Type', 'application/json')
    ->withParsedBody(['user_id' => 1]);
$res = new Response();

$start = microtime(true);
$res = $controller->like($req, $res, 42);
$end = microtime(true);

echo "JSON endpoint execution: " . ($end - $start) . " seconds\n";
echo "Response body: " . $res->getBody() . "\n";
```

Metrics here measure **execution time**, **JSON encoding performance**, and **Request attribute handling**.

## 6. Streaming and File Downloads

Streaming large files is another common scenario:

```php
$stream = fopen(storage_path('reports/report.csv'), 'rb');
$res = $res->withHeader('Content-Type', 'application/octet-stream')
           ->withHeader('Content-Length', (string) filesize($path))
           ->withBody($stream);
```

Metrics here track **throughput**, **memory usage**, and **response time** without fully loading files into memory.

## 7. Interpreting Results

When analyzing metrics:

* Look for **outliers** — unusually long controller execution times may indicate database inefficiencies.
* Compare **memory usage** across different endpoints.
* Track **throughput** under simulated concurrent requests.
* Ensure **middleware pipelines** don’t introduce excessive latency.

These metrics can guide **optimizations** in modules, middleware, and controller design.

## 8. Tips for Metric Tests

* Use **SQLite or in-memory databases** for predictable performance during tests.
* Reset state between runs to avoid caching effects unless testing real-world behavior.
* Measure **cold vs. warm runs** — cold runs include autoloading and bootstrapping, warm runs skip them.
* Include **headers, JSON parsing, and streaming** in your tests for realistic coverage.

## 9. Related Reading

* [Request & Response Overview](../Docs/Core/concepts/request-response.md)
* [Middleware Pipeline Guide](../Docs/Core/guide/middleware-pipeline.md)
* [Controllers & Views Guide](../Docs/Core/guide/controllers-and-views.md)
* [Parse JSON safely How-to](../Docs/Core/how-to/parse-json-bodies-safely.md)
* [Generate URLs in views/controllers How-to](../Docs/Core/how-to/generate-urls-in-views-and-controllers.md)

*This concludes the IshmaelPHP Metrics Guide. All examples assume the default IshmaelPHP starter app setup.*
