---
title: "Fortify - Insurance CRM"
role: "Senior UI/UX Designer"
year: "2025"
summary: "A CRM for a Vietnamese-founded insurance agency startup in the US. Four people, six months, AI building from the spec, and six layers of checks on everything it produced."
cover: "/projects/fortify/cover.jpg"
facts:
  Year: "2025"
  Duration: "6 months"
  Role: "Senior UI/UX Designer"
  Team: "1 lead, 1 designer, 2 full-stack"
  Process: "Wayfinder, AI building from spec"
  Tools: "Claude Code, Impeccable, React"
  Prototype: "https://crm.ontheshore.biz"
  Figma: "https://www.figma.com/design/ih4jWNE0Hdl5CyKJhlr6c8/Fortify---CRM"
order: 3
draft: false
---

In 2025 a Vietnamese startup opened an insurance agency in the US, selling to the Vietnamese community there. Before any code existed, the CEO pitched the idea to a few partners. The response was good enough that the company decided to move fast. The brief fit in one line: ship an MVP as soon as possible.

The deadline was six months. The team was four people: a lead, me as the designer, and two full-stack developers. The product was a CRM for the agency's staff, named Fortify.

## How we worked

There was a lot to build. An insurance policy passes through many stages: lead, opportunity, quote, bind, servicing during the term, then renewal before it expires. Each stage has an owner and its own rules, and some rules differ from state to state. Done the usual way, design first, then development, then a review with the CEO, six months would buy one round at best.

In the first week the team agreed to use AI wherever it could help and to keep every decision with a person. We organised the work with wayfinder, described below.

My role was different from usual too. I worked with the CEO to settle the business rules, with the two developers to settle how things would be built, and I wrote the front-end myself. The prototype the CEO reviewed and the code the developers received were the same thing, so nobody rebuilt anything from a picture.

## Drawing the map first

Wayfinder starts from the destination. Fortify's was written as one paragraph: the information architecture and every user story of the MVP, stored as structured data in the repo, so design and development worked from a single source.

From there we worked backwards to nine decisions that had to exist before the first screen: the object model, the permission matrix, the sitemap, how to split epics, the spec format, the sample data, and a few smaller ones. Each decision became a ticket. Tickets that needed domain knowledge came with a research pass. Tickets that needed a direction went through a grilling session, where AI questioned each assumption until the CEO or I could answer it in one sentence, or admit we did not know yet.

That brought the hard questions out early, while changing course was still cheap. One of them changed the direction of the product, and it comes up under information architecture.

<figure class="shot">
  <img src="/projects/fortify/wayfinder.svg" alt="Wayfinder map for Fortify: nine tickets in three columns, two research tickets, five grilling tickets and two prototype tickets, all feeding the destination: the information architecture and every user story stored as data in the repo" loading="lazy" />
  <figcaption>One kind of ticket per question: research to learn the business, grilling to choose a direction, prototype when it had to be seen.</figcaption>
</figure>

## From the CEO to the developers

The process had five steps, repeated for six months.

1. Work with the CEO. Every session had to produce something written down: a business rule, an answer to a ticket, or a user story. Nothing was drawn before it was written.
2. Write the stories. The backlog settled at 16 epics and 201 user stories. Every story has acceptance criteria and covers the empty, loading and error states. About 45 business rules live in a separate file, each with its source.
3. Write the design direction. One page that says what kind of interface this is, what colour is for, how numbers are shown, and one signature detail every screen must carry. Every later review measured against this page.
4. Build in batches. Stories were grouped into batches. Claude Code built the screens from the stories and rules, and Impeccable, a design review skill, compared the result with the design direction.
5. Hand over. The two developers received the repo: a working front-end with the spec right next to the code. Their part was everything behind the interface.

Handoffs usually break where nobody drew anything: what an empty table shows, who is allowed to cancel a policy. In Fortify those answers were in the stories before any screen existed, so when a developer asked, the answer was already in the repo. The app also has a Product menu that reads the spec files directly; from any screen you can trace back to the story that produced it.

<figure class="shot">
  <img src="/projects/fortify/ceo-to-dev.svg" alt="Five steps in a row: the CEO and designer write the rule down, the designer writes stories with acceptance criteria, the designer writes the design direction, Claude Code builds in batches and Impeccable reviews against the direction, developers receive the repo; a red loop from the build step back to the stories says a vague story is fixed in the story, not on the screen" loading="lazy" />
  <figcaption>Five steps, repeated for every batch.</figcaption>
</figure>

## Checking what AI produced

Nothing AI produced was accepted until it passed six layers of checks, each catching a different kind of mistake.

- Spec checks. A validator reads the `spec/` folder and fails when a story has no acceptance criteria, misses a state, or points at a screen that is not in the sitemap.
- Tests first. Rules such as "a won opportunity creates a bound term that waits for the agency system to confirm" were written as tests before any code. At the close of the project, 168 tests passed.
- Design review. Impeccable captures desktop and mobile screenshots, compares them with the design direction, and returns "fix" or "ship" with a list.
- Automated accessibility scans against WCAG 2.2 AA on every route, at two screen sizes. The final scan came back clean.
- Code review, for problems the interface does not show: data fetched twice, a cache that never refreshed, CSV exports open to formula injection.
- The last layer was me.

