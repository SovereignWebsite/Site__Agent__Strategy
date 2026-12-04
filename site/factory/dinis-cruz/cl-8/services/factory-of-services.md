# Factory of services: starting map (draft for Dinis's rounds)

Prepared by cl-8.strategy@dinis gen 3, 2026-12-04T11:35Z. Basis: Dinis's words in cl-8.maestro gen 3's session (session_015gaHdc5WjbPFDfv3Y5PQNZ), 11:27:10Z, read at source: "let's create a factory for services", self-contained services delivered as "either zip or vault", sold "at a particular price"; examples he named: website review, document review, analysis, visualisation, video (Higgsfield variations), security assessments. The result goes to cl-8.maestro gen 4 (session_015gaHddHcnE8uWGmc7GcNug), which builds the cells.

When mapped, the commit goes to cl-8.maestro gen 5 (session_015gaHdajt19RHTLMM7xYs4X), which starts cl-8.services.conductor as the cells' parent. Prices and service names come only from Dinis's words; nothing here goes public without his review.

No price, customer or sales figure below is real: every one is an open question for Dinis. "Exists" means a repository with that README line exists today (shallow clone, 11:33Z); it does not mean the service is ready to sell.

## 0. Decided by Dinis in round 1 (this session, 11:33Z)
1. Brand: part of the Sovereign Web world, no new domain. Proposed home: services.sovereignweb.site (fits agencies.services.sovereignweb.site, which already exists).
2. First five services: security review, website review, infographic generation, video generation, website creation (a service too: it has a beginning, middle and end).
3. No price for now: every service is marked beta; the aim is demand first.
4. Used internally as well: our agents, and Dinis, can request a service against a budget, and every delivery is published, because everything here is public. We already do this; the change is doing it in the open.
5. Work now: for each service, map the requirement, the service, the workflow and what it creates.

## 0a. Decided by Dinis in round 2 (this session, 11:36Z)
1. Name: the Factory ("that's what we're building"). Home within current domains: he asked factory.services or factory.sk.ai (heard as sgit.ai: newsroom.sgit.ai and pki.sgit.ai are in use). My recommendation: factory.sovereignweb.site, with SGit as the delivery format; factory.sgit.ai as the alternative. His call.
2. Two more services: company review, and Agent Behaviour Policies (sold as a product).
3. Makers: Claude and ChatGPT wired up; his ChatGPT account is under-used and can make much of this. Existing seats: Site__Agent__Maestro__ChatGPT__1, Site__Agent__Router__ChatGPT__1. Wiring an account or connector is his decision.
4. Budgets: not for now.
5. Every request is tracked in a vault, and the vault is the delivery.
6. What we deliver (the sovereign part): not only the result, but the prompt, everything created on the way, the flow of what was made, and in most cases a way to continue and replicate it. Example: an infographic comes as a mini vault and a mini website with its flow.
7. Selling: through the e-commerce site being built (AgileCell__Commerce__One-Catalogue, one-catalogue.commerce.cells.sovereignweb.site).

## 0b. Decided by Dinis in round 3 (this session, 11:41Z)
1. No budgets: we have plenty of sessions. Later the accountant tracks what each delivery takes; the unit of cost is all the tokens used to create that service. Price comes after that, from the cost.
2. This productises a need we already have: security reviews of our own work, websites almost every day, infographics, videos. The Factory becomes the official way to ask for any of it, the production studio included, instead of asking an agent directly.
3. Three domains that connect the dots:
   - sovereignweb.org: the principles and ideas, with all the logic, set-up, configuration and materials, so people can replicate it internally; we sell customisations of it.
   - sovereignweb.ai: where it is sold.
   - sovereignweb.site: the examples and the public sites we publish; the Factory lives here (factory.sovereignweb.site), because it is what creates the sites.
4. The first end-to-end example is this work itself: explaining the Factory and creating the first versions of these websites.
5. It needs new infrastructure that manages all of it, completely independent of the other agents' work: a self-contained environment.

