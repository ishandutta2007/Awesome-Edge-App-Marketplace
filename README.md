<p align="center">
  <img src="assets/banner.svg" alt="Awesome Edge App Marketplace Banner" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <img src="https://img.shields.io/badge/Edge%20%26%20Self--Hosted-Ecosystem-blue?style=flat-square" alt="Edge & Self-Hosted" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Edge App Marketplace

> **Curated Directory of Edge Extension Marketplaces, Self-Hosted One-Click App Stores, Integration & Connector Ecosystems, Plugin Architectures & WebAssembly Edge Apps**

**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source GitHub projects** for **Edge App Marketplaces**. These ecosystems allow developers to publish, discover, and install one-click edge extensions, serverless integrations, e-commerce apps, CMS plugins, automated connectors, and self-hosted application catalogs—extending core cloud, edge, and SaaS platforms without custom infrastructure plumbing.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Edge App Marketplace, Cloud Integration & Extensible SaaS Ecosystem** sector represents a **$150B+ addressable market** spanning cloud marketplaces, iPaaS/workflow automation, and self-hosted application stores. The sector is **moderately concentrated at the infrastructure layer** (where hyperscalers like AWS, Salesforce, and Shopify capture massive distribution), yet **highly fragmented at the developer-tooling and self-hosted edge layer**, with dozens of specialized open-source app stores, WebAssembly registries, and plugin frameworks competing on developer experience and data sovereignty.

---

## ☁️ SaaS / Hosted Platforms

