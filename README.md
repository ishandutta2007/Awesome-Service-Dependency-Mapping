# Awesome-Service-Dependency-Mapping

# Top Service Dependency Mapping Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Application Topology Discovery, CMDB & Runtime Service Graphs*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Service Dependency Mapping**. These tools discover and visualize how services, databases, queues, and infrastructure components relate to one another—either by observing runtime traffic, parsing deployment manifests, or maintaining a curated catalog of service metadata.

**Examples** include Dynatrace, Datadog Service Map, New Relic Maps, AppDynamics, ServiceNow Service Mapping, Device42, Faddom, Virima, Backstage, Port, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a growing but fragmented open-source landscape. **Coroot** stands out as the most complete runtime discovery option, using eBPF to automatically map service dependencies without code changes . **Kubedian** and **Cartographer** take a static-analysis approach, reconstructing service graphs from Kubernetes manifests . **Backstage** provides a curated catalog with explicit `dependsOn` relations, but requires manual registration . **Atlas CMDB** and **Imbi** offer CMDB-style relationship graphing with interactive visualization . The gap versus SaaS is automation breadth: no open-source tool matches Dynatrace's full-stack runtime mapping or ServiceNow's enterprise CMDB depth.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dynatrace](https://www.dynatrace.com/)**  
  AI-driven observability platform with automatic dependency mapping via OneAgent; discovers service-to-service calls, database dependencies, and infrastructure relationships in real time without manual configuration.

- **[Datadog Service Map](https://www.datadoghq.com/)**  
  Visualizes service dependencies derived from distributed traces, APM data, and infrastructure metrics; shows request rates, error rates, and latency across service edges.

- **[New Relic Maps](https://newrelic.com/)**  
  Service dependency visualization built from APM and distributed tracing data; highlights upstream/downstream relationships and performance bottlenecks across the application topology.

- **[AppDynamics](https://www.appdynamics.com/)**  
  Business observability platform with automatic service discovery and dependency mapping; correlates application topology with business transaction performance.

- **[ServiceNow Service Mapping](https://www.servicenow.com/)**  
  Enterprise CMDB and service mapping platform that discovers and maintains service dependencies across infrastructure, applications, and business services; deeply integrated with ITSM workflows.

- **[Device42](https://www.device42.com/)**  
  Data center and IT infrastructure management platform with automated dependency mapping across servers, network devices, applications, and services; emphasizes agentless discovery.

- **[Faddom](https://faddom.com/)**  
  Application dependency mapping platform that uses network traffic analysis (agentless) to discover service relationships; positioned for organizations that cannot deploy agents.

- **[Virima](https://www.virima.com/)**  
  IT asset management and CMDB platform with automated discovery and dependency visualization; focuses on hybrid IT environments.

- **[Backstage](https://backstage.io/)**  
  CNCF incubating developer portal framework (Apache-2.0) with a Software Catalog that models `Component`, `System`, `Resource`, and `API` entities; dependency relations are declared explicitly in `catalog-info.yaml` via `dependsOn` and `providesApis` . Not a runtime discovery tool—requires manual or automated registration.

- **[Port](https://www.port.io/)**  
  Internal developer portal with a software catalog and relationship modeling; supports self-service actions and scorecards. Similar to Backstage in requiring explicit entity definitions rather than runtime discovery.

## Open-Source GitHub Projects

- **[Coroot](https://github.com/coroot/coroot)**  
  eBPF-powered observability platform (Apache-2.0) with **automatic service discovery and dependency mapping**. Captures network traffic at the kernel level to map service-to-service calls, latency, and errors without code changes or sidecars. Includes embedded ClickHouse and Prometheus for a single-container deployment .

- **[Kubedian](https://github.com/eshu-hq/kubedian)**  
  Kubernetes-native tool (Apache-2.0) that reconstructs service dependency graphs from manifests—Kustomize overlays, Deployment env vars, ConfigMaps, Helm charts, Istio/Ingress routing. Exposes the graph as SQLite with CLI queries (`callers`, `callees`, `trace`, `impact`) and an MCP server for AI agents. Does not run the cluster; derives topology from deployment reality .

- **[Cartographer](https://github.com/HMetcalfeW/cartographer)**  
  Go-based CLI (Apache-2.0) that analyzes Kubernetes manifests (YAML, Helm charts, or live cluster) and produces dependency graphs in DOT, Mermaid, JSON, PNG, or SVG. Detects owner references, secret/configmap/PVC mounts, label selectors, Ingress routes, and HPA targets. Labeled edges explain why resources are connected .

- **[Atlas CMDB](https://github.com/mojoaar/atlascmdb)**  
  Open-source CMDB (Next.js) with services, applications, CIs, assets, and teams. Features an **interactive relationship graph** with BFS depth control (1–6 hops) and Dagre auto-layout, plus rack management and CSV import/export. SQLite for development, PostgreSQL for production .

- **[Imbi](https://github.com/AWeber/imbi-api)**  
  DevOps service management platform (BSD-3-Clause) with graph-based dependency tracking using Apache AGE (PostgreSQL graph extension). Models Organizations, Teams, Projects, and Environments with `MANAGED_BY`, `OWNED_BY`, `DEPLOYED_IN` relationships. FastAPI backend with vector search and AI query support .

- **[OpsCat](https://github.com/sumant1122/opscat)**  
  Zero-config, single-binary software catalog (Apache-2.0) written in Go. Auto-discovers services from codebases (Go, Node, Python, Rust, Java), containers, K8s/Helm/Terraform, and API specs. Provides an **interactive 2D dependency graph**, compliance scorecards, and native MCP server for AI agents .

- **[Backstage (self-hosted)](https://github.com/backstage/backstage)**  
  The open-source framework behind the Backstage SaaS listing. Self-hosted catalog with `dependsOn`/`dependencyOf` relations, GitHub discovery, and a rich plugin ecosystem. **Requires explicit entity registration**—dependencies are only as accurate as the YAML you maintain .

### Additional Strong Open-Source Options

- **DepAtlas** — Reads codebases (Python, Java, JavaScript/TypeScript) via AST parsing to build cross-service dependency graphs; supports CODEOWNERS for ownership mapping, breaking-change detection, and SQLite persistence with diff snapshots .
- **BizMap** — Static analysis tool mapping entrypoints (HTTP routes, jobs, queue consumers) to database tables and columns across repositories; answers "who reads/writes this column" with file:line provenance and confidence levels .
- **Eshu** — Self-hosted "code-to-cloud context graph" tracing source code through Terraform, Helm, Kubernetes, and Argo CD; exposes the graph via CLI, API, and MCP server for AI agents .
- **Ferroclass** — Lightweight CMDB (Rust reimplementation of reclass) with hierarchical node/class inheritance and interpolation; a configuration data model rather than a visual dependency mapper .

**Frameworks for building custom systems**: For **runtime discovery without code changes**, **Coroot** is the strongest open-source option (eBPF-based, single container). For **Kubernetes manifest analysis**, **Kubedian** (queryable graph with AI integration) or **Cartographer** (multi-format visualization) reconstruct topology statically. For **curated catalogs with ownership**, **Backstage** or **OpsCat** provide entity models and dependency relations. For **CMDB-style relationship graphing**, **Atlas CMDB** or **Imbi** offer interactive visualizations. **DepAtlas** and **BizMap** address code-level dependency analysis, complementing runtime tools. None match Dynatrace's full-stack automatic mapping or ServiceNow's enterprise CMDB depth.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Discovery method varies significantly**: Coroot observes runtime traffic (eBPF) ; Kubedian and Cartographer parse manifests ; Backstage and OpsCat rely on explicit registration or code scanning ; DepAtlas and BizMap analyze source code . These produce different views of "dependency"—runtime calls, deployment references, or code imports—and are not interchangeable.
- **Curated catalogs drift**: Backstage's dependency graph is only accurate if `catalog-info.yaml` files are maintained. Without governance, the catalog becomes stale inventory rather than a reliable topology map .
- **Open-source projects vary in maturity**: Coroot and Backstage are actively maintained with production usage; others (DepAtlas, BizMap, OpsCat) are newer or single-maintainer projects. Evaluate maintenance activity before relying on them for critical operations.
- **Licensing varies**: Coroot, Kubedian, Cartographer, and OpsCat are Apache-2.0; Imbi is BSD-3-Clause; Backstage is Apache-2.0. Verify compatibility with your distribution model.

---

**Made for SREs, platform engineers, and architects evaluating service dependency discovery and CMDB infrastructure.**  
Let's make service dependency mapping more open, observable, and operationally honest.
