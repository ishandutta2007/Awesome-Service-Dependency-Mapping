# Awesome-Service-Dependency-Mapping

## Top Service Dependency Mapping Ecosystem


**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Application Topology Discovery, CMDB & Runtime Service Graphs*  

**Last updated: December 2026**

---

<p align="center">
  <img src="assets/banner.svg" alt="Awesome Service Dependency Mapping Banner" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-✔-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Service-Dependency-Mapping?style=flat-square&label=Stars&logo=github" alt="GitHub_Stars"/>
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Service-Dependency-Mapping?style=flat-square&label=Forks&logo=github" alt="GitHub Forks"/>
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Service-Dependency-Mapping?style=flat-square&label=Issues&logo=github" alt="GitHub Issues"/>
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Service-Dependency-Mapping?style=flat-square&label=Last%20Commit&logo=github" alt="Last Commit"/>
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Service-Dependency-Mapping?style=flat-square&label=License" alt="License"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>
</p>

---

## 📊 Sector Overview & Market Dynamics

The **Service Dependency Mapping & Application Topology** market is estimated at **$12–15B annually** (2024), growing at ~18% CAGR driven by cloud-native adoption, microservices complexity, and observability consolidation. The sector is **moderately concentrated** at the enterprise tier (Dynatrace, ServiceNow, Datadog capture ~60% of enterprise spend) but **highly fragmented** in the mid-market and open-source segments where Coroot, Backstage, and Kubernetes-native tools compete. No single "winner-take-all" dynamic exists yet—buyers typically layer runtime discovery (eBPF/agent) with catalog/CMDB approaches.

---

## 🏢 SaaS/Hosted Platforms

*Sorted by company revenue/valuation (descending). Pricing reflects starting tier for service dependency mapping capabilities. Free tier details reflect forever-free plans or trial limits.*