| Platform | Description | Company Size (Revenue / Valuation) | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS Marketplace](https://amazon.com)** | Enterprise digital catalog for discovering, subscribing to, and deploying third-party SaaS, AMI, container, Helm, and AI model packages directly onto AWS accounts. | **~$184B ARR** (AWS run rate) | **$0.005–$0.01/hr+** (underlying EC2/infra pay-as-you-go; 3% SaaS / 20% AMI seller fee) | **12-month Free Tier** (750 hrs/mo `t2.micro`/`t3.micro` EC2, 5 GB S3) + **Always Free** (1M Lambda reqs/mo); 14–30 day vendor software trials (infra billed separately) |
| **[Salesforce AppExchange](https://salesforce.com)** | Enterprise cloud marketplace offering pre-built business applications, Lightning components, AI agents, and data connectors integrated into the Salesforce CRM ecosystem. | **$41.53B** FY26 revenue (~$200B+ market cap) | **$25/user/month** (Starter Suite, monthly or annual) | **Free forever (Free Suite):** Up to 2 users; **30-day free trial** for Starter Suite (no credit card required) |
| **[Shopify App Store](https://shopify.com)** | World's largest e-commerce app marketplace featuring thousands of public and custom apps extending storefronts, checkout UI extensions, fulfillment, and marketing workflows. | **$11.56B** FY25 revenue ($14.17B TTM) | **$29/month** billed annually ($39/mo monthly) for Basic; $5/mo for Starter | **3-day free trial** (no credit card required; checkout inactive until paid plan), followed by $1/mo for first 3 months promo |
| **[Atlassian Marketplace](https://atlassian.com)** | Developer ecosystem providing thousands of Forge and Connect apps, plugins, and integrations extending Jira, Confluence, Bitbucket, and Jira Service Management. | **$6.57B** FY26 revenue (~$40B–$45B market cap) | **$9.70/user/month** (Jira Standard monthly; ~$950/yr for up to 10 users) | **Free forever:** Up to 10 users, 2 GB file storage, 100 automation rule runs/month, community support |
| **[HubSpot App Marketplace](https://hubspot.com)** | Curated SaaS integration directory connecting HubSpot CRM with marketing automation, billing, customer support, and data sync extensions. | **$3.13B** FY25 revenue (~$3.7B FY26 run rate) | **$20/seat/month** (Starter list price; ~$7–$10/seat/mo promo for new customers) | **Free forever:** Up to 2 users, 1,000 marketing contacts, HubSpot branding on forms/emails/chat, basic CRM |
| **[Cloudflare App Marketplace & Integrations](https://cloudflare.com)** | Edge extension ecosystem enabling website and application owners to install third-party analytics, security, consent, and serverless Worker integrations directly at Cloudflare's global edge. | **$2.17B** FY25 revenue (~$125B market cap) | **$5/month** (Workers Paid; includes 10M requests & 30M CPU ms/mo) or **$20/domain/month** (Pro) | **Free forever:** 100,000 Workers requests/day, 10 ms CPU time/invocation, 128 MB memory, 100 Workers, 5 Cron triggers |
| **[WordPress.org Plugin Directory](https://wordpress.org)** | Massive open-ecosystem plugin marketplace offering over 60,000 free and freemium extensions for SEO, e-commerce, security, caching, and custom workflows. | **~$500M–$800M+** est. revenue (~$1.8B–$3.5B Automattic val) | **$0** for WordPress.org software & directory; WordPress.com Personal starts at **$4/month** (billed annually) | **Free forever (WordPress.com):** Subdomain only, 1 GB storage, mandatory ads, no custom plugins/themes; **WordPress.org** is 100% free (self-hosted) |
| **[Vercel Marketplace](https://vercel.com)** | First-party and partner integration hub enabling one-click provisioning and unified billing for edge databases, KV stores, AI SDK providers, and monitoring tools inside Vercel projects. | **$500M+ ARR** ($9.3B valuation) | **$20/month** per deploying seat (Pro; includes $20 usage credit & 1 TB transfer) | **Free forever (Hobby, non-commercial only):** 100 GB bandwidth, 1M edge requests, 1M function invocations, 100 deploys/day, 200 projects |
| **[Zapier App Directory](https://zapier.com)** | No-code integration marketplace connecting 7,000+ cloud applications via automated triggers, actions, and multi-step workflows. | **~$310M+ ARR** ($5B valuation) | **$19.99/month** billed annually ($29.99/mo monthly) for Professional (750 tasks/mo) | **Free forever:** 100 tasks/month, 2-step Zaps only, 15-minute polling interval, core apps only, 1 user |
| **[Netlify Integrations](https://netlify.com)** | Composable web platform marketplace allowing developers to add edge functions, authentication, CMS connectors, and observability plugins directly into Netlify build and runtime pipelines. | **~$130M ARR** ($2B valuation) | **$9/month** (Personal, 1,000 credits) or **$20/month** (Pro, 3,000 credits, unlimited members) | **Free forever:** 300 credits/month (~15 GB bandwidth at 20 credits/GB); hard limit pauses site when exhausted |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub stars (descending):

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** [![GitHub Repo stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Self-hostable workflow automation platform with a thriving community node ecosystem (`n8n-nodes-*`) enabling plug-and-play integrations across hundreds of APIs and AI tools.

- **[Grafana Plugin Catalog (`grafana/grafana`)](https://github.com/grafana/grafana)** [![GitHub Repo stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  Open-source extensible observability and plugin architecture supporting hundreds of community data-source, panel, and application plugins.

- **[Strapi (`strapi/strapi`)](https://github.com/strapi/strapi)** [![GitHub Repo stars](https://img.shields.io/github/stars/strapi/strapi?style=social&color=white)](https://github.com/strapi/strapi/stargazers)  
  Leading open-source headless CMS featuring a rich plugin marketplace for authentication, media, SEO, and custom API extensions.

- **[Coolify (`coollabsio/coolify`)](https://github.com/coollabsio/coolify)** [![GitHub Repo stars](https://img.shields.io/github/stars/coollabsio/coolify?style=social&color=white)](https://github.com/coollabsio/coolify/stargazers)  
  Self-hostable Heroku/Netlify/Vercel alternative with a built-in one-click service and app marketplace for Dockerized workloads.

- **[Dokploy (`Dokploy/dokploy`)](https://github.com/Dokploy/dokploy)** [![GitHub Repo stars](https://img.shields.io/github/stars/Dokploy/dokploy?style=social&color=white)](https://github.com/Dokploy/dokploy/stargazers)  
  Self-hosted PaaS offering an open-source template marketplace for deploying databases, analytics, and web apps in one click.

- **[Portainer (`portainer/portainer`)](https://github.com/portainer/portainer)** [![GitHub Repo stars](https://img.shields.io/github/stars/portainer/portainer?style=social&color=white)](https://github.com/portainer/portainer/stargazers)  
  Open-source container management UI supporting JSON-based App Template registries for one-click deployment of standardized Docker and Kubernetes stacks.

- **[Medusa (`medusajs/medusa`)](https://github.com/medusajs/medusa)** [![GitHub Repo stars](https://img.shields.io/github/stars/medusajs/medusa?style=social&color=white)](https://github.com/medusajs/medusa/stargazers)  
  Extensible open-source commerce engine with a modular plugin architecture for payments, fulfillment, search, and storefront integrations.

- **[Backstage (`backstage/backstage`)](https://github.com/backstage/backstage)** [![GitHub Repo stars](https://img.shields.io/github/stars/backstage/backstage?style=social&color=white)](https://github.com/backstage/backstage/stargazers)  
  Open-source internal developer portal by Spotify featuring a rich plugin ecosystem for CI/CD, observability, and service catalogs.

- **[Activepieces (`activepieces/activepieces`)](https://github.com/activepieces/activepieces)** [![GitHub Repo stars](https://img.shields.io/github/stars/activepieces/activepieces?style=social&color=white)](https://github.com/activepieces/activepieces/stargazers)  
  Open-source, TypeScript-first Zapier alternative featuring an extensible npm-based "Pieces" plugin marketplace where developers can publish and share custom app connectors.

- **[Airbyte (`airbytehq/airbyte`)](https://github.com/airbytehq/airbyte)** [![GitHub Repo stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers)  
  Open-source data integration platform featuring a massive catalog of 350+ community-contributed source/destination connectors and a low-code Connector Builder.

- **[Windmill (`windmill-labs/windmill`)](https://github.com/windmill-labs/windmill)** [![GitHub Repo stars](https://img.shields.io/github/stars/windmill-labs/windmill?style=social&color=white)](https://github.com/windmill-labs/windmill/stargazers)  
  Open-source developer platform and workflow engine with a community Hub of reusable scripts, flows, and app integrations.

- **[CapRover (`caprover/caprover`)](https://github.com/caprover/caprover)** [![GitHub Repo stars](https://img.shields.io/github/stars/caprover/caprover?style=social&color=white)](https://github.com/caprover/caprover/stargazers)  
  Open-source PaaS featuring a community-curated one-click app marketplace for instant Docker deployments.

- **[Umbrel (`getumbrel/umbrel`)](https://github.com/getumbrel/umbrel)** [![GitHub Repo stars](https://img.shields.io/github/stars/getumbrel/umbrel?style=social&color=white)](https://github.com/getumbrel/umbrel/stargazers)  
  Sleek self-hosted home and edge server OS featuring a rich visual App Store for one-click deployment of private cloud, AI, media, and Bitcoin/Lightning applications.

- **[Runtipi (`runtipi/runtipi`)](https://github.com/runtipi/runtipi)** [![GitHub Repo stars](https://img.shields.io/github/stars/runtipi/runtipi?style=social&color=white)](https://github.com/runtipi/runtipi/stargazers)  
  Modern, self-hosted open-source personal homeserver orchestrator offering a curated one-click App Store with automated Traefik reverse-proxy routing, SSL, and updates.

- **[Sandstorm (`sandstorm-io/sandstorm`)](https://github.com/sandstorm-io/sandstorm)** [![GitHub Repo stars](https://img.shields.io/github/stars/sandstorm-io/sandstorm?style=social&color=white)](https://github.com/sandstorm-io/sandstorm/stargazers)  
  Capability-based, open-source self-hostable web productivity suite featuring a granularly sandboxed App Market where every document or app instance runs in an isolated container.

- **[Fermyon Spin (`fermyon/spin`)](https://github.com/fermyon/spin)** [![GitHub Repo stars](https://img.shields.io/github/stars/fermyon/spin?style=social&color=white)](https://github.com/fermyon/spin/stargazers)  
  Open-source WebAssembly edge microservice framework leveraging OCI registries (`oras`) to package, distribute, and run portable sandboxed edge apps.

- **[Cosmos Cloud (`azukaar/Cosmos-Server`)](https://github.com/azukaar/Cosmos-Server)** [![GitHub Repo stars](https://img.shields.io/github/stars/azukaar/Cosmos-Server?style=social&color=white)](https://github.com/azukaar/Cosmos-Server/stargazers)  
  All-in-one self-hosted edge server platform uniting a built-in Docker App Marketplace, reverse proxy, anti-DDoS shield, SSO authentication, and VPN.

- **[Extism (`extism/extism`)](https://github.com/extism/extism)** [![GitHub Repo stars](https://img.shields.io/github/stars/extism/extism?style=social&color=white)](https://github.com/extism/extism/stargazers)  
  Cross-language open-source WebAssembly plug-in system enabling any application to safely load and execute untrusted user-submitted edge plugins.

- **[Kubeapps (`vmware-tanzu/kubeapps`)](https://github.com/vmware-tanzu/kubeapps)** [![GitHub Repo stars](https://img.shields.io/github/stars/vmware-tanzu/kubeapps?style=social&color=white)](https://github.com/vmware-tanzu/kubeapps/stargazers)  
  Open-source web-based dashboard and internal marketplace enabling developers to deploy and manage packaged applications (Helm, Carvel, Flux) on Kubernetes clusters.

- **[YunoHost (`YunoHost/yunohost`)](https://github.com/YunoHost/yunohost)** [![GitHub Repo stars](https://img.shields.io/github/stars/YunoHost/yunohost?style=social&color=white)](https://github.com/YunoHost/yunohost/stargazers)  
  Debian-based open-source server operating system with an extensive community-maintained catalog of hundreds of one-click self-hosted web apps, SSO integration, and automated backups.

- **[Pluggy (`pytest-dev/pluggy`)](https://github.com/pytest-dev/pluggy)** [![GitHub Repo stars](https://img.shields.io/github/stars/pytest-dev/pluggy?style=social&color=white)](https://github.com/pytest-dev/pluggy/stargazers)  
  Minimalist, battle-tested open-source Python plugin management and hook-calling framework powering `pytest`, `tox`, and custom extensible developer platforms.

---

## 🤝 How to Contribute

1. Fork this repository.
2. Add or update an entry in the appropriate section (keeping descriptions factual and links pointing to official repositories/sites).
3. Open a Pull Request!

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Edge-App-Marketplace&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Edge-App-Marketplace&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Edge App Marketplace**! If you found this curated list helpful:

- ⭐ **Star** this repository to bookmark it and help others discover it.
- 🍴 **Fork** it to customize your own ecosystem list.
- 📢 **Share** it with fellow platform engineers, plugin developers, and self-hosters.
- ☕ **Buy me a coffee / Sponsor** via the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007) to support ongoing curation and maintenance!
