# Open SEO Research Workflows

Original native skill. Topic inspiration: the public workflow list of
OpenSEO (every-app/open-seo, MIT) — keyword research, rank tracking,
competitor insights, backlinks, site audits and AI visibility. No
third-party text, code or installer is copied; install that app only
from its original source under its own license.

## Ground rules

- Every number carries its source, market/locale, device and date.
  Search volume, difficulty and traffic estimates are third-party
  estimates, never facts; label them as such and never invent them.
- First-party data (Search Console, analytics, server logs) outranks
  third-party estimates when they disagree; say which one decided.
- Paid data APIs are pay-as-you-go: state the expected cost and the
  query count before running a batch, cache results, and never re-run
  a paid query to get the same answer. API keys live in secure
  storage or the tool's own settings, never in chat, repos or reports.
- Read-only by default. Publishing, submitting sitemaps, outreach or
  link placement, and any site change need explicit approval.

## Workflows

- **Keyword research:** start from real demand signals (Search Console
  queries, site search, sales/support questions), expand with a data
  source, then filter by intent and relevance before volume. A
  high-volume keyword the site cannot satisfy is not an opportunity.
- **Keyword clustering:** group by shared intent and shared ranking
  pages, one target page per cluster; flag clusters that would
  cannibalise an existing page instead of creating a near-duplicate.
- **Competitor analysis:** compare ranking pages, content depth,
  internal linking and backlink profiles for the same query set and
  market; report gaps the site can realistically close, not vanity
  domain scores.
- **Backlinks / link prospecting:** judge a link by topical relevance,
  real traffic and editorial placement. No paid link schemes, PBNs or
  automated outreach; prospect lists are for human review first.
- **Site audit:** crawl findings grouped by template and severity
  (indexation, canonicals, status codes, structured data, Core Web
  Vitals field data). Verify a sample of findings on the live site
  before reporting them as real; lab scores are labelled lab.
- **Rank tracking:** fixed query set, market, device and schedule;
  report movement with the ranking URL, and treat single-position
  noise as noise. Pair with Search Console clicks/impressions so
  position changes are tied to outcomes.
- **AI visibility:** fixed representative prompt set, re-run on a
  schedule, citation presence recorded per prompt. Directional only;
  keep separate from classic search reporting.
- **Local SEO:** name/address/phone consistency, category and service
  accuracy, and real reviews only — never fabricated locations,
  reviews or service areas.

## Reporting

- Lead with what changed and what to do next, prioritised by expected
  impact and effort; attach the underlying query/page table.
- State data lag, sample size and cost spent. If a data source was
  unavailable, say so instead of filling the gap with estimates.
