---
title: "Real-estate CRM Mobile App"
role: "Senior Product Designer"
year: "2025"
cover: "/projects/real-estate-crm-mobile-app/cover.jpg"
summary: "A phone CRM for brokers selling new-build property. Leads once went out as Excel files. Now they reach the phone, one tap claims them, and the company sees who took them."
facts:
  Year: "2025"
  Duration: "1 year"
  Role: "Senior Product Designer"
  Platform: "Phone, Tablet"
  Prototype: "https://re.ontheshore.biz"
  Figma: "https://www.figma.com/design/0sQH0JaUfSFxtl4ZvvyJ0t/Real-estate-Sale-Mobile-App"
order: 2
draft: false
---

On this property project, before the app existed, leads were handed out as Excel files. The manager split the leads by the company's rules, then messaged each broker a file listing the buyers to call. That had two costs: brokers were slow to pick up their leads, and the company could not say for certain which leads had been taken.

## Excel files that never synced

Brokers who sell new-build property are rarely at a desk. They spend the day out: on duty at the show flat, running a launch event, sitting over coffee with a buyer. The one thing that stays with them is the phone. Halfway through a conversation with a buyer, when the phone says an Excel file has arrived, few people open it straight away. Those who do find a spreadsheet hard to read on a small screen. So the leads sit in the message until the broker has a free hand.

The company was worse off. Once the file went out, everyone held their own copy, and whatever a broker noted in theirs stayed with them. The manager could not see whether a broker had opened the file, which leads they had taken, or who they had called. The only way to find out was to message each person and ask.

## Every branch dropped about two thirds of its leads

Leads were handed down and then missed, and nobody knew whose hands they had been missed in, so nobody could take them back and give them to someone else.

Looking at that, I reduced the problem to two jobs. Brokers had to receive leads on the phone itself. And the company had to know for certain which leads someone had taken.

That meant claiming had to happen inside the app, and on a clock: every batch of leads comes with a deadline, and if the broker has not answered by then, the leads move on to someone else. Leads also tend to arrive while a broker is with a buyer, so the first screen had to tell them four things at a glance:

- How many new leads there are.
- How many of them are hot.
- Which project they belong to.
- How long is left to claim them.

## Three ways to show waiting leads

The team put forward three options and weighed each one. There was a single measure: how many taps it takes a broker, mid-conversation with a buyer, to finish claiming their leads.

- **One lead at a time.** Every lead gets its own row, its own countdown, and two buttons, Accept and Decline.
- **The three most urgent.** The Today screen shows only the total waiting and the three leads closest to expiry. The rest are on a See all page.
- **One tap takes all.** All new leads are folded into one notice with a single countdown and two buttons below it, Decline and Accept all.

<figure class="shot">
  <img src="/projects/real-estate-crm-mobile-app/ba-cach.en.png" alt="Three screens side by side. One lead at a time: a row per lead with a countdown and two buttons. The three most urgent: the total waiting and three rows with an Accept button. One tap takes all: one notice for eight new leads with Decline and Accept all." loading="lazy" />
  <figcaption>The same eight new leads shown three ways: per lead, top three, one notice.</figcaption>
</figure>

## The first two options shared one flaw

On paper the first option is clear: one row per lead. But a broker can be given more than ten leads in a day. Ten leads means ten rows, ten countdowns running at once and ten taps on Accept, all while a buyer is sitting across the table.

<figure class="shot">
  <img src="/projects/real-estate-crm-mobile-app/cach-1.en.png" alt="One lead at a time. Pros: each lead is clear, and each can be accepted or declined on its own. Cons: ten countdowns running at once, ten leads means ten taps, and a long list pushes everything else down." loading="lazy" />
  <figcaption>One lead at a time: clear and selective, at the cost of one tap per lead.</figcaption>
</figure>

The second option is much tidier. Brokers still have to go through leads one by one, though, exactly as in the first option, only with fewer rows. Showing just three rows is also misleading: a broker assumes those three are all there is, and the leads on the next page are easily forgotten.

<figure class="shot">
  <img src="/projects/real-estate-crm-mobile-app/cach-2.en.png" alt="The three most urgent. Pros: eight leads fit in one card, and the leads closest to expiry sit on top. Cons: still one tap on Accept per lead, easy to think there are only three, and leads four and up are on another page." loading="lazy" />
  <figcaption>The three most urgent: a tidy screen, still one by one, the rest out of sight.</figcaption>
