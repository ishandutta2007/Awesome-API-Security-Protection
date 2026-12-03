# Awesome-API-Security-Protection

# Awesome API Security & Protection [![Awesome](https://awesome.re)](https://awesome.re)

Top API Security Protection (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source API security & protection software, API posture management & runtime threat detection platforms (Salt Security / Noname / Akamai API Security alternatives), Web Application & API Firewalls (WAAP / WAF), API fuzzing & OWASP API Top 10 security scanners, OpenAPI schema validators & linters, OAuth 2.0 / OIDC & Zero Trust authorization engines, and commercial SaaS API security platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [API Discovery, Posture Management & Runtime Threat Detection (Salt / Noname Alternatives)](#api-discovery-posture-management--runtime-threat-detection-salt--noname-alternatives)
  - [Web Application & API Protection (WAAP), WAFs & Reverse Proxies](#web-application--api-protection-waap-wafs--reverse-proxies)
  - [API Security Testing, Fuzzing & OWASP API Top 10 Scanners](#api-security-testing-fuzzing--owasp-api-top-10-scanners)
  - [OpenAPI Schema Linting, Governance & Security Auditing](#openapi-schema-linting-governance--security-auditing)
  - [API Authentication, OAuth 2.0 / OIDC & Fine-Grained Authorization (RBAC / ReBAC)](#api-authentication-oauth-20--oidc--fine-grained-authorization-rbac--rebac)
  - [Bot Mitigation, Rate Limiting & DDoS Protection](#bot-mitigation-rate-limiting--ddos-protection)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### API Discovery, Posture Management & Runtime Threat Detection (Salt / Noname Alternatives)

* [Akto](https://akto.io) - Leading open-source API security platform providing automated API discovery, sensitive data exposure detection, and 1,000+ built-in OWASP API Top 10 security tests. ([Source Code](https://github.com))
* [APIClarity (Cisco)](https://github.com) - Open-source cloud-native API visibility and security tool utilizing service mesh/eBPF traffic capture to reconstruct OpenAPI specs, detect shadow/zombie APIs, and flag schema drift.
* [API Firewall (Wallarm)](https://github.com) - High-performance open-source cloud-native API proxy written in Go that blocks malformed requests and responses via strict OpenAPI 3.0 and GraphQL schema validation.
* [Levo.ai (Open-Source Traffic Collectors / eBPF Sensors)](https://levo.ai) - Open-source eBPF-based API observability and sensor collectors for passive API inventory discovery and PII/sensitive data mapping. ([Source Code](https://github.com))

### Web Application & API Protection (WAAP), WAFs & Reverse Proxies

* [Coraza WAF](https://coraza.io) - Enterprise-grade, open-source Web Application and API Firewall written in Go, 100% compatible with OWASP ModSecurity Core Rule Set (CRS) and Envoy/Caddy. ([Source Code](https://github.com))
* [OWASP ModSecurity Core Rule Set (CRS)](https://coreruleset.org) - Industry-standard open-source set of generic attack detection rules protecting APIs and web apps against SQLi, XSS, SSRF, and protocol anomalies. ([Source Code](https://github.com))
* [SafeLine WAF (Chaitin)](https://chaitin.com) - Self-hosted open-source Web Application & API Firewall powered by semantic analysis algorithms for low false-positive threat blocking and bot defense. ([Source Code](https://github.com))
* [BunkerWeb](https://bunkerweb.io) - Next-generation open-source WAF and reverse proxy built on NGINX featuring ModSecurity, automated antibot challenges, rate limiting, and bad-behavior banning. ([Source Code](https://github.com))
* [open-appsec (Check Point)](https://openappsec.io) - Open-source machine-learning-based preemptive WAF and API security engine that adapts automatically to block zero-day attacks without manual signatures. ([Source Code](https://github.com))

### API Security Testing, Fuzzing & OWASP API Top 10 Scanners

* [OWASP ZAP (Zed Attack Proxy)](https://zaproxy.org) - World's most widely used open-source web and API security scanner supporting OpenAPI, GraphQL, and SOAP automated vulnerability scanning in CI/CD. ([Source Code](https://github.com))
* [Nuclei (ProjectDiscovery)](https://projectdiscovery.io) - Fast, customizable open-source vulnerability scanner powered by YAML templates for detecting API misconfigurations, exposed endpoints, and CVEs. ([Source Code](https://github.com))
* [RESTler (Microsoft)](https://github.com) - First stateful REST API fuzzing tool from Microsoft Research that automatically tests cloud services through their OpenAPI specs to uncover security and reliability bugs.
* [Schemathesis](https://schemathesis.io) - Modern open-source property-based API testing and fuzzing tool generating thousands of adversarial edge-case inputs from OpenAPI and GraphQL schemas. ([Source Code](https://github.com))
* [InQL](https://github.com) - Open-source GraphQL security testing tool and Burp Suite extension for introspection analysis, query fuzzing, and authorization auditing.
* [GraphQL Cop](https://github.com) - Lightweight open-source Python utility for running automated security audits against GraphQL APIs (batching attacks, field suggestions, introspection).
* [jwt_tool](https://github.com) - Open-source toolkit for validating, forging, scanning, and tampering with JSON Web Tokens (JWTs) during API penetration testing.

### OpenAPI Schema Linting, Governance & Security Auditing

* [Spectral (Stoplight)](https://stoplight.io) - Flexible open-source JSON/YAML linter with custom rulesets for enforcing OpenAPI, AsyncAPI, and OWASP API security standards in CI/CD. ([Source Code](https://github.com))
* [Vacuum](https://quobix.com) - Ultra-fast open-source OpenAPI 3 / Swagger linter written in Go (Spectral-compatible) for static API security and quality governance. ([Source Code](https://github.com))
* [Cherrybomb](https://github.com) - Open-source CLI tool that validates OpenAPI specifications against security best practices and executes targeted API parameter tests.

### API Authentication, OAuth 2.0 / OIDC & Fine-Grained Authorization (RBAC / ReBAC)

* [Keycloak](https://keycloak.org) - Comprehensive open-source Identity and Access Management (IAM) server securing APIs with OAuth 2.0, OpenID Connect (OIDC), token exchange, and fine-grained authorization. ([Source Code](https://github.com))
* [Ory Hydra & Ory Keto](https://ory.sh) - Cloud-native open-source OAuth 2.0 / OIDC provider (Hydra) and Google Zanzibar-inspired permission engine (Keto) for zero-trust API access control. ([Source Code](https://github.com))
* [Open Policy Agent (OPA)](https://openpolicyagent.org) - CNCF open-source general-purpose policy engine for decoupling and enforcing fine-grained API authorization policies across gateways and microservices. ([Source Code](https://github.com))
* [OpenFGA](https://openfga.dev) - High-performance open-source Relationship-Based Access Control (ReBAC) engine created by Auth0/Okta to prevent Broken Object Level Authorization (BOLA/IDOR). ([Source Code](https://github.com))
* [Cerbos](https://cerbos.dev) - Open-source decoupled access control layer enabling developers to author context-aware, stateless authorization policies for APIs. ([Source Code](https://github.com))

### Bot Mitigation, Rate Limiting & DDoS Protection

* [CrowdSec](https://crowdsec.net) - Collaborative, open-source behavioral IPS and WAF engine blocking credential stuffing, API scraping, and brute-force attacks using crowdsourced threat intelligence. ([Source Code](https://github.com))
* [Envoy Rate Limit Service](https://github.com) - Open-source Go/gRPC service designed to provide global distributed rate limiting for Envoy, Kong, and API gateways.
* [Anubis](https://github.com) - Open-source proof-of-work web and API scraper firewall protecting endpoints from aggressive automated bots.

---

## SaaS / Hosted Platforms

* [Cloudflare API Shield](https://cloudflare.com) - Edge API security suite providing automated API discovery, schema validation, mTLS authentication, anomaly detection, and adaptive rate limiting.
* [Salt Security](https://salt.security) - Pioneering AI-powered API protection platform leveraging big data and behavioral ML across the API lifecycle to discover shadow APIs and block runtime attacks.
* [Noname Security (Akamai API Security)](https://akamai.com) - Comprehensive enterprise API security platform offering complete API inventory, posture management, runtime threat detection, and active CI/CD testing.
* [42Crunch](https://42crunch.com) - Shift-left API security platform centered around OpenAPI static security auditing, automated conformance scanning, and lightweight API micro-firewalls.
* [Traceable AI (Harness)](https://traceable.ai) - End-to-end API security and observability platform powered by distributed tracing and context-aware AI to detect BOLA, fraud, and data exfiltration.
* [Cequence Security](https://cequence.ai) - Unified API Protection (UAP) platform combining API discovery, compliance auditing, runtime threat protection, and bot defense.
