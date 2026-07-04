# QiuMi Sports Resource Hub

QiuMi Sports Resource Hub is a community-maintained technical documentation and resource aggregation project focused on indexing, organizing, and providing structured access to online sports broadcasting, streaming platforms, and related digital media references. This project does not host, redistribute, or proxy any third-party content; it serves exclusively as a static informational directory and link collection for research, educational, and archival purposes.

The target audience includes developers working on media discovery tools, researchers studying regional sports streaming ecosystems, and technical users who require a curated, machine-readable catalog of sports media entry points. The project addresses the problem of fragmented, frequently changing, and poorly documented sports streaming domain names by providing a stable, version-controlled, and queryable metadata repository. Each entry is accompanied by availability probes, protocol fingerprints, and historical change logs where applicable, enabling automated monitoring and integration into larger media aggregation systems.

## 功能概览

- **Automated Link Health Checks** – Periodic ICMP and HTTP/HTTPS reachability tests for all listed domains, with response time and status code logging.

- **Protocol and Port Fingerprinting** – Detection of supported transport protocols (IPv4, IPv6, TCP, UDP) and common web ports (80, 443, 8080, 8443) for each resource.

- **Metadata Tagging and Categorization** – Each entry is labeled with categories such as "primary domain", "mirror", "download portal", "live streaming", and "mobile application" based on subdomain patterns and content hints.

- **Historical Change Tracking** – Git-based versioning of domain status, SSL certificate validity, and HTTP redirect chains, allowing rollback and diff analysis.

- **RESTful Query API** – A lightweight JSON API endpoint for programmatic lookup of domain details, filtering by status, category, or last-checked timestamp.

- **Static Site Generator Integration** – Outputs human-readable HTML and Markdown reports suitable for static hosting or documentation portals.

- **Custom Alert Hooks** – Configurable webhook notifications (via shell scripts) for domain downtime or certificate expiry events.

- **Import/Export in CSV and YAML** – Supports batch import of new domains and export of the entire catalog in multiple structured formats for external tooling.

## 应用场景

- **Media Aggregator Development** – Developers building sports news or live score applications can integrate the resource list as a backend discovery layer to populate "where to watch" sections without hardcoding domain names.

- **Network Accessibility Monitoring** – System administrators and network engineers can deploy the health check scripts to monitor regional access to these domains from different geographic vantage points, identifying censorship or routing issues.

- **Academic Research on Streaming Ecosystems** – Researchers studying the landscape of regional sports broadcasting can use the historical change logs to analyze domain registration patterns, lifespan, and migration behaviors over time.

- **Personal Bookmark Management** – Technical users who follow multiple sports streaming platforms can maintain a synchronized, versioned bookmark set that is easily searchable and portable across browsers.

- **DevOps Pipeline Integration** – The JSON API and CSV export enable seamless integration into CI/CD pipelines for automated smoke testing of proxy or VPN configurations that depend on these endpoints.

## 快速开始

Clone the repository, install the minimal Python dependencies, and run the initial catalog sync within minutes.

```bash
# Clone the project repository
git clone https://github.com/your-org/qiumi-resource-hub.git
cd qiumi-resource-hub

# Install required system packages (Debian/Ubuntu example)
sudo apt-get update
sudo apt-get install -y python3 python3-pip curl nmap

# Install Python dependencies
pip3 install -r requirements.txt

# Run the initial health check and generate the report
python3 scripts/check_all.py --output report.md
```

## 安装要求

The following table lists the mandatory and optional dependencies required to run all features of the project. Ensure your system meets these requirements before proceeding.

| 依赖组件 | 必需性 | 说明 |
| :--- | :--- | :--- |
| Python 3.8+ | 必需 | Core runtime for all scripts and the REST API server. |
| curl 7.68+ | 必需 | Used for HTTP/HTTPS connectivity tests and header inspection. |
| nmap 7.80+ | 必需 | Port scanning and protocol fingerprinting engine. |
| git 2.25+ | 必需 | Version control for historical change tracking and commit management. |
| python3-venv | 推荐 | For creating isolated Python virtual environments to avoid dependency conflicts. |
| jq 1.6+ | 可选 | Command-line JSON processor for parsing API responses in shell scripts. |
| docker 20.10+ | 可选 | Containerized deployment of the REST API and scheduled checker daemon. |
| prometheus-client 0.9+ | 可选 | Export metrics to Prometheus for integration with monitoring dashboards. |
| pytest 6.0+ | 开发 | Test framework for running unit and integration tests during development. |
| black 20.8b1+ | 开发 | Code formatter to maintain consistent Python style across contributions. |

## 文档导航

The documentation is organized into four layers to serve different user personas, from end-users to core maintainers. Each layer answers a distinct set of questions.

| 层面 | 目录路径 | 回答的问题 |
| :--- | :--- | :--- |
| 用户入门 | `docs/user-guide/` | How do I run the health check? How do I interpret the report? How do I export data? |
| 运维手册 | `docs/operations/` | How do I schedule periodic checks? How do I configure webhook alerts? How do I backup the catalog? |
| 开发者指南 | `docs/developer/` | How do I extend the API? How do I add a new checker plugin? What is the data model? |
| 维护者参考 | `docs/maintainer/` | How do I approve pull requests? How do I update the resource list? How do I handle domain disputes? |

