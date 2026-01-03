# Ishmael Evaluation Methodology

## Purpose

The purpose of this document is to clearly explain **how the Ishmael framework should be evaluated** in a transparent, reproducible, and educational manner.

It establishes the “rules of the game” for the evaluation process, ensuring that users understand the scope, limitations, and philosophy behind testing. This is not a game of benchmarks; it is a structured approach to exploring the framework honestly and meaningfully.

---

## Core Principles

1. **Realism**

  * All evaluation starts from the **official Ishmael starter application**.
  * Users interact with the framework exactly as they would in a real project.

2. **Transparency**

  * Every step in the evaluation process is visible, reproducible, and understandable.
  * No hidden metrics, synthetic benchmarks, or pre-packaged results are provided.

3. **Reproducibility**

  * Any developer, on any machine, should be able to replicate the workflow and reach similar observations within environmental differences.

4. **Educational focus**

  * The process is designed to teach the developer about framework behavior, CLI usage, module creation, and route handling.

5. **Integrity over marketing**

  * Observed metrics (latency, memory, CPU usage) are illustrative, not definitive claims.
  * Differences between environments are expected and encouraged.

---

## Scope of Evaluation

The evaluation focuses on **framework behavior under realistic conditions** rather than abstract speed claims:

* Startup behavior and bootstrapping
* Module and route creation via the CLI
* Response times and memory usage in response to HTTP requests
* Interaction with MCP server
* Observations under varying numbers of modules, routes, and optional middleware

It explicitly does not aim to:

* Declare Ishmael "faster" or "slower" than other frameworks
* Provide absolute numbers for comparison
* Optimize for a particular server or hardware

---

## Evaluation Environment

Users should document and understand the environment used for evaluation. Recommended minimal information includes:

* Operating system and version
* Web server type and version (Nginx, Apache, etc.)
* PHP version and configuration
* Ishmael framework version
* Hardware specifications (CPU cores, RAM, etc.)

This transparency ensures that differences in results are understandable rather than mysterious.

---

## Evaluation Process

### Step 1: Prepare the Environment

* Install Ishmael starter app via Composer
* Start MCP server using the built-in CLI
* Confirm that routes and controllers can be accessed as expected

### Step 2: Create Test Modules and Controllers

* Use the Ishmael CLI to generate modules and controllers
* Create endpoints that represent realistic application scenarios
* Examples might include simple static responses, CRUD operations, or API endpoints

### Step 3: Observe Behavior

* Access endpoints through a browser, CLI tools, or simple scripts
* Capture metrics such as:

  * End-to-end request latency
  * Memory usage per request
  * CPU usage
* Record observations without attempting to manipulate the environment for artificially favorable results

### Step 4: Experiment and Explore

* Vary the number of modules and routes
* Introduce optional middleware and additional functionality
* Observe changes in behavior and resource usage

### Step 5: Reflect and Learn

* Use observations to understand how the framework behaves in real-world usage
* Consider implications for larger applications
* Modify, extend, or experiment further to deepen understanding

---

## Observational Guidance

* **Single request measurements** provide baseline understanding
* **Repeated requests** reveal variability and environmental effects
* **Concurrent requests** illustrate throughput and server handling
* **Environment changes** (different web servers, PHP versions) show the impact of configuration

All results are **contextual**. There is no single “correct” number.

---

## Summary

The methodology is about providing a **repeatable, honest, and educational process**:

* Start from a real starter application
* Use the framework as intended
* Observe and document behavior
* Learn from differences across environments and configurations

This ensures that Ishmael is evaluated in a way that mirrors **real developer experience**, not synthetic marketing benchmarks.
