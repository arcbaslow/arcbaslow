# Dilshat Rakhimov

![From events to evidence. Measurement engineering.](assets/measurement-header.png)

I build analytics and tracking systems at [Good Labs](https://goodlabs.kz). My work covers event tracking, attribution and analytics audits for banks, fintech and e-commerce.

The projects here cover different parts of that work, from drafting a tracking plan to checking what a browser sends.

See my [client projects](https://goodlabs.kz/portfolio), read the [technical case studies](https://goodlabs.kz/wiki), or [get in touch](mailto:dilshat@goodlabs.kz) about a project or role.

## Pulsecheck

A Chrome DevTools extension I built to record network events, dataLayer pushes and consent changes in one timeline. It exports a session as Markdown or JSONL so you can review the event order and parameters outside the browser.

**[Install Pulsecheck from the Chrome Web Store](https://chromewebstore.google.com/detail/pulsecheck-tracking-audit/fcdnmpffnfcbfhkokkfnilicjbpjdmnp)**

[![Pulsecheck recording a demo checkout, with network events, dataLayer pushes and consent changes in one timeline.](assets/pulsecheck-session.png)](https://chromewebstore.google.com/detail/pulsecheck-tracking-audit/fcdnmpffnfcbfhkokkfnilicjbpjdmnp)

The screenshot shows a demo checkout. The store release is currently alpha.

Read an [example session](https://github.com/arcbaslow/pulsecheck/blob/main/examples/sample-session.md), look through the [source](https://github.com/arcbaslow/pulsecheck), or see [how the recorder works](https://github.com/arcbaslow/pulsecheck/blob/main/docs/architecture.md).

## Other tools

- [Figma Taxonomy Gen](https://github.com/arcbaslow/figma-taxonomy-gen) turns interactive Figma elements into a draft tracking plan and checks for design changes. [Try the included fixture](https://github.com/arcbaslow/figma-taxonomy-gen#quick-start) without a Figma account.
- [GTM Diff](https://github.com/arcbaslow/gtm-diff) compares Google Tag Manager exports, removing ID and metadata noise from the review. [Run the local example](https://github.com/arcbaslow/gtm-diff#quick-start) without Google credentials.
- [Google Analytics Agent](https://github.com/arcbaslow/google-analytics-agent) inspects GA4 data quality, funnels and property configuration through a Python CLI and MCP server.
- [Google Ads Agents](https://github.com/arcbaslow/google-ads-agents) checks campaigns, conversion tracking and budget pacing, with explicit commands for applying reviewed changes.
- [Meta Ads Agents](https://github.com/arcbaslow/meta-ads-agents) reads campaign performance, creative fatigue and Pixel/CAPI event health. It does not change the account.
- [Search Console Agent](https://github.com/arcbaslow/google-search-console-agent) investigates search performance, indexing and page experience.

Setup instructions, examples, tests and license information live in each repository. The taxonomy and audit demos use synthetic data.

## Writing

- [Tracking a funnel on a SPA you don't control](https://goodlabs.kz/wiki/fetch-xhr-interceptor-spa-funnels). Using a fetch/XHR interceptor in GTM.
- [Rebuilding an Amplitude event taxonomy](https://goodlabs.kz/wiki/amplitude-event-taxonomy-superapp). Event naming and properties for a superapp.