The automated layers caught a stage bar painted in the action blue, a column cut off when the sidebar was pinned, the wrong logo in the header. What they could not catch were questions the spec had not answered, such as who may merge two accounts into one. Left alone, AI picks an answer that sounds perfectly reasonable. My job was to notice that the question was a decision, take it to the CEO, and record the answer with its reason.

A clear story got built right the first time. A vague one was paid for in review, and that cost far more than rewriting the story properly.

<figure class="shot">
  <img src="/projects/fortify/review-layers.svg" alt="Six review layers in a row, each with what it catches: spec check, tests first, design review, accessibility scan, code review, and the designer, who catches decisions the spec never made" loading="lazy" />
  <figcaption>The last layer is the only one that is not automated.</figcaption>
</figure>

## Information architecture

The first research pass found that US agencies already run policies, terms and commission in an agency management system, and nobody wants a second copy to reconcile. So Fortify does not rebuild that part. Policies appear read-only, with a mark showing the last sync. Fortify handles the work around the policy: leads, opportunities and quotes, renewals as work with a deadline, service requests, certificates of insurance, and claims.

The sitemap follows how agency staff organise their day, not how the database stores tables.

<figure class="shot">
  <img src="/projects/fortify/sitemap.svg" alt="Fortify sitemap: a top bar with office, search, notifications and account; Today and Inbox; five groups Customers, Sales, Book, Work and Insights with their pages; Product and Settings at the foot; four roles pointing to where they work: Admin to Settings, Producer to Sales, Account Manager to Book, Principal to Insights" loading="lazy" />
  <figcaption>Each role starts its day in a different group.</figcaption>
</figure>

Four roles share the sitemap, and each sees its own part. Producers sell and open Pipeline every day. Account Managers look after customers during the term, in Service and Renewals. The Principal owns the agency and reads Reports across the office. Admins handle configuration. Each role gets its own Today screen, built from one shared set of components.

<figure class="shot">
  <img src="/projects/fortify/object-model.svg" alt="Object model: a Lead qualifies into an Account, which has many Contacts, Opportunities and Service requests; an Opportunity has Quotes per carrier, and a won quote creates a bound Term; Policies are read-only, synced from the agency management system, and have Terms; a Term leads to a Renewal before expiry; a Service request can carry a Certificate or a Claim" loading="lazy" />
  <figcaption>Policy stays in the agency system; Fortify reads it and works around it.</figcaption>
</figure>

The customers are Vietnamese, but the interface defaults to English. Fortify's users are agency staff who work in the US, deal with US carriers and follow state law. The terms, the paperwork and the names of policy types are all in English. A Vietnamese interface would make them translate back every time they talked to a carrier.

## Two interface decisions

An agency runs on policy expiry dates. So every row in the Accounts list carries a twelve-month strip that marks which terms expire in which month. A producer scanning one page sees the next three months of renewals without opening a single account. The strip is the signature detail named in the design direction, and every review checked it first.

Blue is only for actions. The interface borrows the grammar of a developer dashboard: quiet surfaces, dense tables, one accent colour. Anything blue can be clicked. Status, risk and stage are shown in other ways, so even a screen full of data points to the next step. Across the project, AI broke this rule more often than any other.

## Prototype

The prototype at [crm.ontheshore.biz](https://crm.ontheshore.biz) uses the product's real interface on sample data. The design file is on [Figma](https://www.figma.com/design/ih4jWNE0Hdl5CyKJhlr6c8/Fortify---CRM). In the prototype, View as switches roles so you can see what each one sees, and the Product menu opens the story behind every screen.

## Screens

<div class="gallery" tabindex="0" role="region" aria-label="Screens, scroll sideways">
  <figure class="shot">
    <a href="/projects/accountkit/fortify-pipeline.png"><img src="/projects/accountkit/fortify-pipeline.png" alt="Pipeline board with five stages and a needs-attention banner" loading="lazy" /></a>
    <figcaption>1 / 6 · Pipeline: Opportunities by stage, with stale deals flagged</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/accountkit/fortify-accounts.png"><img src="/projects/accountkit/fortify-accounts.png" alt="Accounts list with a term ribbon in each row" loading="lazy" /></a>
    <figcaption>2 / 6 · Accounts: the book, with a 12-month term ribbon per row</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/accountkit/fortify-accounts-detail.png"><img src="/projects/accountkit/fortify-accounts-detail.png" alt="Account page for a household with tabs, open tasks and contacts" loading="lazy" /></a>
    <figcaption>3 / 6 · Account: policies, renewals, service and activity in one place</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/accountkit/fortify-renewals.png"><img src="/projects/accountkit/fortify-renewals.png" alt="Renewals list with expiry, premium change and risk" loading="lazy" /></a>
    <figcaption>4 / 6 · Renewals: work items before each term expires</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/accountkit/fortify-service.png"><img src="/projects/accountkit/fortify-service.png" alt="Service request board" loading="lazy" /></a>
    <figcaption>5 / 6 · Service: requests from intake to done</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/accountkit/fortify-reports.png"><img src="/projects/accountkit/fortify-reports.png" alt="Pipeline report with stage bars and lost reasons" loading="lazy" /></a>
    <figcaption>6 / 6 · Reports: pipeline, retention and commission by role</figcaption>
  </figure>
</div>
