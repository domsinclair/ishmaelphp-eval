# IshmaelPHP Metrics: Setup Guide

This guide will help you set up a local environment for evaluating IshmaelPHP using the starter app. Its purpose is educational and transparent: you will see exactly what is provided by the starter app, what you will create for your tests, and how the MCP server integrates with your workflow.

## 1. Prerequisites

Ensure the following are installed on your machine:

* PHP 8.2+
* Composer
* MySQL, PostgreSQL, or SQLite (SQLite is included by default for quick local testing)
* Local web server (Laravel Herd / Nginx or Apache)
* Git

IshmaelPHP works on both Apache and Nginx. Your local setup will not affect the structure or functionality of the starter app.

## 2. Creating the Starter App

Clone the IshmaelPHP starter app into your desired directory by running the following command in PowerShell or your terminal:

```
composer create-project ishmael/ishmaelphp-starter ishmaelmetrics
```

After running this command, you will have a project folder named `ishmaelmetrics` containing the starter app and framework.

## 3. Directory Overview

A simplified view of the starter app:

```
ishmaelmetrics
├── .github/
├── config/
├── Docs/
├── Modules/
│   └── Home/
├── public/
├── storage/
├── vendor/
├── .env
├── composer.json
├── README.md
└── ... (other files)
```

Notes:

* `Modules/Home/` – A simple “Hello World” module shipped with the starter app.
* `Docs/` – Framework documentation, accessible via the MCP server.
* `vendor/` – Contains all dependencies including the Ishmael framework and MCP server.
* `config/` – App-level configuration files (app.php, auth.php, database.php, etc.).
* `public/` – Web entrypoint (`index.php`) and static files.
* `storage/` – Cache, logs, SQLite database (`ishmael.sqlite`), and session storage.
* `.env` – Automatically created when the starter app is installed, pre-configured for SQLite.

The starter app represents the baseline environment. You haven’t created any custom modules or benchmarks yet — that will come later.

## 4. Automatic Environment Setup

One of IshmaelPHP’s guiding principles is zero-friction setup. Here’s what happens automatically:

* `.env` is created for you.
* A SQLite database (`storage/ishmael.sqlite`) is ready for use.
* Basic logging and session handling are configured.

This means you can start experimenting immediately, without having to manually create database files or configure environment variables.

## 5. Starting the Starter App

1. Start your local web server and point it to the `public` folder. For example, using Laravel Herd, serve the `ishmaelmetrics/public` folder and ensure PHP-FPM is running.
2. Open your browser at the configured URL (usually `http://localhost:8080`). You should see the default Ishmael “Hello World” page from the Home module.

## 6. The MCP Server

The MCP server is IshmaelPHP’s internal consulting engine. It provides:

* Code scaffolding guidance
* Feature discovery
* Documentation introspection

It is located at `vendor/ishmael/mcp-server/bin/ish-mcp`.

Run it via command line:

```
php vendor/ishmael/mcp-server/bin/ish-mcp
```

The MCP server integrates with JetBrains IDEs (PhpStorm, Rider) and VSCode. See `jetbrains-mcp.json` in the project root for IDE integration.

## 7. What You Don’t Have Yet

At this point, you don’t have:

* Any custom modules for benchmarking
* Any performance scripts
* Any modifications to the starter app

All of these will be created as part of the test bench exercises, ensuring that any benchmarking you do is your own and fully reproducible.

## 8. Next Steps

1. Familiarize yourself with the starter module and framework Docs.
2. Use the Ishmael CLI (`ish`) to generate new modules, controllers, and services.
3. Begin defining test modules and endpoints for your metrics.
4. Optionally, explore the MCP server for introspection and automation.

These steps form the foundation for the IshmaelPHP Test Bench, allowing you to experiment, benchmark, and learn without relying on pre-generated results.

## 9. Philosophy Reminder

This setup reflects IshmaelPHP’s developer-friendly philosophy:

* Minimal friction — the framework handles basics automatically
* Transparency — you see exactly what exists at the start
* Education — every step teaches you how the framework works

By following this process, you can trust your own results and build a foundation for future benchmarks and experiments.

End of setup guide
