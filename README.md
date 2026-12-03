<p align="center">
  <img src="assets/banner.svg" alt="Awesome API Security &amp; Protection Banner" width="100%" />
</p>

# 🛡️ Awesome API Security & Protection

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-API-Security-Protection/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-API-Security-Protection?style=flat-square" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

**A curated, up-to-date list of the best open-source and commercial SaaS API security & protection tools** — covering API discovery, API posture management & runtime threat detection, Web Application & API Firewalls (WAAP / WAF), OWASP API Top 10 security scanners & fuzzers, OpenAPI schema linters, OAuth 2.0 / OIDC & Zero-Trust authorization engines, and bot/DDoS mitigation.

🌟 **Star this repository if you find it useful!** 🌟

---

## 📑 Contents

- [🛠️ Open-Source Software](#-open-source-software)
  - [🔍 API Discovery, Posture Management & Runtime Threat Detection](#-api-discovery-posture-management--runtime-threat-detection)
  - [🔥 Web Application & API Protection (WAAP), WAFs & Reverse Proxies](#-web-application--api-protection-waap-wafs--reverse-proxies)
  - [🧪 API Security Testing, Fuzzing & OWASP API Top 10 Scanners](#-api-security-testing-fuzzing--owasp-api-top-10-scanners)
  - [📋 OpenAPI Schema Linting, Governance & Security Auditing](#-openapi-schema-linting-governance--security-auditing)
  - [🔐 API Authentication, OAuth 2.0 / OIDC & Fine-Grained Authorization (RBAC / ReBAC)](#-api-authentication-oauth-20--oidc--fine-grained-authorization-rbac--rebac)
  - [🤖 Bot Mitigation, Rate Limiting & DDoS Protection](#-bot-mitigation-rate-limiting--ddos-protection)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
  - [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## 🛠️ Open-Source Software

> Repositories in each category are sorted by GitHub_Stars (descending).

### 🔍 API Discovery, Posture Management & Runtime Threat Detection

* **[Kong Gateway](https://github.com/Kong/kong)** [![GitHub_Stars](https://img.shields.io/github/stars/Kong/kong?style=social&color=white)](https://github.com/Kong/kong/stargazers) - Cloud-native API gateway and microservices management layer with built-in authentication, rate limiting, mTLS, and OWASP API security plugins.
* **[Apache APISIX](https://github.com/apache/apisix)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/apisix?style=social&color=white)](https://github.com/apache/apisix/stargazers) - Dynamic, real-time, high-performance cloud-native API gateway with rich security plugins for JWT, OIDC, WAF integration, and traffic control.
* **[Akto](https://github.com/akto-api-security/akto)** [![GitHub_Stars](https://img.shields.io/github/stars/akto-api-security/akto?style=social&color=white)](https://github.com/akto-api-security/akto/stargazers) - Open-source API security platform providing automated API discovery, sensitive data exposure detection, and 1,000+ built-in OWASP API Top 10 security tests.
* **[API Firewall (Wallarm)](https://github.com/wallarm/api-firewall)** [![GitHub_Stars](https://img.shields.io/github/stars/wallarm/api-firewall?style=social&color=white)](https://github.com/wallarm/api-firewall/stargazers) - High-performance open-source cloud-native API proxy written in Go that blocks malformed requests and responses via strict OpenAPI 3.0 and GraphQL schema validation.
* **[APIClarity (Cisco)](https://github.com/openclarity/apiclarity)** [![GitHub_Stars](https://img.shields.io/github/stars/openclarity/apiclarity?style=social&color=white)](https://github.com/openclarity/apiclarity/stargazers) - Cloud-native API visibility and security tool utilizing service mesh/eBPF traffic capture to reconstruct OpenAPI specs, detect shadow/zombie APIs, and flag schema drift.

### 🔥 Web Application & API Protection (WAAP), WAFs & Reverse Proxies

* **[SafeLine WAF (Chaitin)](https://github.com/chaitin/SafeLine)** [![GitHub_Stars](https://img.shields.io/github/stars/chaitin/SafeLine?style=social&color=white)](https://github.com/chaitin/SafeLine/stargazers) - Self-hosted open-source Web Application & API Firewall powered by semantic analysis algorithms for low false-positive threat blocking and bot defense.
* **[BunkerWeb](https://github.com/bunkerity/bunkerweb)** [![GitHub_Stars](https://img.shields.io/github/stars/bunkerity/bunkerweb?style=social&color=white)](https://github.com/bunkerity/bunkerweb/stargazers) - Next-generation open-source WAF and reverse proxy built on NGINX featuring ModSecurity, automated antibot challenges, rate limiting, and bad-behavior banning.
* **[ModSecurity (OWASP)](https://github.com/owasp-modsecurity/ModSecurity)** [![GitHub_Stars](https://img.shields.io/github/stars/owasp-modsecurity/ModSecurity?style=social&color=white)](https://github.com/owasp-modsecurity/ModSecurity/stargazers) - Cross-platform, open-source Web Application Firewall (WAF) engine (libmodsecurity v3) for real-time HTTP/API traffic monitoring, logging, and access control.
* **[Coraza WAF](https://github.com/corazawaf/coraza)** [![GitHub_Stars](https://img.shields.io/github/stars/corazawaf/coraza?style=social&color=white)](https://github.com/corazawaf/coraza/stargazers) - Enterprise-grade, open-source Web Application and API Firewall written in Go, 100% compatible with OWASP ModSecurity Core Rule Set (CRS) and Envoy/Caddy.
* **[OWASP ModSecurity Core Rule Set (CRS)](https://github.com/coreruleset/coreruleset)** [![GitHub_Stars](https://img.shields.io/github/stars/coreruleset/coreruleset?style=social&color=white)](https://github.com/coreruleset/coreruleset/stargazers) - Industry-standard open-source set of generic attack detection rules protecting APIs and web apps against SQLi, XSS, SSRF, and protocol anomalies.
* **[open-appsec (Check Point)](https://github.com/openappsec/openappsec)** [![GitHub_Stars](https://img.shields.io/github/stars/openappsec/openappsec?style=social&color=white)](https://github.com/openappsec/openappsec/stargazers) - Open-source machine-learning-based preemptive WAF and API security engine that adapts automatically to block zero-day attacks without manual signatures.

### 🧪 API Security Testing, Fuzzing & OWASP API Top 10 Scanners

* **[Nuclei (ProjectDiscovery)](https://github.com/projectdiscovery/nuclei)** [![GitHub_Stars](https://img.shields.io/github/stars/projectdiscovery/nuclei?style=social&color=white)](https://github.com/projectdiscovery/nuclei/stargazers) - Fast, customizable open-source vulnerability scanner powered by YAML templates for detecting API misconfigurations, exposed endpoints, and CVEs.
* **[OWASP ZAP (Zed Attack Proxy)](https://github.com/zaproxy/zaproxy)** [![GitHub_Stars](https://img.shields.io/github/stars/zaproxy/zaproxy?style=social&color=white)](https://github.com/zaproxy/zaproxy/stargazers) - World's most widely used open-source web and API security scanner supporting OpenAPI, GraphQL, and SOAP automated vulnerability scanning in CI/CD.
* **[jwt_tool](https://github.com/ticarpi/jwt_tool)** [![GitHub_Stars](https://img.shields.io/github/stars/ticarpi/jwt_tool?style=social&color=white)](https://github.com/ticarpi/jwt_tool/stargazers) - Open-source toolkit for validating, forging, scanning, and tampering with JSON Web Tokens (JWTs) during API penetration testing.
* **[Schemathesis](https://github.com/schemathesis/schemathesis)** [![GitHub_Stars](https://img.shields.io/github/stars/schemathesis/schemathesis?style=social&color=white)](https://github.com/schemathesis/schemathesis/stargazers) - Modern open-source property-based API testing and fuzzing tool generating thousands of adversarial edge-case inputs from OpenAPI and GraphQL schemas.
* **[Kiterunner](https://github.com/assetnote/kiterunner)** [![GitHub_Stars](https://img.shields.io/github/stars/assetnote/kiterunner?style=social&color=white)](https://github.com/assetnote/kiterunner/stargazers) - Contextual content discovery and API endpoint bruteforcing tool built to uncover hidden REST, GraphQL, and shadow API routes.
* **[RESTler (Microsoft)](https://github.com/microsoft/restler-fuzzer)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/restler-fuzzer?style=social&color=white)](https://github.com/microsoft/restler-fuzzer/stargazers) - First stateful REST API fuzzing tool from Microsoft Research that automatically tests cloud services through their OpenAPI specs to uncover security and reliability bugs.
* **[InQL](https://github.com/doyensec/inql)** [![GitHub_Stars](https://img.shields.io/github/stars/doyensec/inql?style=social&color=white)](https://github.com/doyensec/inql/stargazers) - Open-source GraphQL security testing tool and Burp Suite extension for introspection analysis, query fuzzing, and authorization auditing.
* **[GraphQL Cop](https://github.com/dolevf/graphql-cop)** [![GitHub_Stars](https://img.shields.io/github/stars/dolevf/graphql-cop?style=social&color=white)](https://github.com/dolevf/graphql-cop/stargazers) - Lightweight open-source Python utility for running automated security audits against GraphQL APIs (batching attacks, field suggestions, introspection).

### 📋 OpenAPI Schema Linting, Governance & Security Auditing

* **[Spectral (Stoplight)](https://github.com/stoplightio/spectral)** [![GitHub_Stars](https://img.shields.io/github/stars/stoplightio/spectral?style=social&color=white)](https://github.com/stoplightio/spectral/stargazers) - Flexible open-source JSON/YAML linter with custom rulesets for enforcing OpenAPI, AsyncAPI, and OWASP API security standards in CI/CD.
* **[Redocly CLI](https://github.com/Redocly/redocly-cli)** [![GitHub_Stars](https://img.shields.io/github/stars/Redocly/redocly-cli?style=social&color=white)](https://github.com/Redocly/redocly-cli/stargazers) - Open-source CLI for OpenAPI linting, bundling, and governance with configurable security rulesets in CI/CD pipelines.
* **[Cherrybomb](https://github.com/blst-security/cherrybomb)** [![GitHub_Stars](https://img.shields.io/github/stars/blst-security/cherrybomb?style=social&color=white)](https://github.com/blst-security/cherrybomb/stargazers) - Open-source CLI tool that validates OpenAPI specifications against security best practices and executes targeted API parameter tests.
* **[Vacuum](https://github.com/daveshanley/vacuum)** [![GitHub_Stars](https://img.shields.io/github/stars/daveshanley/vacuum?style=social&color=white)](https://github.com/daveshanley/vacuum/stargazers) - Ultra-fast open-source OpenAPI 3 / Swagger linter written in Go (Spectral-compatible) for static API security and quality governance.

### 🔐 API Authentication, OAuth 2.0 / OIDC & Fine-Grained Authorization (RBAC / ReBAC)

* **[Keycloak](https://github.com/keycloak/keycloak)** [![GitHub_Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers) - Comprehensive open-source Identity and Access Management (IAM) server securing APIs with OAuth 2.0, OpenID Connect (OIDC), token exchange, and fine-grained authorization.
* **[Casbin](https://github.com/casbin/casbin)** [![GitHub_Stars](https://img.shields.io/github/stars/casbin/casbin?style=social&color=white)](https://github.com/casbin/casbin/stargazers) - Powerful, efficient open-source access control library supporting ACL, RBAC, ABAC, and ReBAC models across Go, Python, Node.js, Java, and Rust.
* **[Ory Hydra](https://github.com/ory/hydra)** [![GitHub_Stars](https://img.shields.io/github/stars/ory/hydra?style=social&color=white)](https://github.com/ory/hydra/stargazers) - Cloud-native open-source OAuth 2.0 and OpenID Connect (OIDC) provider built for high-throughput zero-trust API access control.
* **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers) - CNCF open-source general-purpose policy engine for decoupling and enforcing fine-grained API authorization policies across gateways and microservices.
* **[OpenFGA](https://github.com/openfga/openfga)** [![GitHub_Stars](https://img.shields.io/github/stars/openfga/openfga?style=social&color=white)](https://github.com/openfga/openfga/stargazers) - High-performance open-source Relationship-Based Access Control (ReBAC) engine created by Auth0/Okta to prevent Broken Object Level Authorization (BOLA/IDOR).
* **[Cerbos](https://github.com/cerbos/cerbos)** [![GitHub_Stars](https://img.shields.io/github/stars/cerbos/cerbos?style=social&color=white)](https://github.com/cerbos/cerbos/stargazers) - Open-source decoupled access control layer enabling developers to author context-aware, stateless authorization policies for APIs.

### 🤖 Bot Mitigation, Rate Limiting & DDoS Protection

* **[Anubis](https://github.com/TecharoHQ/anubis)** [![GitHub_Stars](https://img.shields.io/github/stars/TecharoHQ/anubis?style=social&color=white)](https://github.com/TecharoHQ/anubis/stargazers) - Open-source proof-of-work web and API scraper firewall protecting endpoints from aggressive automated bots and AI crawlers.
* **[Fail2ban](https://github.com/fail2ban/fail2ban)** [![GitHub_Stars](https://img.shields.io/github/stars/fail2ban/fail2ban?style=social&color=white)](https://github.com/fail2ban/fail2ban/stargazers) - Widely deployed open-source intrusion prevention framework that scans logs and bans malicious IPs exhibiting brute-force or API abuse patterns.
* **[CrowdSec](https://github.com/crowdsecurity/crowdsec)** [![GitHub_Stars](https://img.shields.io/github/stars/crowdsecurity/crowdsec?style=social&color=white)](https://github.com/crowdsecurity/crowdsec/stargazers) - Collaborative, open-source behavioral IPS and WAF engine blocking credential stuffing, API scraping, and brute-force attacks using crowdsourced threat intelligence.
* **[Envoy Rate Limit Service](https://github.com/envoyproxy/ratelimit)** [![GitHub_Stars](https://img.shields.io/github/stars/envoyproxy/ratelimit?style=social&color=white)](https://github.com/envoyproxy/ratelimit/stargazers) - Open-source Go/gRPC service designed to provide global distributed rate limiting for Envoy, Kong, and API gateways.

---

## ☁️ SaaS / Hosted Platforms

### 📊 Sector Overview & Market Dynamics

The global API security market is estimated at **$1.2B–$4.18B in 2025** and projected to reach **$1.5B–$5.25B in 2026** (growing at a **24%–28% CAGR**), driven by microservices, cloud-native architectures, and AI-agent traffic. The sector is **moderately fragmented** with rapid consolidation: specialized pure-play startups innovate on behavioral ML and business-logic (BOLA) detection, while the top 5–8 enterprise CDN/cybersecurity giants capture ~40%+ of consolidated spend through acquisitions and WAAP bundling.

| Platform | Description | Pricing | Free Tier Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Cloudflare API Shield](https://www.cloudflare.com/application-services/products/api-shield/)** | Edge API security suite providing automated API discovery, schema validation, mTLS authentication, anomaly detection, and adaptive rate limiting. | Starts at **$20/mo** (Pro plan for basic WAF/rate limiting); full API Shield requires Enterprise plan + paid add-on (typically **~$2,000+/mo**). | **Free forever plan:** mTLS, up to **100 saved endpoints**, **5 enabled schemas** (200 KiB combined), Block-only rule action. | **$69.06B** Market Cap / **$2.17B** FY2025 Revenue |
| **[Noname Security (Akamai API Security)](https://www.akamai.com/products/api-security)** | Comprehensive enterprise API security platform offering complete API inventory, posture management, runtime threat detection, and active CI/CD testing. | Enterprise annual subscription starting around **$25,000–$50,000+/year** based on API traffic volume and endpoints. | No self-serve free tier; offers **guided 14–30 day enterprise PoC** / API risk assessment. | **$12.56B** Akamai Market Cap / **$4.21B** FY2025 Revenue (Noname acquired for **$450M**) |
| **[Salt Security](https://salt.security)** | AI-powered API protection platform leveraging big data and behavioral ML across the API lifecycle to discover shadow APIs and block runtime attacks. | Enterprise annual subscription starting around **$30,000–$60,000+/year** based on API traffic volume and apps protected. | No self-serve free tier; offers **guided 14–30 day enterprise PoC** in staging or production. | **$1.4B** Valuation (Series D) / **$45M–$75M** Est. ARR |
| **[Traceable AI (Harness)](https://www.traceable.ai)** | End-to-end API security and observability platform powered by distributed tracing and context-aware AI to detect BOLA, fraud, and data exfiltration. | Enterprise annual subscription starting around **$25,000+/year** based on API call volume and services monitored. | No self-serve free tier; offers **guided 14–30 day enterprise PoC** with sales engineering. | **$450M+** Valuation (Series B) / **$25M–$31M** Est. ARR |
| **[Cequence Security](https://www.cequence.ai)** | Unified API Protection (UAP) platform combining API discovery, compliance auditing, runtime threat protection, and bot defense. | Enterprise annual subscription starting around **$25,000+/year** scoped to enterprise API & bot traffic. | No self-serve free tier; offers **guided API Security Risk Assessment / 14–30 day PoC**. | **$300M+** Est. Valuation / **$38M–$44M** Est. ARR |
| **[42Crunch](https://42crunch.com)** | Shift-left API security platform centered around OpenAPI static security auditing, automated conformance scanning, and lightweight API micro-firewalls. | **Individual:** **$9/mo** (1,000 tokens/mo); **Individual Pro:** **$20/mo** (3,000 tokens/mo); **Team:** **$349/mo**; Enterprise custom. | **Free forever standalone tools:** IDE extensions (VS Code, JetBrains, Eclipse) & CLI static OpenAPI audit (**300+ rules**, 0–100 score). | **~$5.4M** Est. Annual Revenue (**$20.5M–$25M** Total Funding) |

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-API-Security-Protection&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-API-Security-Protection&type=date&legend=top-left)

---

## 💖 Support

Thank you for visiting **Awesome API Security & Protection**! If this curated list helped you secure your APIs or discover new tools, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your security and engineering teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request to add new open-source tools, update SaaS pricing/metrics, or improve descriptions.

---

## 📄 License

This repository is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
