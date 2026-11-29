# Project Nimbus

A lightweight, asynchronous task runner built for modern cloud workflows.

> "Simplicity is prerequisite for reliability." — Edsger W. Dijkstra

## Features

- **Zero Dependencies:** Runs natively without bloated third-party packages.
- **Fast Execution:** Handles up to 10,000 concurrent jobs per second.
- **Built-in Retries:** Automatic exponential backoff for failed tasks.
- ~~Legacy XML Support~~ _(Deprecated in v2.0)_

## Quick Start

1. Clone the repository.
2. Install the CLI tool.
3. Run your first pipeline.

### Installation

```bash
npm install -g project-nimbus
nimbus init my-pipeline
```

### Configuration Example

```json
{
  "name": "daily-sync",
  "retries": 3,
  "timeoutMs": 5000,
  "active": true
}
```

## Performance Benchmarks

| Environment        |  Throughput  | Avg Latency | Memory Usage |
| :----------------- | :----------: | :---------: | -----------: |
| Local (MacBook M3) | 8,400 req/s  |   1.2 ms    |        42 MB |
| Cloud VM (2 vCPU)  | 12,100 req/s |   0.9 ms    |        58 MB |
| Edge Worker        | 15,000 req/s |   0.4 ms    |        18 MB |

## Roadmap

- [x] Core scheduler engine
- [x] JSON and YAML configuration support
- [ ] Web dashboard UI
- [ ] Webhook notifications

---

_For full documentation, visit the [Markdown Guide](https://markdownguide.org)._