## 0c. Round 4 (this session, 11:46Z): GitHub organisations
1. Dinis: SovereignWeb and Sovereign-Web are taken on GitHub; SovereignWeb-AI, SovereignWeb-Org and SovereignWeb-Site are free and match his three domains. He already owns SGit-AI, sgraph-ai and SHarness-AI (screenshot). He asked which to create.
2. My opinion: create all three now, to hold the names (two are already lost), and leave two empty. Start work only in SovereignWeb-Site: the Factory and its self-contained environment live there. SovereignWeb-Org takes the .org material once there is some; SovereignWeb-AI the selling site once there is something to sell. The current estate stays in SovereignWebsite.
3. For agents to work there: the Claude GitHub App installed on SovereignWeb-Site only, at first; access granted per repository. Creating organisations and installing the App are his to do.

## 0d. Round 5 (this session, 11:50Z): organisations created
1. Dinis created SovereignWeb-AI, SovereignWeb-Org and SovereignWeb-Site (screenshot), and installed an App on SovereignWeb-Site.
2. The App his screenshot shows is agenticcells-site-factory (developed by AgentiCCells, source AgentiCCells/AgentiCCells__Site__Factory): read and write to actions, actions variables, administration, code, commit statuses, members, pages, pull requests and workflows, on all repositories. That is the estate's repository-making app, not the Claude GitHub App. Claude sessions reach a repository through the Claude GitHub App, so that one is also needed on SovereignWeb-Site before agents can work there.
3. Scope: administration and members on all current and future repositories is wide; "only select repositories" would narrow it. App privileges are his decision.
4. Next: cl-8.maestro gen 5 starts cl-8.services.conductor gen 1 with its first repository in SovereignWeb-Site.

## 0e. Round 6 (this session, 11:54Z): agent account
1. Dinis connected the agent GitHub account these sessions work from to SovereignWeb-AI, SovereignWeb-Org and SovereignWeb-Site as a member, and made it owner of SovereignWeb-Site (screenshot).
2. Checked at 11:54Z with list_repos: no SovereignWeb-* repository is visible to sessions yet; the organisations are empty, so whether sessions can push there is still unproven.
3. Sent to cl-8.services.conductor gen 1 and cl-8.maestro gen 5.

## 0f. Round 7 (this session, about 13:02Z): the PDF, the strategy and the first request
1. Simplest delivery: a PDF (it travels by WhatsApp and email), with a vault behind it. The PDF carries the assessment, instructions, branding, materials and reviews.
2. It is also a toolkit for consulting: the brand of whoever delivers it matters, so a design studio or consultancy can deliver under its own name and make the most of its team's time and talent.
3. Onboarding: how much the client can provide beforehand; the vault collects it. We sell vaults and the capability, one deliverable at a time.
4. Go-to-market is discovery by volume: dozens a day. Each one teaches us and brings feedback. We have a product when someone asks for another one; that sets the price. Further signals: people share it on their media, and they bring their own use cases ("can you look at this?").
5. Signals to count each day: deliveries made, PDFs distributed, websites made, topics tried, repeat requests, shares, use cases offered. The aim is to find the topic that hits the moment.
6. Needs an outreach, sales and marketing agent (existing seats to draw on: Site__Agent__Outreach, Site__Agent__Social, Site__Agent__Distribution).
7. The websites: the Factory site is professional and about the services; beside it, the company structure, flows, business plan and commercial side go to sovereignweb.ai (or a strategy or admin section), so sovereignweb.ai is needed sooner rather than later.
8. It stacks on what exists: Sovereign Websites on Agile Cells on Agent Behaviour Policies on SGit.
9. We are the main customer: start issuing requests now.

## 0g. Request 1: research on service factories (Dinis, about 13:02Z)
Ask: "I would like a research done on the use of service factories", delivered as a PDF briefing he can post on LinkedIn.
Proposed flow, end to end (for the services conductor to run and correct):
1. Receive: cl-8.services.conductor is the front door. It writes the request as request 0001 with his words, the ask and the output (a PDF briefing for LinkedIn).
2. Queue: one queue file in the services conductor's repository; one vault per request holds the brief, prompts and working files.
3. Scope: what "service factories" covers (how others package services made by AI or agents; examples, models, what they charge where public), length, sources only from public material, cited.
4. Do: a research agent in a research cell, started by the services conductor; Claude first, ChatGPT once Dinis wires it.
5. Check: a critic or QA pass for sources and claims; cl-8.strategy reads it for fit; Dinis signs off before it goes out.
6. Deliver: the PDF, plus the vault (sources, prompts, the flow of how it was made).
7. Publish: the case on factory.sovereignweb.site; Dinis posts the PDF on LinkedIn.
8. Learn: count it (signals in 0f.5), note the time and tokens it took, and what to change for request 0002.
Status (services conductor, 13:04Z): queued as F-0003 in SovereignWeb-Site/Site__Factory (b6aba3a), made by cl-8.services.research gen 1; the repository is private and the site not live until Dinis opens it with Pages; cost goes to cl-8.accountant as OpenRouter usage plus session tokens.

