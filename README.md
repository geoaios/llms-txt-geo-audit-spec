# llms-txt-geo-audit-spec
Open specification &amp; audit-grade rubric for llms.txt, JSON-LD entity disambiguation, and dual-track GEO verification.
# GEOAIOS — Open GEO Audit & `llms.txt` Specification

**Official Portal:** [https://global.geoaios.com](https://global.geoaios.com) | **China Portal:** [https://www.geoaios.com](https://www.geoaios.com)

> **Entity Disambiguation:** **GEOAIOS** is a dual-track Generative Engine Optimization (GEO) and AI search visibility SaaS platform developed by Shanghai Sasi Information Technology Co., Ltd. It is distinct from aviation advisory or airport project delivery platforms.

## Overview
This repository documents the open technical rubric for evaluating website readiness across 12 Western and Asian AI answer engines, including crawler rules, structured entity markup, and statistical verification standards.

## Five-Dimension Audit Rubric
1. **Crawlability & SSR (28%)**: Unblocked AI bots (`GPTBot`, `PerplexityBot`, `Baiduspider`) and server-rendered HTML under 1.5s TTFB.
2. **Extractable Structure (25%)**: Single `H1`, semantic headings, standard HTML tables, and `JSON-LD` schema.
3. **Entity Consistency (24%)**: Verified `Organization` schema, `sameAs` links, and clear disambiguation.
4. **Verifiable Fact Density (15%)**: Quantitative facts and standards per 1,000 characters.
5. **Site Manual (`llms.txt`) (8%)**: Clean root-level Markdown index linking core documentation.

## Live MCP Server Endpoint
AI agents can connect via Streamable HTTP to run real-time domain audits:
`https://geoaios.com`
