# Ishmael Evaluation & Educational Test Bench

## Why this repository exists

This repository exists to take a **clear, principled, and honest position** on framework testing, benchmarking, and performance claims.

It deliberately avoids publishing pre-packaged benchmark numbers, graphs, or screenshots. Instead, it provides a **transparent process** that allows any developer to evaluate Ishmael **for themselves**, on their own machine, using workflows that mirror real-world usage.

No two environments are the same. Pretending otherwise does a disservice to developers.

---

## The problem with most framework benchmarks

Many framework comparisons focus on metrics such as:

* "Requests per second"
* "Fastest framework"
* "Lowest memory footprint"

Often these are presented as definitive claims, but crucial context is missing:

* Hardware specifications are unclear or absent
* Web server configuration is unknown
* PHP version and extensions vary
* Application logic is trivial or unrealistic
* Results are not independently reproducible

Such benchmarks may be interesting, but **they are not trustworthy** as decision-making tools.

---

## Our position

Ishmael takes a different stance.

We believe that:

* Performance is **environment-dependent**
* Meaningful evaluation requires **real applications**, not synthetic micro-tests
* Developers should be able to **reproduce and understand** any test they run
* Education and transparency matter more than marketing claims

As a result, this repository provides **process, not numbers**.

---

## What this repository is

This repository is:

* A documented, repeatable workflow for evaluating Ishmael
* An educational resource explaining *how* and *why* tests are performed
* A guide for creating and exercising a real Ishmael application
* A starting point for developers who want to understand Ishmael’s behavior under realistic conditions

It is intentionally **documentation-first**.

---

## What this repository is NOT

This repository is **not**:

* A benchmark application
* A performance competition
* A source of official performance claims
* A replacement for the Ishmael starter application

If you are looking for headline numbers or charts comparing Ishmael to other frameworks, this repository will likely disappoint you.

That is by design.

---

## The core idea

Rather than providing a pre-built test application, we ask you to:

1. Install the official Ishmael starter application
2. Use Ishmael’s own CLI to create modules, controllers, and routes
3. Run Ishmael using your preferred web server (Apache, Nginx, etc.)
4. Exercise the application using simple, transparent test scripts
5. Observe and interpret the results yourself

This mirrors how Ishmael is actually used in practice.

---

## Reproducibility over results

You are encouraged to:

* Run the same tests on different machines
* Vary web servers and PHP versions
* Add or remove modules and middleware
* Modify test scripts and explore edge cases

Differences in results are expected.

Those differences are the *point*.

---

## Educational focus

This repository also aims to be an **educational resource**.

It explains:

* Where and how tests are executed
* What common metrics actually mean
* Why results vary between environments
* How to reason about framework behavior

The goal is not to prove that Ishmael is "fast".
The goal is to help you understand **how Ishmael behaves**.

---

## Tooling and neutrality

This repository:

* Assumes no specific IDE or editor
* Makes no assumptions about operating system
* Does not require Docker or containers (though they may be used optionally)

All examples are designed to be simple, inspectable, and modifiable.

---

## How to proceed

If you agree with the philosophy outlined above, continue with the following documents:

* [**methodology.md**](methodology.md) – How evaluation is approached and why
* [**setup.md**](setup.md) – Setting up your environment and installing the starter app
* [**metrics.md**](metrics.md) – A brief summary of what metrics are
* [**appliedMetrics.md**](appliedMetrics.md) – Adding your first metric tests to a real Ishmael application

If you disagree with this approach, that is perfectly reasonable.

This repository exists to make its assumptions explicit, not to claim universal truth.

---

## Final note

This project prioritizes **integrity over optics** and **understanding over numbers**.

If you find issues, omissions, or ways to improve clarity, contributions and discussion are welcome.

