---
name: backlinko-research
description: Backlinko's data-backed SEO ranking-factor findings from their 11.8M Google search results study. Use when you need correlation-based evidence on what actually moves rankings (backlinks, content depth, page speed, titles, URLs, schema, dwell time) to justify or prioritize SEO recommendations.
---

# Backlinko: Original Research & Ranking Factors

**Source:** https://backlinko.com/search-engine-ranking

This skill summarizes Backlinko's flagship correlation study, "We Analyzed 11.8 Million
Google Search Results. Here's What We Learned About SEO," run with data partner Ahrefs
(content scoring via Clearscope.io). It is a *correlation* study, not causation — use it to
prioritize effort, not to claim guaranteed cause-and-effect.

## When to use
- A client or teammate asks "does X actually affect rankings?" and you want evidence.
- You need to prioritize an SEO backlog (where to spend effort first).
- You want to push back on SEO myths (e.g. "longer = better", "schema boosts rankings").
- You're writing an audit/strategy doc and need data-backed justification with real numbers.
- You're deciding whether to invest in links vs. content depth vs. technical tweaks.

Do NOT use it as a substitute for live SERP analysis of the specific keyword in question —
these are aggregate correlations across 11.8M results, not per-query truth.

## Key findings
All numbers below are stated directly on the study page.

### Backlinks & domain authority (strongest signal)
- The **#1 result has 3.8x more backlinks** than positions #2–#10.
- The **#1 result has ~3x more referring domains** than positions #2–#10.
- **~95% of all pages have zero backlinks** — most content never earns a single link.
- **Domain Rating (site-level authority) strongly correlates** with rankings.
- **URL Rating (page-level authority) shows only a weak correlation**; median URL Rating
  is ~11–12 for first-page results (avg ~11.2), barely differing between positions 1–6
  and 7–10.
- Link **diversity matters**: top pages have more distinct referring domains, not just
  more raw links.

### Content comprehensiveness (strong signal)
- Strong correlation between a higher **Clearscope Content Grade** (topic coverage) and
  higher rankings.
- Roughly **each 1-point Content Grade increase ≈ one position improvement** within the
  top 30. Covering a topic thoroughly beats covering it shallowly.

### Word count (NOT a direct signal)
- Average first-page result is **1,447 words**.
- **No direct correlation** between raw word count and ranking position — word count is
  evenly distributed across the top 10. Depth of coverage (above) matters; length alone
  does not.

### User engagement / dwell time (strong signal)
- Average time on site for first-page results is **2.5 minutes (~150 seconds)**.
- Strong correlation between **above-average time-on-site** and higher rankings.
- Roughly **+3 seconds of time-on-site correlates to one position improvement**.

### Page speed (NOT a signal here)
- Average first-page load time is **1.65 seconds**.
- **Zero correlation** between page loading speed and first-page rankings in this dataset.
  (Note: this measures position among already-fast first-page pages — speed is still a UX
  and crawl-budget concern.)

### Title tags & H1 tags ("ticket to entry," not a boost)
- **65–85% of first-page titles** match the keyword exactly or partially.
- **60–80% of first-page H1s** match the keyword exactly or partially.
- **Essentially zero correlation** between keyword-optimized titles/H1s and *higher*
  rankings. They appear to be table stakes for ranking at all, not a lever to climb.

### URL length (slight signal)
- Average first-page URL is **66 characters**.
- URLs at position #1 are about **9.2 characters shorter** than position #10.
- Most first-page URLs fall in the **40–100 character** range. Shorter URLs show a slight
  ranking advantage.

### Schema markup (NOT a signal)
- Only **72.6% of first-page results use Schema**.
- **No correlation** between schema implementation and rankings (it drives rich results /
  CTR, not ranking position).

### HTML page size (NOT a signal)
- **No correlation** between page size in bytes and rankings.

## Actionable takeaways
Map each finding to what to actually do:

1. **Prioritize earning links from diverse domains.** Backlinks (3.8x at #1) and referring
   domains (~3x) are the clearest correlate. Pursue distinct referring domains over volume
   from the same sites. Since ~95% of pages have zero links, even a handful is differentiating.
2. **Build domain-level authority, not just page-level.** Domain Rating correlates far more
   than URL Rating — invest in the whole site's link profile and topical authority, not just
   one page.
3. **Write comprehensive, in-depth content.** Use a topic-coverage tool (Clearscope or
   equivalent) and improve content grade — each point ≈ ~1 position. Cover the topic fully.
4. **Optimize for dwell time, not word count.** Target engagement (~2.5 min benchmark):
   strong intros, scannable structure, media, internal links. Do NOT pad word count for its
   own sake — 1,447 is just the average, not a target.
5. **Treat keyword-optimized titles/H1s as mandatory baseline, not a growth lever.** Include
   the target keyword in the title and H1 to qualify, then move effort to links and depth.
6. **Keep URLs short and clean** (~66 chars or fewer, target the 40–100 range). Minor edge,
   low cost.
7. **Don't expect schema or raw page speed to lift rankings in this dataset.** Implement
   schema for rich snippets/CTR and keep pages fast for UX and crawl efficiency — but don't
   bill them as ranking boosters.
8. **Ignore page-size optimization as a ranking play.** No correlation; spend effort elsewhere.
9. **Frame everything as correlation.** When reporting, say "correlates with" not "causes."

## Checklist
- [ ] Cited the source URL when using any of these numbers.
- [ ] Stated findings as correlation, not causation.
- [ ] Prioritized backlinks + diverse referring domains as the top lever.
- [ ] Recommended building site-wide Domain Rating, not just one page's authority.
- [ ] Pushed content depth / topic coverage over raw word count.
- [ ] Set a dwell-time / engagement goal (benchmark ~2.5 min) rather than a length target.
- [ ] Confirmed target keyword is in title + H1 as a baseline (not as a "boost").
- [ ] Kept URLs short and clean (~66 chars).
- [ ] Did NOT promise ranking gains from schema, page speed, or HTML page size.
- [ ] Cross-checked the specific keyword's live SERP rather than relying on aggregates alone.