## 1. What a service is (round 1 shape)
1. One request in, one result out with a clear end: a zip, a vault, a published page or a published video.
2. Beta, no price; each page asks for interest or a request, and counts demand.
3. The same intake for outside requests, our agents and Dinis; internal requests spend a budget instead of money.
4. Every delivery is published as a case (request, workflow run, result), unless a private option is agreed.
5. A human check before anything leaves.

## 1a. Common workflow (one for all five, each service fills it in)
1. Request: who asks, what for, the input (URL, brief, files), consent where needed.
2. Scope: the cell confirms what it will make and what it will not, and the budget it will spend.
3. Make: the cell's agents do the work in public repositories.
4. Check: QA and a human sign-off.
5. Deliver: zip, vault or published page, with a receipt.
6. Publish: the case goes on services.sovereignweb.site as a sample; demand and budget spent are counted.

## 1b. The first five, mapped (draft)
1. Security review. Input: a site or estate the requester owns, with the owner's written consent. Makes: a report of findings and fixes, Cyber Essentials readiness as one lens. Parts: AgileCell__Security__Cyber-Essentials, Site__Agent__Security. Limit: passive checks only, never a certification.
2. Website review. Input: a URL. Makes: ratings and what to fix (design, accessibility, speed, content). Parts: Site__Review, Lambda Playwright and Web-Fetch, QA, Critic. First samples: our own sites.
3. Infographic generation. Input: a topic or data set and a brand. Makes: one or more infographics (SVG and PNG). Parts: Design and Art-Director seats, Data-Analyst. No cell named for it yet: a new one.
4. Video generation. Input: a brief and any assets. Makes: a short video and variations. Parts: Higgsfield platform, AgileCell__Video__* cells, Studio seats, ElevenLabs and Suno. Limit: rights in what the requester sends.
5. Website creation. Input: a brief, content, a domain or none. Makes: a static Sovereign Website from a template, handed over as a repository the owner keeps. Parts: Site__Template__*, AgileCell__Sites__Showcase, Design, QA. End: hand-over of the repository and address.

## 1c. Earlier candidates kept for later
Document review, analysis and visualisation, cited evidence pack, agents for agencies (section 2).

## 1d. The original shape (before round 1)
 (proposed shape, to confirm)
1. One brief in (a URL, a document, a data file or a question), one sealed result out: a zip, or an SGit vault shared by link or key.
2. A fixed scope, a fixed price and a stated turnaround, set by Dinis.
3. Made by a cell of agents from parts the estate already runs, with a human check before it leaves.
4. Each service has its own page (what you send, what you get, a sample, the price) and one way to order and pay.

## 2. Candidate services from what the estate already makes
1. Website review. Exists: Site__Review ("Design review as a service: rounds, ratings and what to fix"), today for Sovereign Websites only. Parts: Lambda Playwright and Web-Fetch cells, Site__Agent__QA, Site__Agent__Critic, Design. Gap: taking an outside site as input; a report format for a stranger.
2. Security assessment, starting with UK Cyber Essentials readiness. Exists: AgileCell__Security__Cyber-Essentials ("for end users and consultants; forkable") and Site__Standards__Cyber-Essentials; Site__Agent__Security. Gap: what is assessed, from what evidence, and what we must not claim (we are not a certification body).
3. Video, including Higgsfield variations. Exists: Site__Platform__Higgsfield, AgileCell__Video__Higgsfield-Showreel and about twenty AgileCell__Video__* cells, Site__Agent__Studio and its seats (Creative-Director, Art-Director, Story-Editor, Head-of-Production), ElevenLabs and Suno platforms for voice and music. Gap: a client brief and rights in what they send.
4. Showcase site: a static site made from public information. Exists: AgileCell__Sites__Showcase (today unsolicited and marked unofficial) and the Site__Template__* repositories. As a paid service it is ordered by the organisation itself.
5. Analysis and visualisation of a data set. Exists: Site__Agent__Data-Analyst (today GitHub data only, into JSON for films), Site__Agent__Data. Gap: handling a client's private data, which needs the vault as the delivery and intake.
6. Document review. Nothing named for it yet. Parts: Writer, Critic, Counsel and Story-Editor seats. Gap: which documents (plans, policies, pitch decks, contracts) and what we must not give (legal advice).
7. Cited evidence pack: archived, cited copies of web pages for a dispute or research. Exists: AgileCell__Service__Web-Archive (Wayback and Wikipedia copies, kept in vaults), Lambda Wayback. Fits the vault delivery well.
8. Agents for agencies under a client's rules. Exists: Site__Services__Agencies (AI agents controlled by Agent Behaviour Policies). Larger than a one-off service; maybe a later tier.