</figure>

Putting the two side by side, we saw that both rest on the same assumption, that the broker chooses the leads. In practice it is the other way round. The system has already split the leads by the company's rules; each broker takes their share and goes back to looking after buyers. There is nothing for them to choose.

The third option follows directly from that: if the leads are already split, claiming them needs only one tap. It is fast, and in exchange brokers lose the right to pick individual leads. Accepting takes the whole batch, and declining returns the whole batch to the system.

<figure class="shot">
  <img src="/projects/real-estate-crm-mobile-app/cach-3.en.png" alt="One tap takes all. Pros: one countdown and one shared deadline, one tap for every lead, and it matches how the company splits leads. Cons: no picking individual leads, and no lead names shown before accepting." loading="lazy" />
  <figcaption>One tap takes all: one deadline, one tap, and no picking individual leads.</figcaption>
</figure>

We accepted that brokers would lose the choice of individual leads, and went with the third option.

## 100% of allocated leads claimed, none missed

Now a broker opens the app and sees a notice at the top of the Today screen: how many new leads are coming to them, how many are hot, which project they belong to, and how long is left. Below it are two buttons, Decline and Accept all. Tapping Accept all moves every lead straight into the client list with the status New, and the broker goes back to the buyer.

On the company's side, every accept or decline is recorded in the system the moment the broker taps, so the manager knows who holds which lead without messaging anyone. A declined or expired batch goes to another broker, so in the end every lead is claimed.

<figure class="shot">
  <img src="/projects/real-estate-crm-mobile-app/ket-qua-iphone.en.jpg" alt="Three screens of the app side by side. First: a notice that 8 new leads will be allocated, with Decline and Accept all. Second: after accepting, a line reading Claimed 8 leads. Third: the reasons for declining, Too busy, Outside my area, Wrong project." loading="lazy" />
  <figcaption>Left to right: the new-lead notice, leads claimed, choosing a reason to decline.</figcaption>
</figure>

## More screens

<div class="gallery" tabindex="0" role="region" aria-label="More screens, scroll sideways">
  <figure class="shot">
    <a href="/projects/real-estate-crm-mobile-app/man-hinh-1.en.jpg"><img src="/projects/real-estate-crm-mobile-app/man-hinh-1.en.jpg" alt="Three screens of the app. The client list, one lead's profile, and the list of statuses to move that lead to." loading="lazy" /></a>
    <figcaption>1 / 5 · Clients: the list, one lead's profile, changing a lead's status</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/real-estate-crm-mobile-app/man-hinh-2.en.jpg"><img src="/projects/real-estate-crm-mobile-app/man-hinh-2.en.jpg" alt="Three screens of the app. The project list, the detail page of a project on sale, and the inventory grid by tower and floor." loading="lazy" /></a>
    <figcaption>2 / 5 · Projects: the list, one project in detail, inventory by tower and floor</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/real-estate-crm-mobile-app/man-hinh-3.en.jpg"><img src="/projects/real-estate-crm-mobile-app/man-hinh-3.en.jpg" alt="Three screens of the app. The detail page of a unit, the instalment calculator, and the new interest form." loading="lazy" /></a>
    <figcaption>3 / 5 · Units: unit detail, instalment calculator, new interest form</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/real-estate-crm-mobile-app/man-hinh-4.en.jpg"><img src="/projects/real-estate-crm-mobile-app/man-hinh-4.en.jpg" alt="Three screens of the app. The conversation list, one conversation with a buyer, and the form for adding a lead." loading="lazy" /></a>
    <figcaption>4 / 5 · Contact: conversations, a chat with a buyer, adding a lead</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/real-estate-crm-mobile-app/man-hinh-5.en.jpg"><img src="/projects/real-estate-crm-mobile-app/man-hinh-5.en.jpg" alt="Three screens of the app. The weekly calendar, the broker's account page, and the monthly KPI page." loading="lazy" /></a>
    <figcaption>5 / 5 · Tracking: calendar, the broker's account, monthly KPI</figcaption>
  </figure>
</div>
