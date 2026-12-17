# Wendell Wallace · AI Automation Builder

I design and ship AI automations that run a real product. I built the AI and automation systems behind **Neighborhood Value Plus (NVP+)**, a neighborhood services platform launching in 150+ neighborhoods across Oregon and Washington.

**Open to:** AI Automation Specialist and AI Implementation roles · Remote or Portland, OR

![Claude API](https://img.shields.io/badge/Claude_API-D97757?logo=anthropic&logoColor=white)
![Make.com](https://img.shields.io/badge/Make.com-6D00CC?logo=make&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![Glide](https://img.shields.io/badge/Glide-111111)
![Framer](https://img.shields.io/badge/Framer-0055FF?logo=framer&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## What I've shipped

- **AI photo-to-report classifier:** Claude vision turns a neighbor's photo into a typed, located service report in about 3 seconds, for about $0.02 a scan.
- **AI document verification:** Claude reads proof-of-address documents, auto-approves clear matches, and routes everything else to a person.
- **Make.com automation suite:** sign-up, verification, Stripe billing and survey rewards, with Supabase as the source of truth and sign-ups that never get blocked by a slow sync.
- **Neighborhood data:** boundary shapes for 150+ neighborhoods across Oregon and Washington in Supabase (PostGIS), with Portland's 33 official names cleaned across 4 app tables.
- **Security hardening:** 13 database protections from a full security audit, with API keys kept in locked vaults instead of plain text.
- **Public web tools:** live park search and volunteer pages, connected to Supabase.

## Featured projects

| Project | Result | Stack |
|---|---|---|
| [NVP+ AI Issue Classifier](https://github.com/Mizacker/nvp-ai-issue-classifier) | Photo in, ready-to-send report out: 1 of 9 services, 1 of 7 place types, and a written description. ~$0.02 and ~3 s per scan. | Claude vision · Make.com · Glide |
| [AI Document Verification](https://github.com/Mizacker/ai-document-verification) | Proof-of-address check with a confidence score. Clear matches are verified on the spot; unclear ones go to a person. | Claude vision · Make.com |
| [NVP+ Make.com Automation Suite](https://github.com/Mizacker/nvp-make-automations) | Sign-up, verification, billing and survey rewards, moved onto Supabase as the source of truth, plus the bugs I tracked down to make them reliable. | Make.com · Supabase · Stripe |
| [NVP+ Neighborhood Data](https://github.com/Mizacker/nvp-neighborhood-data) | Boundary shapes for 150+ neighborhoods across Oregon and Washington in a spatial database, with Portland's names cleaned to match the city. | Glide · Supabase PostGIS · GeoJSON |
| [NVP+ public tools](https://github.com/Mizacker/nvp-pages) | Live public pages for park search and volunteer sign-up. | JavaScript · Supabase |

## Privacy and security

- **Teens stay private:** teen members are left out of the resident directory and neighbor browsing, in line with children's privacy law (COPPA).
- **Public profiles share only what's safe:** email is never used to link public profile data, because that table is readable by everyone.
- **One master ID per member:** I traced broken links between tables to two competing IDs and made one the single source of truth.
- **Access audits:** I review which rows each kind of user can see, table by table, before launch.

## How I work

- **Start with the business problem,** then pick the simplest tool that solves it.
- **Keep a person in the loop** wherever a wrong AI answer would cost someone.
- **Plan for failure:** every AI step has an error path, so the product keeps working when the model doesn't.
- **Protect data and keys** from day one.

## Currently learning

Prompt testing (evals) · n8n · Python

## Contact

[LinkedIn](https://www.linkedin.com/in/wendell-wallace-97a42b229/) · [whwallace3@gmail.com](mailto:whwallace3@gmail.com)
