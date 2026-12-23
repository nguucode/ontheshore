---
title: "Fortify - Insurance CRM"
role: "Senior UI/UX Designer"
year: "2025"
summary: "A CRM for a Vietnamese-founded insurance agency in the US. It helps staff spot policies whose premium will rise at renewal, in time to find the client another option."
cover: "/projects/fortify/cover.jpg"
facts:
  Year: "2025"
  Duration: "6 months"
  Role: "Senior UI/UX Designer"
  Prototype: "https://crm.ontheshore.biz"
  Figma: "https://www.figma.com/design/ih4jWNE0Hdl5CyKJhlr6c8/Fortify---CRM"
order: 3
draft: false
---

In the US, an auto or home insurance policy usually runs for only six months or a year. When the term ends, the policy is extended for a new term, which the industry calls a renewal, and at every renewal the carrier can change the premium. From 2022 through 2024, US auto insurance premiums rose 14.2%, 20.3% and then 11.3%. How do clients find out about an increase? Mostly from the notice the carrier mails to their home, when the expiration date is already close. By then, even an agency that wants to find the client another carrier has run out of time, and plenty of clients have left their agency over exactly this.

## The list of expiring policies

At an agency, renewals belong to the Account Manager, the person who looks after clients once a policy has been signed. From what I learned, the work usually starts from a list of expiring policies in the agency management system. The Account Manager opens that list and reviews it line by line. The trouble is that the premium change only appears after the carrier sends the details of the new term. Until then, a policy about to jump in price and a policy that stays flat look exactly the same. With nothing to prioritize by, the Account Manager has to work through them in order of expiration date.

The details of the new term usually reach the agency when the policy has about a month left. Does the law make carriers give notice any earlier? Hardly. Take Texas: when a home insurance premium rises by 10% or more, the carrier only has to give 30 days' notice, and that notice goes to the client, not to the agency. Meanwhile, to find another carrier, the agency has to pull the client's file together again, send a request to each carrier, wait for the quotes, and then book time with the client to go through them. With a single policy, three or four weeks is probably still manageable. But what if dozens of policies go up in the same month?

On top of that, it is not clear whose job it is to look for another carrier. The Account Manager looks after the client, but getting quotes from carriers is the specialty of the Producer, the salesperson. The Producer is busy selling new policies, because the commission on a new policy is higher than the commission on a renewal. As a result, policies with a price increase are often left hanging between the two, until the client calls to ask.

## Clients only find out from the carrier's notice

Put yourself in the client's place. One day they receive a notice from the carrier saying that next term's premium will go up, and the agency has not contacted them at all. The agency's clients are Vietnamese, and many of them are still more used to calling the agency and asking in Vietnamese than to reading the carrier's paperwork themselves. By the time they call, the expiration date is one or two weeks away, and the agency can do little more than explain. Next time, will they still wait for the agency, or will they go and check prices elsewhere on their own? Survey data points to the second: in 2025, 57% of auto insurance customers in the US had shopped for prices elsewhere.

For the agency owner, every client who leaves means losing the renewal commission for all the years that follow, plus the cost of finding a new client to replace them. Yet the owner only sees the retention rate in an end-of-period report, when nothing can be done about it.

## Three requirements for renewals

So what does Fortify need to do so that the agency is no longer caught on the back foot? From what I had learned, I set three requirements.

- Every expiring policy must become a specific piece of work, with an owner and a due date, opened early enough for the agency to still find another carrier.
- Policies at risk of losing the client must be brought forward by the system, instead of leaving the Account Manager to find them.
- When another carrier is needed, the work must be handed to the Producer without anyone re-entering information, and everyone must be able to see who is handling it.

There was one more constraint I had to respect. All the data on policies, terms and premiums already lives in the agency management system. If Fortify kept a second copy, staff would have to reconcile the two every day, and nobody wants that. So Fortify only reads policy data from the agency management system, and its main job is to manage the work that arises around a policy.

## A renewal is a piece of work with a due date

I separated the renewal from the policy. The policy stays in force until the last day of its term. The renewal is managed as its own piece of work, called a Renewal, which the system opens automatically before the expiration date. How far ahead is enough? That depends on the type of policy. For personal lines such as auto and home insurance, the Renewal opens 45 days ahead. For small commercial policies it is 60 days, and for large commercial policies 90 days. Home insurance in Florida opens a full 120 days ahead, because state law requires the carrier to give 120 days' notice if it declines to renew, and the agency cannot be the one to find out later than the carrier.

