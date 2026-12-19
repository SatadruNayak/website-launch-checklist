# Small Business Website Launch Checklist & Live Site Audit

**Author:** Satadru Nayak | **Date:** December 19, 2026  
**Audited Site:** https://satadrunayak.github.io/lighthouse-optimization/  
**Source Repository:** https://github.com/SatadruNayak/lighthouse-optimization

---

## Part 1: Small Business Website Launch Checklist

### 1. Domain & DNS
- [ ] Custom domain purchased from a reliable registrar (e.g., Cloudflare, Namecheap, Porkbun)
- [ ] DNS records (`A`, `AAAA`, `CNAME`) pointed correctly to the hosting provider
- [ ] `www` redirects cleanly to the root domain (or vice versa) to avoid duplicate URLs
- [ ] Auto-renewal and domain transfer lock enabled to prevent accidental expiration or hijacking

### 2. SSL & Security
- [ ] Valid HTTPS / SSL certificate active (padlock icon, no mixed-content warnings)
- [ ] Automatic HTTP → HTTPS redirection enforced
- [ ] Security headers configured where supported (HSTS, `X-Content-Type-Options`)
- [ ] Admin/repository accounts protected with Two-Factor Authentication (2FA)

### 3. Backups & Recovery
- [ ] Automated backups scheduled (daily/weekly) or full version control enabled (Git)
- [ ] Off-site copy stored separately from the live web server
- [ ] Restore procedure tested at least once to verify backups actually work

### 4. Analytics & Monitoring
- [ ] Privacy-friendly analytics installed (e.g., Google Analytics 4, Plausible, or Cloudflare Web Analytics)
- [ ] Google Search Console connected to track search impressions and crawl errors
- [ ] Basic uptime monitoring enabled (e.g., UptimeRobot) for downtime alerts

### 5. SEO Basics
- [ ] Unique `<title>` and `<meta name="description">` on every page
- [ ] Proper heading hierarchy (single `<h1>`, logical `<h2>`/`<h3>` structure)
- [ ] Descriptive `alt` text on all images and meaningful anchor text on links
- [ ] `lang` attribute set on `<html>` (`lang="en"`), plus `robots.txt` and `sitemap.xml` ready

### 6. Forms & Lead Capture
- [ ] Contact/inquiry form tested end-to-end (submission reaches the right inbox)
- [ ] Client-side and server-side validation active (required fields, valid email format)
- [ ] Spam protection enabled (honeypot field, Cloudflare Turnstile, or reCAPTCHA)
- [ ] Clear confirmation message shown to the user after submitting

### 7. Mobile Responsiveness
- [ ] `<meta name="viewport" content="width=device-width, initial-scale=1.0">` present
- [ ] Layout adapts cleanly to small screens (no horizontal scrolling or overlapping text)
- [ ] Buttons and links have comfortable tap targets and readable font sizes (14–16px+)
- [ ] Sufficient color contrast (WCAG AA compliant)

### 8. Speed & Performance
- [ ] Images compressed, resized, and served in modern formats (WebP/AVIF)
- [ ] Explicit `width` and `height` set on images to prevent layout shift (CLS)
- [ ] Offscreen images lazy-loaded (`loading="lazy"`) and hero image prioritized (`fetchpriority="high"`)
- [ ] Non-critical JavaScript deferred (`defer`) and fonts preconnected with `display=swap`
- [ ] Mobile Lighthouse Performance score ≥ 90

---

## Part 2: Checklist Applied to Live Site

**Target Site:** `https://satadrunayak.github.io/lighthouse-optimization/`

| Category | Status | Findings on Live Site | Action Taken / Next Step for Production |
| :--- | :---: | :--- | :--- |
| **1. Domain** | ⚠️ Subdomain | Hosted on `satadrunayak.github.io/lighthouse-optimization/` | For a real business launch, connect a custom domain via GitHub Pages `CNAME` and enable auto-renew. |
| **2. SSL** | ✅ Pass | Automatic GitHub Pages HTTPS certificate active; HTTP redirects to HTTPS. | Verified padlock and zero mixed-content warnings. |
| **3. Backups** | ✅ Pass | Full Git commit history stored on GitHub (`main` branch). | Every code change is versioned and can be rolled back instantly. |
| **4. Analytics** | ⚠️ Pending | No analytics script currently embedded (keeps page weight minimal). | Add Cloudflare Web Analytics or GA4 snippet in `<head>` before public marketing. |
| **5. SEO Basics** | ✅ Pass | **Lighthouse SEO: 100/100**. Includes `lang="en"`, meta description, descriptive links, and `alt` text. | Add `sitemap.xml` and `robots.txt` when expanding to multiple pages. |
| **6. Forms** | ⚠️ N/A (Static) | Currently a content/blog landing page without a contact form. | Add a static-friendly form handler (e.g., Formspree or Web3Forms) with spam protection for customer inquiries. |
| **7. Mobile** | ✅ Pass | **Lighthouse Accessibility: 100/100**. Responsive CSS grid, viewport meta tag, and WCAG-compliant contrast. | Verified clean mobile rendering in Lighthouse Mobile emulation. |
| **8. Speed** | ✅ Pass | **Lighthouse Performance: 94/100** (up from 78/100). WebP images, `defer` script, `preconnect` fonts, and lazy loading applied. | All 4 Lighthouse categories are in the green (94 / 100 / 96 / 100). |

---

## Summary
Applying this launch checklist confirmed that the site is **production-ready on SSL, Backups, SEO, Mobile, and Speed** (scoring **94 Performance, 100 Accessibility, 96 Best Practices, 100 SEO**). For a commercial small-business rollout, the final three pre-launch steps would be attaching a **custom domain**, adding **lightweight analytics**, and embedding a **tested contact form** with spam protection.
