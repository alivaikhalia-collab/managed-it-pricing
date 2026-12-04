# Managed IT Services Pricing (2026): What MSPs Charge and Why

An open, plain-English reference on managed IT services cost. It covers the main pricing models, what pushes a quote up or down, and the questions worth asking before you sign.

Includes a free [cost calculator](https://alivaikhalia-collab.github.io/managed-it-pricing/) and a [JSON file of benchmark ranges](data/msp-pricing-ranges.json) you can reuse.

> Last reviewed: December 2026. Figures are planning ranges, not quotes. See [Methodology](#methodology).

---

## Quick answer

Most small and mid-size businesses in the US pay **$100 to $250 per user per month** for fully managed IT in 2026. Basic plans start lower. Plans with 24/7 security monitoring and compliance work run higher, often $250 to $400 per user.

For a 25-person office, that works out to roughly **$3,000 to $6,000 per month**, before one-time onboarding.

| Plan level | Typical monthly range | What it usually covers |
|---|---|---|
| Basic | $75 to $125 per user | Remote help desk, patching, monitoring, antivirus |
| Standard | $125 to $200 per user | Basic, plus on-site visits, backup, Microsoft 365 admin, vendor management |
| Premium | $200 to $325+ per user | Standard, plus managed detection and response, compliance support, IT planning, 24/7 coverage |
| Co-managed | $75 to $150 per user | Tools and backup support for a company that keeps its own IT staff |
| On-demand (break/fix) | $125 to $300 per hour | Fixes only, no monitoring or prevention |

---

## Contents

1. [Pricing models](#pricing-models)
2. [Worked examples](#worked-examples)
3. [What drives the price](#what-drives-the-price)
4. [What is often not included](#what-is-often-not-included)
5. [Regional notes: Southern California](#regional-notes-southern-california)
6. [Questions to ask before you sign](#questions-to-ask-before-you-sign)
7. [How to compare two quotes](#how-to-compare-two-quotes)
8. [FAQ](#faq)
9. [Methodology](#methodology)
10. [Contributing](#contributing)

---

## Pricing models

MSP pricing comes in a few standard shapes. Many providers mix two of them in one proposal.

### Per user

You pay a flat fee for each employee. That fee covers every device the person uses: laptop, desktop, phone and tablet.

- **Works well when:** most staff carry two or more devices.
- **Watch for:** how part-time staff, contractors and shared mailboxes are counted.

### Per device

You pay for each managed endpoint. Servers, firewalls and switches are priced on their own lines.

Common planning bands:

- Workstations: $40 to $100 per device
- Servers: $150 to $400 per server
- Network gear or a whole site: $25 to $150 per device or site

- **Works well when:** several people share one computer, such as shift work, clinics or shop floors.
- **Watch for:** device sprawl. Every new phone or tablet adds a line.

### Tiered bundles

The provider sells two to four packages, often named Bronze, Silver and Gold. Each tier adds services. Most tiered plans are still billed per user under the hood.

- **Works well when:** you want a clear menu.
- **Watch for:** a key service, like backup or security training, sitting one tier above where you landed.

### Flat fee

One monthly number covers a defined environment. It is easy to budget. It is also the hardest to compare, because the scope lives in the contract, not the price.

### Co-managed

Your in-house IT person or team keeps the work they do well. The MSP fills gaps: monitoring tools, after-hours coverage, security, or projects. Prices are lower per user because the provider handles less.

### Break/fix (hourly)

You call when something breaks and pay by the hour. There is no monthly fee, but there is also no monitoring, patching or prevention. Costs are hard to predict.

---

## Worked examples

All examples use the ranges in [`data/msp-pricing-ranges.json`](data/msp-pricing-ranges.json).

**10-person office, basic plan, per user**

- 10 users x $75 to $125 = **$750 to $1,250 per month**
- Note: many providers set a monthly minimum. Small offices often hit it.

**25-person office, standard plan, per user**

- 25 users x $125 to $200 = **$3,125 to $5,000 per month**
- Yearly: about $37,500 to $60,000

**25-person office, same setup, per device**

- 30 workstations x $40 to $100 = $1,200 to $3,000
- 2 servers x $150 to $400 = $300 to $800
- 1 site (firewall, switches, Wi-Fi) x $75 to $150
- Total: **$1,575 to $3,950 per month**, but usually with fewer services bundled

**60-person firm, premium plan with compliance**

- 60 users x $200 to $325 = **$12,000 to $19,500 per month**
- Compliance programs often add 10% to 25% on top

Want your own numbers? Use the [calculator](https://alivaikhalia-collab.github.io/managed-it-pricing/).

---

## What drives the price

Two offices with the same headcount can get very different quotes. These are the usual reasons.

1. **Count the users and devices.** More endpoints means more patching, monitoring and licenses.
2. **Check the support hours.** Business-hours support costs less than 24/7 coverage with a live engineer on call.
3. **Look at the security stack.** Basic antivirus is cheap. Endpoint detection and response (EDR), a 24/7 security operations center (SOC), and email filtering add real cost.
4. **Factor in compliance.** HIPAA, PCI DSS, SOC 2 or CMMC work means policies, logging, audits and reports.
5. **Assess the current state.** Old servers, no documentation and shared passwords mean more cleanup at the start.
6. **Count your locations.** Each extra office adds network gear and travel time for on-site visits.
7. **Review your servers and cloud.** On-site servers, Azure or AWS workloads and line-of-business apps all need care.
8. **Read the contract length.** Longer terms often lower the monthly rate. They also lock you in.
9. **Decide on on-site needs.** Remote-only plans cost less than plans with scheduled on-site days.

---

## What is often not included

The monthly fee rarely equals your full IT bill. Ask about each of these.

1. **Onboarding.** A one-time setup fee. It covers discovery, documentation and tool rollout.
2. **Software licenses.** Microsoft 365, Google Workspace and line-of-business apps are often billed separately.
3. **Hardware.** New laptops, firewalls and servers are almost always extra.
4. **Projects.** Office moves, migrations and new builds are usually quoted on their own.
5. **After-hours work.** Some plans charge extra for nights and weekends.
6. **Third-party vendor time.** Calls with your phone company or software vendor may be billed.
7. **Cyber insurance requirements.** Insurers may require MFA, EDR and backup tests that sit outside a basic plan.

---

## Regional notes: Southern California

Prices in Los Angeles, Pasadena and Orange County tend to sit in the middle to upper part of national ranges. A few local factors explain why.

1. **Labor costs.** California engineers cost more to employ. That shows up in per-user rates and hourly rates.
2. **Drive time.** An on-site visit from Pasadena (91101) to an office in Irvine (92618) can take over an hour each way at rush hour. Plans with on-site days price that in.
3. **State privacy law.** The CCPA and CPRA put real duties on businesses that handle California resident data. Expect more logging and policy work.
4. **Disaster planning.** Wildfire, power shutoffs and earthquake risk make offsite backup and tested recovery a must, not an add-on.
5. **Industry mix.** Healthcare, legal, finance and entertainment firms are common in the region. Each brings its own compliance and security needs.

---

## Questions to ask before you sign

Bring this list to every MSP call. Ask for the answers in writing.

1. **Define a user.** How are part-time staff, contractors and shared accounts billed?
2. **List what is in scope.** Get a line-by-line list of included services.
3. **Name what is out of scope.** What is the hourly rate for work outside the plan?
4. **State the response times.** What is the target time for urgent, high and normal tickets?
5. **Confirm after-hours coverage.** Is it a live person, an on-call engineer, or email only?
6. **Explain onboarding.** What does it cost, and what do you get at the end?
7. **Describe the security stack.** Which tools are included for EDR, email filtering, MFA and backup?
8. **Show the backup tests.** How often are restores tested, and will you share the results?
9. **Clarify ownership.** Are admin accounts, licenses and documentation kept in your company's name?
10. **Explain the exit.** What happens to your data and passwords if you leave?
11. **Check price changes.** Can the rate rise during the term? By how much?
12. **Ask for references.** Can you speak to a client of similar size and industry?

---

## How to compare two quotes

Quotes are hard to compare when one is per user and the other is per device. Normalize them.

1. **Total the monthly fee** for each quote at your current size.
2. **Add recurring extras** like licenses, backup storage and security tools billed separately.
3. **Spread onboarding** over 12 months and add it to the monthly total.
4. **Divide by headcount** to get an all-in cost per user.
5. **Match the scope.** Put a check mark next to each service in both quotes. Gaps explain most price gaps.

The lowest number is rarely the cheapest plan once out-of-scope hours start to add up.

---

## FAQ

### How much do managed IT services cost for a small business?

Most small businesses pay $100 to $250 per user per month in 2026. A 10-person office often lands between $1,000 and $2,000 per month, depending on minimums and security needs.

### Is per-user or per-device pricing cheaper?

Per-device often looks cheaper on paper, especially when people share computers. Per-user is usually easier to budget when each person has a laptop and a phone.

### What is a typical MSP onboarding fee?

There is no standard number. Many providers charge somewhere around half of one month's fee to one full month's fee. Complex or messy environments cost more.

### Does managed IT pricing include cybersecurity?

Basic security is usually included: antivirus, patching and firewall management. Advanced tools like EDR, a 24/7 SOC and security awareness training are often in higher tiers or sold as add-ons.

### Is managed IT cheaper than hiring an IT employee?

For most companies under about 50 staff, yes. One full-time IT hire in a major US metro costs more than a mid-tier plan for 25 users once salary, benefits and tools are added. You also get a team instead of one person.

### How often do MSP prices change?

Many contracts allow a yearly increase. Ask for the cap in writing before you sign.

---

## Methodology

- Ranges come from public 2025 and 2026 pricing guides, vendor documentation and provider pricing pages. See [Sources](#sources).
- Each range is rounded and set wide on purpose. It shows where most quotes fall, not the floor or ceiling.
- No single provider's price list is used as the benchmark.
- Onboarding and compliance uplifts are planning assumptions. They are marked as such in the data file.
- The data is reviewed every quarter. Open an issue if a number looks out of date.

## Sources

- Huntress, [Managed IT Services Pricing: A Complete Guide to MSP Pricing Models](https://www.huntress.com/msp-guide/building-your-msp-pricing-model)
- N-able, [MSP Pricing Guide](https://www.n-able.com/blog/msp-pricing-guide)
- Unio Digital, [Managed IT Cost Per User index](https://unio.digital/blog/managed-it-cost-per-user)
- California Attorney General, [California Consumer Privacy Act](https://oag.ca.gov/privacy/ccpa)

---

## Contributing

Have a recent managed IT quote? You can help make these ranges more accurate.

1. Remove company names and anything that identifies you or the provider.
2. Open an issue using the **Submit a quote** template.
3. Include headcount, pricing model, monthly fee, onboarding fee and what was included.

Corrections and pull requests are welcome too. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Text and data: [CC BY 4.0](LICENSE). Calculator code: MIT. Reuse is fine with credit.

## Maintainer

Maintained by Aron Alivakai, who works with small and mid-size businesses across Los Angeles and Orange County at [AllSafe IT](https://www.allsafeit.com/). The ranges here are market ranges, not that company's prices.

Follow AllSafe IT: [LinkedIn](https://www.linkedin.com/company/allsafe-it) · [X](https://x.com/AllSafeITLA) · [Threads](https://www.threads.com/@allsafeit_la) · [Mastodon](https://mastodon.social/@AllSafeIT) · [Pinterest](https://www.pinterest.com/AllSafeITLA/)

<!-- GBP links: add later, e.g.
Offices: [Pasadena](GBP_PASADENA_URL) · [Los Angeles](GBP_LOS_ANGELES_URL) · [Newport Beach](GBP_NEWPORT_BEACH_URL)
-->