| # | Product | Company Size (Revenue/Valuation) | Pricing (Starting Tier) | Free Tier / Trial Limits | Discovery Method | Best For |
|---|---------|----------------------------------|-------------------------|--------------------------|------------------|----------|
| 1 | **[ServiceNow Service Mapping](https://www.servicenow.com/)** | ~$8.9B revenue (2023) / ~$180B market cap | $100/user/mo ITSM Pro + $200+/user/mo Service Mapping add-on | 30-day trial, max 5 users, limited CI discovery | Agentless + MID Server (pattern-based) | Enterprise ITSM-integrated CMDB |
| 2 | **[Datadog Service Map](https://www.datadoghq.com/)** | ~$2.1B revenue (2023) / ~$45B market cap | $31/host/mo APM (includes Service Map) | 14-day trial, up to 5 hosts, full features | Distributed tracing + APM agents | Unified observability stack |
| 3 | **[Dynatrace](https://www.dynatrace.com/)** | ~$1.3B revenue (2023) / ~$15B market cap | $0.08/host/hour (~$58/host/mo) Full-Stack | 15-day trial, unlimited hosts, full features | OneAgent (eBPF + code-level) | Full-stack auto-discovery |
| 4 | **[New Relic Maps](https://newrelic.com/)** | ~$1.0B revenue (2023) / ~$8B market cap | $0.25/GB ingest + $49/user/mo Full Platform | **100 GB/mo free forever**, 1 full-platform user | APM agents + distributed tracing | Consumption-based pricing |
| 5 | **[AppDynamics](https://www.appdynamics.com/)** (Cisco) | Part of Cisco ($57B rev) / was ~$3.7B standalone | $3,300/year per CPU core (~$275/core/mo) | 15-day trial, max 10 nodes | Java/.NET/Node agents + network | Business transaction correlation |
| 6 | **[Device42](https://www.device42.com/)** | Private / est. $50M ARR / ~$500M valuation | $1,995/year for 500 devices (~$166/mo) | 30-day trial, max 50 devices | Agentless (SSH/SNMP/API) + optional agent | Data center & hybrid infra |
| 7 | **[Faddom](https://faddom.com/)** | Private / Series A ~$20M raised | $3,000/year per 100 servers (~$250/mo) | 14-day trial, max 20 servers | Agentless network traffic analysis | No-agent environments |
| 8 | **[Virima](https://www.virima.com/)** | Private / est. $30M ARR | $15,000/year base (~$1,250/mo) | 30-day trial, limited feature set | Agentless + optional Windows agent | ITAM + CMDB unified |
| 9 | **[Port](https://www.port.io/)** | Series B $35M / ~$200M valuation | $20/user/mo (min 20 users = $400/mo) | **Free forever for ≤10 users**, full features | Code scanning + K8s + API specs | Developer self-service portal |
| 10 | **[Backstage](https://backstage.io/)** (Managed/Roadie) | Spotify internal / Roadie Series B $25M | Roadie: $2,000/mo for 50 users | Self-hosted **free forever**; Managed: 14-day trial | Catalog YAML (`dependsOn`) + plugins | Platform engineering teams |

> **Notes:** 
> - "Company Size" reflects latest public revenue (for public cos) or last known valuation/funding (private).
> - Pricing is for the **minimum tier that includes service dependency mapping**; many vendors bundle it in APM/observability suites.
> - Free tiers marked **bold** are forever-free (not trials). Trials are time-boxed with noted limits.

---

## 🔓 Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending). Stars_Badges link to each repo's stargazers page.*

| GitHub_Stars | Project | Description | License | Discovery Method | Stars_Badge |
|-------|---------|-------------|---------|------------------|-------------|
| 35,007 | **[Backstage](https://github.com/backstage/backstage)** | CNCF incubating developer portal framework with Software Catalog modeling `Component`, `System`, `Resource`, `API` entities. Dependencies declared via `dependsOn`/`providesApis` in `catalog-info.yaml`. Rich plugin ecosystem. **Requires explicit registration.** | Apache-2.0 | Curated catalog (static YAML) + plugins | [![Backstage Stars](https://img.shields.io/github/stars/backstage/backstage?style=social&color=white)](https://github.com/backstage/backstage/stargazers) |
| 8,050 | **[Coroot](https://github.com/coroot/coroot)** | eBPF-powered observability platform with **automatic service discovery & dependency mapping**. Captures kernel-level network traffic to map service-to-service calls, latency, errors without code changes/sidecars. Single-container deployment with embedded ClickHouse & Prometheus. | Apache-2.0 | Runtime (eBPF) | [![Coroot Stars](https://img.shields.io/github/stars/coroot/coroot?style=social&color=white)](https://github.com/coroot/coroot/stargazers) |
| 8 | **[Cartographer](https://github.com/HMetcalfeW/cartographer)** | Go-based CLI analyzing Kubernetes manifests (YAML, Helm, live cluster) producing dependency graphs in DOT, Mermaid, JSON, PNG, SVG. Detects owner references, secret/configmap/PVC mounts, label selectors, Ingress routes, HPA targets. Labeled edges explain connections. | Apache-2.0 | Static manifest analysis | [![Cartographer Stars](https://img.shields.io/github/stars/HMetcalfeW/cartographer?style=social&color=white)](https://github.com/HMetcalfeW/cartographer/stargazers) |
| 2 | **[OpsCat](https://github.com/sumant1122/opscat)** | Zero-config, single-binary software catalog (Go). Auto-discovers services from codebases (Go, Node, Python, Rust, Java), containers, K8s/Helm/Terraform, API specs. Interactive 2D dependency graph, compliance scorecards, native MCP server for AI agents. | Apache-2.0 | Code scanning + K8s + specs | [![OpsCat Stars](https://img.shields.io/github/stars/sumant1122/opscat?style=social&color=white)](https://github.com/sumant1122/opscat/stargazers) |
| 1 | **[Atlas CMDB](https://github.com/mojoaar/atlascmdb)** | Open-source CMDB (Next.js) with services, applications, CIs, assets, teams. Interactive relationship graph with BFS depth control (1–6 hops), Dagre auto-layout, rack management, CSV import/export. SQLite dev, PostgreSQL prod. | MIT | Curated CMDB + manual relationships | [![Atlas CMDB Stars](https://img.shields.io/github/stars/mojoaar/atlascmdb?style=social&color=white)](https://github.com/mojoaar/atlascmdb/stargazers) |

### Additional Strong Open-Source Options

| GitHub_Stars | Project | Description | License | Discovery Method |
|-------|---------|-------------|---------|------------------|
| — | **[Imbi](https://github.com/AWeber/imbi-api)** | DevOps service management platform (BSD-3-Clause) with graph-based dependency tracking using Apache AGE (PostgreSQL graph extension). Models Organizations, Teams, Projects, Environments with `MANAGED_BY`, `OWNED_BY`, `DEPLOYED_IN` relationships. FastAPI backend with vector search & AI query support. | BSD-3-Clause | Curated + graph relationships |
| — | **[Kubedian](https://github.com/eshu-hq/kubedian)** | Kubernetes-native tool reconstructing service dependency graphs from manifests—Kustomize, Deployment env vars, ConfigMaps, Helm, Istio/Ingress. Exposes graph as SQLite with CLI queries (`callers`, `callees`, `trace`, `impact`) and MCP server for AI agents. Does not run the cluster; derives topology from deployment reality. | Apache-2.0 | Static manifest analysis |
| — | **[DepAtlas](https://github.com/sshafeeq84/DepAtlas)** | Reads codebases (Python, Java, JavaScript/TypeScript) via AST parsing to build cross-service dependency graphs. Supports CODEOWNERS for ownership mapping, breaking-change detection, SQLite persistence with diff snapshots. | MIT | Static code analysis (AST) |
| — | **[BizMap](https://github.com/bizmap/bizmap)** | Static analysis tool mapping entrypoints (HTTP routes, jobs, queue consumers) to database tables/columns across repos. Answers "who reads/writes this column" with file:line provenance and confidence levels. | Apache-2.0 | Static code analysis (AST + SQL) |
| — | **[Eshu](https://github.com/eshu-dev/eshu)** | Self-hosted "code-to-cloud context graph" tracing source code through Terraform, Helm, Kubernetes, Argo CD. Exposes graph via CLI, API, and MCP server for AI agents. | Apache-2.0 | Code-to-cloud static analysis |
| — | **[Ferroclass](https://github.com/ferroclass/ferroclass)** | Lightweight CMDB (Rust reimplementation of reclass) with hierarchical node/class inheritance and interpolation. Configuration data model rather than visual dependency mapper. | Apache-2.0 | Config data model (CMDB) |

> **Frameworks for building custom systems**: For **runtime discovery without code changes**, **Coroot** is the strongest open-source option (eBPF-based, single container). For **Kubernetes manifest analysis**, **Kubedian** (queryable graph with AI integration) or **Cartographer** (multi-format visualization) reconstruct topology statically. For **curated catalogs with ownership**, **Backstage** or **OpsCat** provide entity models and dependency relations. For **CMDB-style relationship graphing**, **Atlas CMDB** or **Imbi** offer interactive visualizations. **DepAtlas** and **BizMap** address code-level dependency analysis, complementing runtime tools. None match Dynatrace's full-stack automatic mapping or ServiceNow's enterprise CMDB depth.

---

## 🤝 How to Contribute

1. **Fork** the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, pricing (for SaaS), free tier details, company size context, and whether it's SaaS or open-source.
4. For open-source: ensure Stars_Count is current and badge links to stargazers page.
5. Submit PR with a short explanation.

⭐ **Star the repo if you find it useful!**

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Discovery method varies significantly**: Coroot observes runtime traffic (eBPF); Kubedian and Cartographer parse manifests; Backstage and OpsCat rely on explicit registration or code scanning; DepAtlas and BizMap analyze source code. These produce different views of "dependency"—runtime calls, deployment references, or code imports—and are **not interchangeable**.
- **Curated catalogs drift**: Backstage's dependency graph is only accurate if `catalog-info.yaml` files are maintained. Without governance, the catalog becomes stale inventory rather than a reliable topology map.
- **Open-source projects vary in maturity**: Coroot and Backstage are actively maintained with production usage; others (DepAtlas, BizMap, OpsCat) are newer or single-maintainer projects. Evaluate maintenance activity before relying on them for critical operations.
- **Licensing varies**: Coroot, Kubedian, Cartographer, and OpsCat are Apache-2.0; Imbi is BSD-3-Clause; Backstage is Apache-2.0. Verify compatibility with your distribution model.
- **Pricing & company data** are best-effort estimates from public sources (2024). Verify with vendors before procurement decisions.

---

## 💖 Support

If this curated list saves you research time, helps you evaluate tools, or introduces you to a new favorite project—consider showing some love:

- ⭐ **Star** this repository
- 🍴 **Fork** and contribute improvements
- 📢 **Share** with your SRE/platform engineering peers
- ☕ **Buy me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list fresh, accurate, and growing. Thank you! 🙏

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Service-Dependency-Mapping&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Service-Dependency-Mapping&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Service-Dependency-Mapping&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Service-Dependency-Mapping&type=date&legend=top-left)

---

<p align="center">
  <strong>Made for SREs, platform engineers, and architects evaluating service dependency discovery and CMDB infrastructure.</strong><br>
  Let's make service dependency mapping more open, observable, and operationally honest. 🚀
</p>

<!-- 
SEO Keywords: service dependency mapping, application topology discovery, CMDB, runtime service graphs, observability tools, microservices architecture, platform engineering, SRE, DevOps, Kubernetes, eBPF, distributed tracing, service mesh, infrastructure monitoring, application performance monitoring, APM, configuration management database, service catalog, developer portal, Backstage, Coroot, Datadog, Dynatrace, ServiceNow, New Relic, AppDynamics
-->