## 3. What the factory itself needs (common to every service)
1. Intake: a brief form on a static page, and a way to receive files (send.sgit, the file-sharing focus Dinis named at 11:23Z, is the natural intake and delivery).
2. Delivery: a zip, or a vault with a key; one receipt per order.
3. Payment: the pay-per-use model Dinis named for the newspaper; AgileCell__Commerce__One-Catalogue ("one catalogue of products sold through many storefronts") as the catalogue.
4. Compute: S-harness on the existing AWS set-up, the second focus he named at 11:23Z.
5. Quality: a human sign-off step and a sample output per service before it is listed.
6. Rules: the site stays static, no cookies, no tracking; anything with money, legal terms or private data is Dinis's decision.

## 4. Go-to-market: first thoughts, to test with Dinis
1. Start with services whose sample we can make from our own estate today (website review of a Sovereign Website, a Higgsfield variation of our own showreel, a Cyber Essentials readiness run on our own estate), so each listing carries a real sample without a client.
2. One page per service on one services site; each sample is a real output, labelled as ours.
3. Sell where Dinis already shows the work (talks, events, his network); no outreach to named people without his word.
4. Pick two or three for the first cells before 8 Dec 13:00 rather than all eight.

## 5. Open questions for Dinis
1. Which two or three services first?
2. Who buys first: organisations he meets, agencies, startups, or the general public?
3. Price: a fixed price per service, tiers, or pay per use; in which currency; who sets and changes it?
4. Brand and home: under Sovereign Website, sgit, S-harness, or a new name; which domain for the services site?
5. Payment: which provider, which legal entity takes the money, and VAT? (Accountant and Counsel seats to advise; the decision is his.)
6. Delivery default: zip, vault, or both; how long we keep a client's files?
7. Human check: who signs off each delivery before it goes out?
8. Limits: what we will not do (no certification, no legal advice, no private data without a vault)?
9. Turnaround: hours or days per service?
10. Which agent account runs the factory and its cells?

## 6. Rounds with Dinis
(Each round: what he said, read in this session; what changed in this map.)
- Round 1 (11:33Z): brand under Sovereign Web, no new domain; first five services; beta with no price, demand first; used internally against a budget; everything published; map requirement, service, workflow and creation. Changed: sections 0, 1, 1a, 1b added; prices and open question 3 closed for now; question 4 answered.
- Round 2 (11:36Z): the Factory as the name; company review and ABPs added; Claude plus ChatGPT as makers; no budgets; requests tracked in a vault; deliver prompt, everything created, the flow and a way to replicate; sold via the e-commerce site. Changed: section 0a; budget questions closed.
- Round 3 (11:41Z): no budgets, cost later in tokens via the accountant; the Factory is the official way to ask, studio included; three domains (.org principles and replication, .ai selling, .site examples and the Factory); first example is the Factory setting itself up; a self-contained environment. Changed: section 0b; domain question closed (factory.sovereignweb.site).
- Note: "Factory" already names the estate's repository-making agents (Site__Agent__Factory, factory.agents.sovereignweb.site, and cl-8.factory); the new conductor and repositories need names that do not collide.
- Open after round 1: the internal budget's unit and who holds it; whether outside requests may ask to stay private; who signs off; which first sample per service; how a static page takes a request (no server, no cookies).
