# Is treg.to worth it? What a call really costs, the three early-access catches, and when you should buy elsewhere (with a $1 test run)

treg.to has no subscription, no seats and no plan tiers. You top up a prepaid balance, each call served on treg's own provider accounts is billed at that provider's published rate with a claimed 0% markup, calls made with your own provider keys are never metered, and a new verified account gets **$1.00 of credit once**. That single fact answers half the search intent behind "is treg.to worth it": there is no plan to pick and no renewal price to get ambushed by, only a rate per call.

The other half is harder, and it's what this piece is about. Three things decide whether you should put money on it: the early-access limits written into the terms (no uptime commitment, no data-retention policy, a licence that isn't the one on the footer), the guardrails that determine your worst-case bill, and the gap between an email the catalog *found* and an email you can actually send to. I'll give you verified per-task prices, the four independent quality numbers side by side, and the cases where the honest answer is to buy something else.

> **Short version for people who already know what they want:** treg.to suits agents that need a handful of cross-vendor lookups a month and nothing else. It does not suit anyone who needs sending, LinkedIn outreach, SOC 2 paperwork, or a weekly bulk pull of the same dataset. Start with the $1.00 credit, run one real task, and look at the receipt before you top up $50.
>
> 👉 [Open a treg.to account and use the $1.00 credit on one real task](https://go.treg.to/frvps)

## There are no plans, so here are the four billing paths instead

Anyone landing on treg.to looking for a pricing page with tiers will come away confused, and the confusion is the product: metering happens per call, not per month. Four paths exist, and which one your call takes decides whether it costs anything at all.

| Billing path | How you're charged | Metered? | Representative rate | Start |
| --- | --- | --- | --- | --- |
| treg shared key (default) | Provider's own rate, drawn from prepaid balance | Yes | $0.0018 per Semrush keyword; $0.0051 per row on a 292-row email run | [Use the shared-key path](https://go.treg.to/frvps) |
| BYOK (your own provider key) | Your key always wins; receipt still shows the shared-key rate for comparison | No | $0.00 | [Register a team key](https://go.treg.to/frvps) |
| OAuth to your own account | Search Console, GA4, Google Ads, Meta Ads, Business Profile run on your credentials | No | $0.00 | [Connect your own accounts](https://go.treg.to/frvps) |
| Self-hosted | Free licence; you pay providers directly | No treg fee | Your infrastructure bill | [Grab the repo route](https://go.treg.to/frvps) |

The shared key is what most people will use, and it's the only path that touches your balance. BYOK covers teams that already pay Hunter, DataForSEO or Apify directly: those calls stay free and the shared-key figure is shown only so you can see what you avoided. OAuth is the quiet win for SEO people, since Search Console and Google Ads data through your own account costs nothing. Self-hosting moves the whole thing inside your network, at the price of running Python and Postgres yourself.

There is one billing behaviour worth knowing before you rely on the archive: a repeat answer served from treg's cache after your team's first call is billed at a tenth of the rate, and a team can opt out of the archive entirely. Retries sent with the same `Idempotency-Key` (valid 24 hours) return the stored answer and cost nothing.

## What one task costs, by job

Headline endpoint counts tell you nothing about price, because rates vary by two orders of magnitude inside the same job category. These are third-party catalog reads from 28 October 2026 plus treg's own published rates, with the billing rule that matters attached.

| Job | Price | Billing detail |
| --- | --- | --- |
| Find a work email (routed across 25 providers) | $0.000495–$0.15 per hit | 1 of the 25 bills misses |
| Find a phone number (routed, 15 providers) | $0.000495–$0.7488 per hit | No provider in the route bills misses |
| Verify an email (routed, 13 providers) | $0–$0.024 per answer | 5 of the 13 bill misses |
| Hunter email finder (direct) | $0.0245 per call | Matches Hunter's $49 / 2,000-credit Starter tier |
| Google keyword volume (routed) | $0.00179–$0.09 | Both providers in the route bill misses |
| Backlinks list | $0.000179 per result (SE Ranking) to $0.024 per call (DataForSEO) | Per result or per call, by provider |
| People enrichment (`treg.people.enrich`) | Cheapest-first across 27 providers | Hard cap of $1 per call |
| Video generation | $0.28–$0.56 per success | Price reserved, charged only on success |
| Google Ads, Search Console, GA4 (your account) | Free | OAuth connection |

Read the second column as a range, not an average. The 300x spread between a $0.0005 contact lookup and a $0.15 one is the difference between a small enrichment vendor and a premium database, and treg's routing picks cheapest-first unless you name a provider.

## The real cost against the seats it replaces

The comparisons treg publishes are job-to-job, not vendor-to-vendor, and that distinction matters more than the numbers.

- **Keyword research:** a 50-keyword run cost **$0.11** in an official workflow receipt. Semrush lists at **$139/month**.
- **Backlink summaries:** 100 calls through Serpstat came to **$0.25** ($0.0025 each). Semrush plus Moz seats list at **$238/month**.
- **Keyword volume at volume:** 100 requests through DataForSEO came to **$9.00**. Semrush plus Serpstat list at **$208/month**.
- **Lead lists:** 50 companies in, 27 kept by a filter gate before any paid step, 20 verified deliverable leads out, **$2.33 total** metered, or $0.12 per deliverable lead. The same run without the gate cost $3.62 for 27 leads.

One correction to that framing, from eesel's September review: Semrush and Crunchbase in treg's catalog only run on your own key, and Hunter's own email find is $0.0245, not the sub-cent figure on the homepage panel. The cheap numbers come from *other* providers doing a similar job. If your team specifically trusts Semrush numbers, you will keep paying for Semrush and use treg for everything else.

The second correction is the one most reviews skip. The $0.0056-per-correct-email figure is a lookup cost. Budget **two to three times the list price per deliverable address** once verification and misses are counted, because a found email and a mailable email are different products.

👉 [Put $1.00 on the balance and price your own task before committing](https://go.treg.to/frvps)

## Four quality numbers that measure three different things

Independent tests of treg's contact data disagree loudly, and almost all of the disagreement comes from measuring different stages of the same funnel.

**Official receipt (292-person email run, 16 September 2026).** Of 292 exact matches, the hit rate was 90.4% and precision (exact ÷ found) 91.3%, with 5 off-domain records. The lookup cost $1.49, or $0.0051 per row and **$0.0056 per correct result**. The same receipt puts three competing tools at $10.34, $11.22 and $23.38 for the run, or $0.0395 and $0.0427 per correct result.

**treg's own deliverability test: 53%.** Slightly more than half of the emails treg's testing found verified as deliverable.

**Ephraim Austin's public test: 38%.** A single independent run on harder contacts, roughly a third of spend producing a sendable address.

**pipe0's independent test (17 October 2026): 94 of 97 phone numbers and 103 of 120 work emails returned**, a hit level pipe0 described as close to its own waterfall. The first provider tried, Blitz, answered half the email queries in under a second and agreed with other providers 96% of the time.

Precision is not deliverability. A 91.3% precision figure means the record matched the person you asked for; it says nothing about whether the mailbox accepts mail. The 53% and 38% figures are the ones that touch your sending domain. There's also a mechanism problem behind the low end: on catch-all domains, a provider's guessed address counts as a hit and ends the search, so the providers further down the waterfall never get a chance to find the confirmed address.

Two more data-shape warnings, both from documented runs. A $0.006 search for a week of LinkedIn posts returned 149 results, of which 39 were job ads, 70 were self-promotion and 4 came from companies actually hiring. And the same ICP queried across providers returned 10,403 companies and 15,873 companies; changing one industry tag dropped the count to 21. Cheap calls plus unstable definitions produce fast, confident, wrong lists.

## Three catches you have to accept before the first top-up

**1. No uptime commitment and no support commitment.** The hosted service is labelled early access, the terms state it is provided "as is" and "as available", and liability is capped at the greater of your prior 12 months' spend or US$100. Support is an email address with a stated aim of two working days, plus public GitHub issues. Delaware law governs. What this means for you: treg can be a convenience layer, never the only path in a pipeline you've promised someone will run at 8am. Keep a direct provider key as fallback for anything that matters.

**2. No SOC 2, no DPA, and a privacy policy that argues with itself.** One section says response bodies aren't stored; another says team answers are cached. A proxy sees request bodies, response bodies and the auth token, and the GDPR and EU AI Act questions asked at the Product Hunt launch never got a public answer. treg's own integration docs admit audit rows "shed under load", which makes the billing ledger the trustworthy record and the call log not. If your agent pushes customer or contact data through enrichment calls, get retention in writing first.

**3. The licence isn't the one on the marketing.** The footer and various pages say AGPL, or "100% open source under Apache 2.0". The LICENSE file is Apache 2.0 plus a term forbidding you from offering it to third parties as a hosted service without permission. That makes it source-available, not open source in the strict sense. Internal self-hosting is fine; building a resold product on the code is a conversation with the vendor.

A fourth point sits between convenience and risk: `treg upload` scans a project's `.env` against roughly 80 known providers and uploads what you approve, encrypted with a Fernet key. On the hosted service, that means one third-party server holds every key your team owns. Self-hosting keeps the keys in-house, but losing the Fernet key loses every stored secret, and leaving it unset gives you an ephemeral key that dies on restart.

👉 [Read the terms yourself, then run the $1.00 test](https://go.treg.to/frvps)

## The guardrails that set your worst-case bill

Four controls determine how bad a runaway agent can get.

The `X-Treg-Route-Max-Cost` header sets a per-call ceiling: anything above it is refused and not charged, and the **default is $1 per call, per call rather than per loop**. Routed tools bill the provider that answered plus any earlier provider in the route that charges for a miss. A team-level default ceiling of **$5 per day** on metered spend applies unless changed, and per-member daily call caps exist alongside it. An empty balance returns **HTTP 402** with a top-up link, while calls on your own keys keep working.

Failure billing is where people get surprised. Provider errors, timeouts and treg's own 503s cost $0, and a miss on a per-success tool settles at $0.00. On per-call tools, every call is billed whatever comes back, and one integration doc notes that a per-call tool can bill a 4xx caused by your own bad input. Responses over 8 MiB that need settlement return a 502 without charging; result URLs expire and generated media isn't stored. A `share_busy` 429 means treg's own account for that provider hit its limit, which is the shared-key trade-off in plain sight.

## What 4,100 endpoints actually contain

The catalog numbers have moved every time someone counted them, and the discrepancies are worth seeing rather than smoothing over. In late September the site claimed 3,700+ endpoints, the catalog API held 3,338 and 2,096 carried a verification stamp. By 28 October a third party counted 116 providers, 4,000+ on the vendor count, and 3,558 endpoints across 113 platform pages with 2,256 verified. By mid-November the site listed **4,100+ endpoints across 127 providers**.

Composition matters as much as the total. Of those 3,558 endpoints, **1,685 are social data** across 33 platforms, with Douyin alone accounting for 286. SEO and AEO is 549 endpoints, enrichment 515, advertising 317, AI generation 184, e-commerce 100, everything else 208. The advertising block is thinner than the number suggests: Google Tag Manager contributes 106 endpoints, none verified, and Google Business Profile shows as Paused.

Many LinkedIn endpoints come from third-party scrapers, which puts platform-terms and GDPR exposure on you, the caller, not on treg. The terms say so directly: you must follow each upstream provider's terms for the data you receive, and some providers restrict reselling, redistributing or storing it.

One behavioural detail that shapes results: by default your agent picks the provider, not you. eesel scored that 3/5, noting that comparisons exist but the agent chooses unless instructed. treg later added rankings pages with "most reliable" and "fastest" views for the same job, which is worth pointing your agent at.

## How it has been rated

Four reviews, four different rubrics, no meaningful way to average them. eesel (29 September) gave subscores rather than a total: 5/5 for per-call price, catalog breadth, setup speed and BYOK fairness; 3/5 for provider selection and licence clarity; 2/5 for reliability/SLA and for data and compliance documentation. syncgtm (28 October) rated it **3.9/5**, calling it the fastest way to wire multiple paid data sources into an agent with unusually transparent per-call pricing. jantegze (22 October) scored it **5.9/10** and said plainly it's good for experiments, not a team's main pipeline; the author disclosed he hadn't tested it hands-on. reviewramble (13 November) gave **3.6/5**, with the summary that it works if you're comfortable handing a young service both your spend and your API keys. The GitHub repo sat at 7,908 stars with 311 open issues and pull requests in mid-November, and every release so far is tagged pre-release.

Real usage numbers, all as reported by third parties rather than first-hand tests: an agency founder had Claude pull every dentist in Sydney and got 1,000 businesses, 953 phone numbers, 713 websites and 300+ emails in three minutes for **$3.75**; a solo marketer collected 40+ leads with verified work emails from X and Reddit in under ten minutes for about **$0.80**. LinkedIn posts calling it a "Clay killer" with sub-cent leads circulate widely; treat those as social-media claims, not measurements.

## When treg.to is the wrong purchase

Skip it if any of these describe you.

You need to send email, warm up domains, run LinkedIn sequences or handle replies. treg does none of it, and the alternatives bundle all of it. You pull the same dataset in bulk every week; a direct provider contract gets cheaper as volume rises, since treg's per-call rates track entry tiers. You need SOC 2, a DPA or a written retention policy for procurement. You want a recruiter interface or ATS integration; there's no UI, only an agent and a CLI. You need one premium vendor's exact numbers; run that vendor's own key.

| Alternative | What it covers | Published price | Better fit when |
| --- | --- | --- | --- |
| Monid | One key and balance for 1,700+ data APIs and scrapers | Per call from about $0.0013; $1 free credit | You want a similar model with stronger funding behind it |
| Exa | AI search API plus Websets for building verified lists | API from $4 per 1,000 searches; Websets from $49/mo; SOC 2 | Search quality and a compliance report matter more than breadth |
| Context.dev | Scraping, crawling, company data, people enrichment, page monitoring | 1,000 free credits/mo; from $19/mo; SOC 2 | You need one vendor with paperwork, not 127 without |
| Hunter | Email finding and verification, Chrome extension, API | 50 free credits/mo; from $34/mo billed yearly | Email finding is the entire job |
| RocketReach | Email and phone finding, 700M+ profiles, ATS integration | From $19/mo billed yearly | Recruiting workflows with ATS hand-off |
| Leadsforge + Salesforge | 500M+ contacts plus sending, warmup, LinkedIn steps, reply handling | Leadsforge from $49/mo for 2,000 credits; 1 credit per verified email charged only when found, 10 per phone; 1,000 free searches/mo | You need the whole outbound chain, not just the data |
| RouterGrowth | People search, contacts, LinkedIn outreach, cold email | Per call, plus $99–$499/mo plans that cut per-call margin | You accept LinkedIn account risk in exchange for outreach |

## The decision rule

One-off, cross-vendor, small-volume queries that an agent triggers mid-task: treg.to is the cheapest way to stop buying seats you'll use twice. The 0% markup claim held up in a spot check against Hunter's own Starter rate, the $1-per-call ceiling caps a runaway loop, and the $1.00 credit lets you price your actual job before committing.

Weekly repeated pulls of the same dataset, or anything where a single provider handles most of your volume: go direct, manage one key, pay less per row.

Anything involving sending, warmup, LinkedIn steps or reply handling: a different tool entirely.

Two things to settle before you top up. Decide how much of your team's key inventory you're willing to park on someone else's server, because `treg upload` makes that a one-command decision, and consider self-hosting if the answer is "none". And keep production dependencies off a pre-release beta with no uptime commitment, whatever the per-call price says.

👉 [Start with the $1.00 credit and see what your own task costs](https://go.treg.to/frvps)
