# Mandatory Pre-Flight Protocol

## Core Principle

Stop, ask, verify, then build.

If the required legal, technical, or content information is missing, do not generate, scaffold, or write any landing page code. Ask for the missing information first.

A commercial landing page is not production-ready only because it renders correctly. It is production-ready only when the code, legal disclosures, consent model, asset strategy, accessibility, and deployment conditions are all verified.

## 6 Security, Legal, and Technical Intake Questions

Before generating, scaffolding, or editing any code for a landing page (whether creating from scratch or modifying an existing site), halt execution and require the user to answer all 6 questions below:

1. **Target Legal Jurisdiction and Regulatory Scope**
   Which geographic market and regulatory frameworks must this page comply with (for example, EU GDPR, ePrivacy, UK GDPR, California CCPA/CPRA, or a standard global baseline)?

2. **Data Ingestion, Forms, and Transport Security**
   Does this page collect personal user data (such as lead forms, orders, bookings, or newsletter signups)? If yes, which specific fields are required, what is the secure `POST` endpoint or API over TLS/HTTPS, and has a data minimization check been verified?

3. **Asset Sourcing and Font Hosting Architecture**
   Are all typography assets (such as `.woff2` fonts), vector graphics, images, scripts, and stylesheets hosted strictly on the local origin server, or served through a compliant caching proxy that eliminates third-party CDN IP leakage?

4. **Tracking Pixels, Telemetry, and Consent Management (CMP)**
   Will the page include analytics, conversion tracking, heatmaps, or pixels (such as Google Tag Manager or Meta Pixel)? If yes, which Consent Management Platform (CMP) is designated to intercept and gate those scripts prior to explicit consent?

5. **Entity Identification and Mandatory Legal Disclosures**
   What are the official legal entity details for the footer imprint: full legal business name, registered physical office address, corporate registration number, VAT or tax identification number, and official registered contact email (including certified email where legally required)?

6. **Frontend Stack and Project Mode (New Build vs. Existing Site)**
   Are we building this frontend from scratch or editing an existing site, and which frontend stack, language, or framework should be used or preserved (such as plain HTML/CSS/JS, TypeScript, React, Next.js, Vue, Nuxt, Svelte, Astro, or an existing platform)?

## Execution Gate

If any answer is missing or ambiguous, do not proceed to implementation.