Each Renewal moves through six steps: upcoming, in review, remarketing (the search for another carrier), presented to the client, decided, and done. Every Renewal always shows the Account Manager who owns it and the number of days left. Once the client has decided, should the Renewal be closed right away? I think not yet. A Renewal is closed only when the agency management system confirms that the policy for the new term has been issued. That way, no policy is treated as finished while the paperwork is still open.

<figure class="shot">
  <img src="/projects/fortify/moc-renewal.svg" alt="A timeline running to the policy's expiration date. A Renewal opens 120 days ahead for Florida home insurance, 90 days for large commercial, 60 days for small commercial and 45 days for personal lines. Below are the six steps of a Renewal: upcoming, in review, remarketing, presented, decided, done. A Renewal is done only when the agency management system confirms the new term." loading="lazy" />
  <figcaption>When a Renewal opens for each type of policy, and its six steps.</figcaption>
</figure>

## At-risk policies are shown first

How does the Account Manager know which policy to handle first? In the Renewals list, the system flags the policies at risk of losing the client. A Renewal is rated high risk if any of the following applies:

- The premium for the new term rises by 10% or more.
- The client filed a claim during the expiring term.
- The carrier has given notice that it will not renew.
- The policy is flagged for possible cancellation.
- The home is in Florida and insured by Citizens, the organization the state set up for cases no private carrier will take.

The risk level is shown on every line, next to the premium change in both dollars and percent. So just by opening the list, the Account Manager knows which client to call first today.

<figure class="shot">
  <img src="/projects/fortify/renewals.jpg" alt="The Renewals list in the Account Manager role: a warning panel at the top, and on each line the expiration date, the expiring and renewal premiums, the change in dollars and percent, and the risk level" loading="lazy" />
  <figcaption>The Renewals list: the premium change and the risk level sit on every line.</figcaption>
</figure>

On the detail page of a Renewal, the Account Manager sees the expiring term and the new term side by side, with the effective dates, the premium and the difference, along with the reasons the policy was rated high risk. What if the carrier has not sent the new term yet? In that case the page states which carrier the agency is waiting on. The Compare tab also lists the coverage of the two terms item by item, for easy comparison. Before making the call, the Account Manager can already answer the question every client will ask: did the premium go up because the price went up, or because the coverage changed?

<figure class="shot">
  <img src="/projects/fortify/renewal.jpg" alt="The Renewal page of a Florida home insurance policy: the expiring term costs $3,510, the new term $4,840, up 37.9%, high risk; above are the six steps and two notice deadlines set by law" loading="lazy" />
  <figcaption>A Renewal's detail page: the expiring term and the new term side by side.</figcaption>
</figure>

## Finding an option with another carrier

Suppose the new premium is more than the client can afford. The Account Manager can then start the search for another carrier with a button on the Renewal page. At that point Fortify creates a sales opportunity linked to that Renewal and assigns it to the Producer, with all the client and policy information attached. The Producer collects quotes from carriers just as they would for a new policy. There is one difference: the quote comparison table always includes a line with the current carrier's renewal premium. Because of that line, every quote is compared against the exact amount the client is about to pay.

<figure class="shot">
  <img src="/projects/fortify/bao-gia.jpg" alt="The quote table of the sales opportunity linked to the Renewal: the first line is the current carrier's renewal premium of $4,840, two other carriers quote $4,120 and $3,890 with the difference shown, and one carrier has yet to respond" loading="lazy" />
  <figcaption>The quote comparison: the first line is always the current carrier's renewal premium.</figcaption>
</figure>

In the first design, I had put the search for another carrier in the same group as the decisions, on a level with the choice to renew as is. When the CEO and I reviewed it, we saw that this arrangement did not hold up. After checking prices in many places, the client can still stay with the current carrier if nobody offers a better premium. So I turned the search for another carrier into a step in the progress of a Renewal. The decision is left with three choices: renew as is, move to another carrier, or not renew.