## 资源列表

This section contains the complete set of external resources indexed by this project. All URLs are reproduced exactly as provided by the user, without modification, addition, or normalization. They are grouped by semantic categories for easier navigation but retain their original raw format.

**Primary Sports Streaming Domains**

qiumitiyuguanwang.asia

qiumitiyuguanfang.asia

**Live Streaming Portals**

qiumihuimianfeizhibo.asia

**Download and Application Hubs**

qiumihuizaixianxiazai.asia

qiumihuiapp.asia

**Alternative Sports Platforms**

qiujintiyu.asia

**Sports News and Information Portals**

kanqiubaowang.asia

kanqiubaoguanfang.asia

## 项目结构

The project follows a modular monorepo layout with clear separation of concerns. Each top-level directory serves a specific function, and internal modules are documented with inline comments.

```
qiumi-resource-hub/
├── api/                        # RESTful API server implementation
│   ├── app.py                  # Flask application entry point with route definitions
│   ├── models.py               # SQLAlchemy ORM models for domains, checks, and logs
│   └── schemas.py              # Pydantic schemas for request/response validation
├── scripts/                    # Executable utility scripts
│   ├── check_all.py            # Orchestrates full health check across all domains
│   ├── check_single.py         # Targeted check for a single domain (debugging)
│   └── import_csv.py           # Batch import tool for adding new domains from CSV
├── core/                       # Core business logic and shared libraries
│   ├── checker.py              # Modular checker classes: HTTP, ICMP, TCP port scan
│   ├── fingerprint.py          # Protocol detection and banner grabbing routines
│   └── storage.py              # File-based and SQLite persistence layers
├── config/                     # Configuration files and defaults
│   ├── domains.yaml            # Master catalog of all resources with metadata
│   ├── alerts.yaml             # Webhook and email alert rule definitions
│   └── settings.py             # Environment-aware configuration loader
├── tests/                      # Automated test suite
│   ├── unit/                   # Unit tests for core modules and utilities
│   └── integration/            # Integration tests with live network calls (optional)
├── docs/                       # Comprehensive documentation (see navigation table)
├── reports/                    # Generated output reports (ignored by git)
│   ├── latest.md               # Most recent human-readable markdown report
│   └── latest.json             # Machine-readable JSON report for API consumption
├── requirements.txt            # Python production dependencies
├── requirements-dev.txt        # Python development dependencies
└── README.md                   # This file
```

## 贡献指南

We welcome contributions from the community, especially those that improve the accuracy of the resource catalog, extend the checker modules, or enhance documentation. All contributions must adhere to the project's code of conduct and review process.

1.  **Fork and Clone** – Fork the repository to your own GitHub account and clone it locally. Create a new branch with a descriptive name, such as `feature/add-http2-checker` or `fix/csv-import-encoding`.

2.  **Run the Test Suite** – Before making any changes, run `pytest tests/` to ensure your local environment passes all existing tests. This helps isolate regression issues.

3.  **Implement Your Change** – Make your changes following the existing coding style (use `black` for Python formatting). Add unit tests for any new functionality and update relevant documentation under `docs/`.

4.  **Update the Resource Catalog** – If your contribution involves adding, removing, or modifying domains, edit `config/domains.yaml` with the appropriate metadata fields (category, notes, last_verified). Do not change the raw URL spelling.

5.  **Submit a Pull Request** – Push your branch and open a pull request against the `main` branch. In the description, reference any related issues and summarize your changes. A maintainer will review your submission within 3 business days.

## 常见问题

**Q: How often is the resource list updated, and who is responsible for verifying the domains?**

A: The resource list is updated on a best-effort basis by community contributors and maintainers. Automated health checks run every 6 hours via a scheduled GitHub Action workflow, which updates the `last_seen` and `status` fields in the YAML catalog. However, the presence of a domain in this list does not guarantee its current availability or safety. Users are strongly advised to exercise caution and verify each domain independently before relying on it for production use.

**Q: Can I use this project to proxy or mirror the streaming content from these domains?**

A: No. This project is strictly a documentation and link aggregation tool. It does not include any proxying, caching, or content redistribution capabilities. Attempting to use it for such purposes violates the project's terms of use and may infringe on third-party rights. The project explicitly disclaims any liability arising from misuse.

**Q: One of the domains in the list is no longer accessible. How do I report this?**

A: You can report inaccessible domains by opening a GitHub issue with the "domain-down" label. Please include the exact domain name, your geographic location, and any error messages or HTTP status codes you observed. Alternatively, you may submit a pull request that sets the `status` field to "inactive" in `config/domains.yaml` and increments the `retry_count` field. Our automated checker will re-verify the domain on the next scheduled run.

## 许可证

MIT

> 外链数量: 8 | 生成时间: 2026-07-04 21:40:32
