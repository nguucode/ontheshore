---
title: "Real-estate CRM Mobile App"
role: "Senior Product Designer"
year: "2026"
cover: "/projects/real-estate-crm-mobile-app/cover.jpg"
summary: "A phone CRM for brokers selling new-build property in Vietnam: claim leads, browse inventory, run loan maths, file interest forms. Flutter, iOS 27, web demo."
facts:
  Year: "2026"
  Duration: "2 weeks"
  Role: "Product, BA, design"
  Team: "Me, with AI agents writing the code"
  Platform: "Flutter, iOS 27: iPhone, iPad, iPhone Duo"
  Data: "Sample data, no backend"
  Demo: "https://re.ontheshore.biz"
  Figma: "https://www.figma.com/design/0sQH0JaUfSFxtl4ZvvyJ0t/Real-estate-Sale-Mobile-App"
order: 2
draft: false
---

Brokers selling new-build property spend most of the day away from a desk: at the show flat, at launch events, over coffee with buyers. The laptop stays at the office; the phone is what they hold. I wanted to see whether a broker could look after a buyer and advise them properly from the phone alone, from the moment a lead arrives to the day the buyer signs the sale contract.

I built it alone in two weeks, starting on 28 November 2026. I wrote the spec, decided the business rules and designed the app; AI agents wrote most of the Flutter code against that spec, and I reviewed every change. The app is front end and sample data only, with no backend and no real sign-in.

## The business before the screens

Before drawing anything I ran a round of research on how primary sales work in Vietnam: where leads come from, how companies hand them out to brokers, what a bank asks for when lending on an off-plan flat (I used Techcombank's package as the model), and at which step the 2023 Real Estate Business Law allows money to change hands. With that read, I settled eight decisions in one sitting and wrote spec v0.1: scope, information architecture, data model, state machines for leads, units and interest forms, and the loan formula.

A few of those decisions shaped the whole app. A lead handed out by the system has 15 minutes to be claimed before it moves to someone else, so the first screen has to show the clock running. An interest form takes no money; it only records what a buyer wants, either a unit or a place at a launch event. A lead becomes a customer only when the sale contract is signed; a deposit still leaves them a lead, because deposits can be cancelled. KPI keeps two headline numbers, buyers closed and sales value, with everything else further down.

## Five tabs

The app has five tabs: Today, Clients, Projects, Messages and KPI. Today answers "what do I do first": leads waiting to be claimed with their countdown, the day's tasks, a KPI summary and forms waiting for approval. Clients puts leads and buyers in one searchable list, because brokers look people up by name or phone number, rarely by status. Projects goes from the list to a project, to its inventory by tower and floor, then to a single unit. Messages lets a broker drop a unit card, a loan breakdown or an interest form straight into the chat with a buyer.

Tools used in several places open as sheets: the loan calculator, a new interest form, a paperwork request and a new lead. Opened from a unit, the loan calculator starts with the unit's price and the project's loan package filled in.

## Rules inside the app

Most of my time went into putting the rules into the actions themselves, so brokers do not have to remember them. Article 23 of the 2023 Real Estate Business Law allows a deposit only once a project is cleared for sale. So for a project that is not cleared, the app will not create a unit interest form; it only offers registration for the launch event, with a line saying why.

The inventory has rules of its own. Only an available unit can take a form. Two leads cannot put a deposit on the same unit: when a broker moves a lead to Deposited, the app takes only an available unit from that lead's shortlist, and if none is left it refuses and says why. If a deposited lead moves to another status before the contract, the unit goes back to available.

The loan calculator follows the bank's limits: up to 80% of the price for a home to live in, 75% for an investment, with caps on term and on the capital grace period. A project's loan package can only tighten the bank's limits, never loosen them. The rate after the promotional period is an assumption for the demo, since the bank does not publish it.

## One app, three devices

The app follows the iOS 27 design guidelines and runs on iPhone, iPad and iPhone Duo, a foldable with an outer and an inner screen. On iPad the list sits beside the detail. On iPhone Duo I followed Apple's iOS 27 kit: no top bar at all, with every page action and the tab bar moved into a vertical column on the right, each button a 48pt circle. That meant going back over every page, because the Save button, the Back button and toasts had all assumed a top and a bottom bar.

The web build at re.ontheshore.biz wraps the app in a device frame, with switches for iPhone, iPad and iPhone Duo, Light and Dark, and Vietnamese and English. Project and show-flat photos are openly licensed and credited; I did not use developers' marketing images.

## Working with AI

The agents write code faster than I can read it, so I rely on checks rather than on my own memory. Every piece of UI gets three rounds against the project's DESIGN.md, review, fix, review again, before it counts as done. After each large batch a separate agent audits the whole repo and I check each finding myself; the first two audits found 22 problems, among them sample data where two leads had a deposit on the same unit. The suite now has 103 tests, including one that taps through all five tabs.

Some things only show on a device. On the iOS simulator the keyboard pushed the floating tab bar up between the text field and the keys, and the chat's back button named the wrong tab when opened from Clients. Neither showed up on the web build.

## Demo

The demo runs at [re.ontheshore.biz](https://re.ontheshore.biz). Every client, project and unit in it is sample data.