While the Producer is collecting quotes, does the Account Manager have to message them for updates? There is no need, because the Renewal page always shows how many quotes are in and how many days are left before the policy expires.

## Twelve months of expirations

Renewals are not the Account Manager's concern alone. The Producer also needs to know which of their clients are coming due, so they can check in first, and the agency owner needs to know which months have many policies expiring at once. For that reason, I added a twelve-month strip to every line of the client list, marking which policy expires in which month. A glance down one page shows the clients coming due in the next three months, without opening each client's record.

<figure class="shot">
  <img src="/projects/fortify/accounts.jpg" alt="The Accounts list in the Producer role: every line has a twelve-month strip with marks for the months when policies expire, and policies expiring soon are shown in orange" loading="lazy" />
  <figcaption>The client list: every line has a twelve-month strip marking the months when policies expire.</figcaption>
</figure>

## A trial renewal run on the prototype

The prototype uses the interface of the real product, runs on sample data, and has a View as control for switching between roles. The CEO and I used it to run one renewal from start to finish. We picked a home insurance policy whose premium had gone up 38%. Would the system bring this policy forward? In the Account Manager role, we saw the policy in the high-risk group, with the reason. We opened the Renewal page, compared the two terms, and handed it to the Producer. Next we switched to the Producer role to collect quotes, then went back to the Account Manager role to record the client's decision. Finally, in the agency owner role, we checked how that policy showed up in the numbers for the whole office.

## Every policy coming due has an owner

Account Managers no longer have to open a list and review it line by line. Each morning when they open Fortify, the expiring policies are already laid out as pieces of work, with the high-risk ones at the top along with the reason. Whatever its type, a policy comes up for handling at least a month and a half before it expires, enough time for the agency to find another carrier and meet the client.

As for clients, they hear about the increase from the agency itself, together with their options, before the carrier's notice arrives.

The search for another carrier now has a clearly responsible owner too. The Account Manager hands it to the Producer with a single click, and both can follow how many quotes are in and how many days are left. And the agency owner? Instead of waiting for the end-of-period report, they see how many policies come due each month and how many high-risk policies have not been handled, while there is still time to step in.

## Screens

<div class="gallery" tabindex="0" role="region" aria-label="Screens, scroll sideways">
  <figure class="shot">
    <a href="/projects/fortify/gallery-today.jpg"><img src="/projects/fortify/gallery-today.jpg" alt="The Producer's Today screen with their own pipeline and the day's work" loading="lazy" /></a>
    <figcaption>1 / 7 · Today: the work for the day, different for each role</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/fortify/gallery-pipeline.jpg"><img src="/projects/fortify/gallery-pipeline.jpg" alt="The Pipeline board with sales opportunities in five stages and a warning panel on top" loading="lazy" /></a>
    <figcaption>2 / 7 · Pipeline: sales opportunities by stage</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/fortify/gallery-account.jpg"><img src="/projects/fortify/gallery-account.jpg" alt="The record of a household client with tabs for policies, renewals, service requests and activity" loading="lazy" /></a>
    <figcaption>3 / 7 · Account: everything about one client in one place</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/fortify/gallery-service.jpg"><img src="/projects/fortify/gallery-service.jpg" alt="The Service board with requests grouped by status and a warning for overdue requests" loading="lazy" /></a>
    <figcaption>4 / 7 · Service: service requests from intake to done</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/fortify/gallery-inbox.jpg?v=2"><img src="/projects/fortify/gallery-inbox.jpg?v=2" alt="The Inbox with email, SMS and calls with clients; one email is open, in which a client asks to add a new vehicle to their auto policy" loading="lazy" /></a>
    <figcaption>5 / 7 · Inbox: email, text messages and calls with clients</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/fortify/gallery-certificates.jpg"><img src="/projects/fortify/gallery-certificates.jpg" alt="The Certificates list of certificates of insurance, issued and awaiting review" loading="lazy" /></a>
    <figcaption>6 / 7 · Certificates: certificates of insurance issued for clients</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/fortify/gallery-reports.jpg"><img src="/projects/fortify/gallery-reports.jpg" alt="The Retention report on how many clients the agency keeps" loading="lazy" /></a>
    <figcaption>7 / 7 · Reports: client retention across the agency</figcaption>
  </figure>
</div>
