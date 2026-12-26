# Legal, Privacy, Licensing, and Accessibility Guidelines

> Credits and acknowledgments: Architectural patterns, design constraints, and frontend standards credited to [waybetterui (waybetterui)](https://github.com/waybetterui).

## 1. Zero Third-Party Asset Leakage (GDPR and ePrivacy)

### 1.1. Absolute Prohibition of Remote Fonts

- Never load fonts via external CDNs (`fonts.googleapis.com`, `fonts.gstatic.com`, Adobe Typekit, or Adobe Fonts). Transferring visitor IP addresses to third-party servers without verifiable prior consent violates GDPR (for example, the Munich Regional Court ruling).
- Fonts must be locally self-hosted using optimized `.woff2` files on the local origin server, or rely exclusively on a native system font stack (`system-ui`, `-apple-system`, `BlinkMacSystemFont`, `sans-serif`).

### 1.2. Absolute Prohibition of Public Asset CDNs

- Never hotlink icon packs, vendor stylesheets, or scripts from public CDNs (`cdnjs.cloudflare.com`, `unpkg.com`, `cdn.jsdelivr.net`, FontAwesome CDN).
- Bundle and self-host all client-side dependencies locally to prevent external IP leakage and mitigate supply-chain security risks.

### 1.3. Third-Party Embeds and Dynamic Tracking Scripts

- **Zero Unconsented Telemetry**: Do not inject tracking scripts (Google Analytics, Google Tag Manager, Meta Pixel, TikTok Pixel, Hotjar, or heatmaps) into the markup without an explicit Consent Management Platform (CMP) blocking execution before consent.
- **No Client-Side Pre-Tracking**: Never initiate tracking calls or store tracking identifiers in cookies, `localStorage`, `sessionStorage`, or `IndexedDB` prior to explicit opt-in consent.
- **Prohibition of Direct Third-Party Iframes**: Never directly embed dynamic maps (`<iframe src="https://maps.google.com/...">`), YouTube, or Vimeo players on initial page load. Provide a static local placeholder image, a vector SVG map, or an explicit two-click ("Click to Load") consent gateway.

## 2. Cookie Policy, Consent Architecture, and Storage Hygiene

### 2.1. Zero Non-Essential Storage Prior to Explicit Consent

- Never set any cookies, `localStorage` keys, `sessionStorage` records, or `IndexedDB` entries before the user grants active, affirmative opt-in consent.
- Strictly classify all storage into technical categories:
  - **Strictly Necessary / Technical**: Essential for routing, security and CSRF validation, and shopping cart persistence (consent exempt, disclosure mandatory).
  - **Analytics and Performance**: Usage metrics and diagnostics (prior opt-in consent mandatory).
  - **Marketing and Profiling**: Advertising IDs, tracking pixels, and retargeting containers (prior opt-in consent mandatory).

### 2.2. Elimination of Deceptive Consent Banners (Dark Pattern Ban)

- **Symmetrical Action Buttons**: The "Reject All" button must match the "Accept All" button in size, visual prominence, color contrast, and font weight. Never hide rejection inside secondary menus or text links.
- **Prohibition of Cookie Walls**: Rejecting non-essential cookies must never block access to public content or restrict core site functionality.
- **No Inferred Consent**: Scrolling, navigating, browsing, or inactivity does not constitute valid legal consent.

### 2.3. Persistent Consent Revocation

- Users must be able to change or revoke their consent choices at any time via a persistent, easily accessible interactive link or button (such as "Cookie Preferences") placed in the main footer.

## 3. Deceptive Marketing and Dark Patterns Ban (Omnibus Directive and FTC)

### 3.1. Zero False Urgency and Simulated Scarcity

- Strictly prohibit fake countdown timers (such as "Special offer ends in 04:59") that loop or reset on page refresh.
- Strictly prohibit fabricated inventory counters or synthetic activity tickers (such as "Only 1 item left in stock!" or "Customer X just purchased this item").

### 3.2. No Pre-Selected Opt-In Checkboxes

- All form checkboxes (newsletter subscriptions, marketing permissions, secondary service opt-ins) must remain unchecked by default. Consent must be an explicit, voluntary, affirmative action.

### 3.3. Full Commercial Transparency

- Never obscure recurring billing conditions, service contracts, mandatory surcharges, or auto-renewal terms in microscopic typography or deceptive collapsed accordions.

## 4. Asset Licensing, Intellectual Property, and Hotlinking

### 4.1. Prohibition of Media Hotlinking

- Never embed external image, video, or audio files directly from third-party domains without local ownership.
- All visual assets must be locally hosted, verified royalty-free assets (such as self-hosted CC0 or Unsplash/Pexels with explicit commercial license clearance), or proprietary assets owned by the client. Verify commercial usage rights before production.

### 4.2. Trademark Clearance and Fake Endorsements

- Do not render third-party trademarked badges, payment network logos, or review platform marks (such as Google Reviews or Trustpilot) without authorization, documented partnership status, or verified customer ratings.

## 5. Web Accessibility Mandates (EAA and WCAG 2.1 AA)

### 5.1. Color Contrast Requirements

- Maintain at least a `4.5:1` contrast ratio for normal and standard body copy.
- Maintain at least a `3:1` contrast ratio for large text, headers, and interactive UI boundaries against their respective backgrounds.

### 5.2. Semantic HTML and Assistive Technology Architecture

- Use semantic HTML and never replace functional interactive elements with generic containers. Do not use `<div onclick="...">` or `<span onclick="...">` in place of native `<button>` or `<a>` elements with full keyboard operability (`Enter`, `Space`) and screen reader support.
- Provide concise, descriptive `alt` text for every informative image.
- Use `alt=""` or `aria-hidden="true"` for purely decorative images.

### 5.3. Keyboard Focus Visibility

- Never suppress the browser's native focus indicator (`outline: none` or `outline: 0`) unless replaced by an equally prominent, high-contrast `:focus-visible` state.
- Ensure full keyboard navigation across all interactive controls.

## 6. Mandatory Legal Disclosures and Footer Architecture

Every commercial or public-facing landing page must include persistent, direct footer links to:

1. **Privacy Policy** (detailed description of personal data processing, retention, and user rights).
2. **Cookie Policy / Consent Manager** (comprehensive disclosure of technical and tracking storage plus a persistent management trigger).
3. **Legal Notice / Imprint (Impressum)**:
   - Full Legal Business Name
   - Registered Physical Office Address
   - Corporate Registration Number and VAT / Tax ID
   - Direct contact channels (Official Operational Email and certified email where legally required)
4. **Terms and Conditions** (clear operational terms governing sales, bookings, or service provision).
