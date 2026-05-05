# Task: Build the "Alkhaled" Multi-Service SEO Dashboard

## Framework: Next.js + Tailwind + Shadcn/UI
Build a unified, dark-mode-first dashboard with a persistent left-sidebar navigation exactly as shown in the reference screenshots.

## Screen 1: Master Dashboard Widgets
1. **AI Search Widget (Top Left):**
   - Features: Radar chart for "AI Visibility."
   - Metrics: Mentions and Cited Pages for ChatGPT, Google AI Overview, and Gemini.
2. **SEO Summary Widget (Top Right):**
   - Metrics: Authority Score, Organic Traffic (with % change), Organic Keywords, and Ref. Domains.
   - Integration: Data sourced from Advertools GSC aggregation.
3. **Position Tracking Widget (Middle Left):**
   - Features: Visibility % chart.
   - Metrics: Top 3, 10, 20, 100 keyword buckets with "New" and "Lost" indicators.
   - Table: Top Keywords list showing Position and Visibility.
4. **Site Audit Widget (Middle Right):**
   - Features: Semi-circle "Site Health" gauge.
   - Metrics: Total Crawled Pages (color-coded bar), Errors (Red), and Warnings (Orange).
   - Integration: Powered by RustySEO worker.

## Screen 2: Navigation & Sidebar Structure
Implement a Sidebar with the following drill-down categories:
- **SEO:** Site Audit, Site Performance, Position Tracking.
- **AI Search (GEO):** Visibility Overview, Competitor Research, Citation Analysis.
- **Local:** Listing Management, GBP Optimization, Map Rank Tracker (Bahçeşehir/Istanbul focus).
- **Content:** Article Generator, N-gram Analyzer (Advertools), Topic Finder.
- **Social:** Poster, Analytics, Media Monitoring.

## Screen 3: Traffic & Market Deep-Dive
- Build a "Market Overview" screen with sub-menus for:
    - Regional Trends (specifically targeting Turkey/Istanbul regions).
    - Audience Profile (Demographics, Socioeconomics).
    - Traffic Distribution (Direct, Referral, Organic, Paid, Social).

## Functional Requirements
- **Geo-Verification View:** Create a specialized view where I can toggle between "Global Search" and "District-Level" (UULE) results.
- **Report Center:** A popup/menu for "My Reports" featuring templates for Monthly SEO, GA4, and GSC exports.
- **Responsive Design:** Ensure all widgets stack correctly on mobile while maintaining the data-heavy "Control Center" feel.
