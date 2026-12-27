---
title: "Polaris UI Templates - Built for Shopify"
role: "Senior Product Designer"
year: "2025"
summary: "UI templates for apps that run inside the Shopify admin. A team that starts from them meets the Built for Shopify design requirements from the first screen."
cover: "/projects/polaris-templates/cover.png"
facts:
  Year: "2025"
  Duration: "6 months"
  Role: "Senior Product Designer"
  Figma: "https://www.figma.com/community/file/1717931363910500796"
  Prototype: "https://claude.ai/artifact/4t3Rx6ySNNFuvgf2BpoBAa"
order: 4
draft: false
---

On the Shopify App Store, the apps that Shopify judges to be of the highest quality carry the Built for Shopify badge. An app with the badge ranks higher in search results, and Shopify also recommends it inside the merchant's own admin. So what does an app have to meet to earn the badge? Besides the conditions on installs, ratings and speed, it has to pass a long list of design requirements, and each requirement comes with its own list of reasons an app gets rejected. Meanwhile, many Shopify apps are built by small teams, some without a designer at all, and they usually open the requirements only once the app is finished. I built Polaris UI Templates so that a team like that can start from screens that already meet those requirements.

## The requirements are only read once the app is finished

I once designed a profit analytics app for Shopify merchants, so I know where an app team puts most of its effort: features. The interface grows feature by feature, and whenever a screen needs something, the team adds it. Only on the day they apply for the badge does the team hold the app up against Shopify's requirements.

Read one line at a time, the reasons for rejection all look minor: a form has its own save button instead of using the admin's save bar, an error message disappears by itself after a few seconds, two banners sit right next to each other, red is used for something that is not an error, or a sub-page has no way back to its parent. Fixing one of these is not hard. But what if the same mistake repeats across twenty screens? Then the team has to go back through the whole app, and even after the fixes they cannot be sure nothing was missed, because every screen was built in its own way.

## Merchants spend the whole day in the admin

Look at it from the merchant's side. They work in the Shopify admin all day, from fulfilling orders and updating products to reading reports, and any app they install opens right inside that same admin. Suppose the app has its own navigation, its save button sits somewhere else and its tables behave differently. The merchant then has to learn, from scratch, how this one app works. And is there any store that installs just one app?

Reading the Built for Shopify design requirements closely, I noticed that most of them come from that same wish on the merchant's side: to open an app and still feel at home, as if they had never left the admin. The rest are there to stop things that get in the way, such as a window that opens by itself as soon as the page loads, a countdown timer pushing the merchant to upgrade, or a promotion that cannot be dismissed.

## Two requirements for the templates

So what do the templates have to do to keep teams out of that situation? From what I had learned, I set two requirements.

- Every Built for Shopify requirement must be solved once, inside the template, so that whoever builds a new screen no longer has to remember it.
- When Shopify changes the look of the admin, the app must change with it, without the team redesigning a single screen.

Alongside these two requirements there was one constraint I had to respect. Polaris, Shopify's design system, does not let an app change the colors or the typeface of its components. At first that sounds like a limit on the designer. But once color and type are decided by Polaris, templates can only differ in how the layout is arranged, in the content and in the states of a screen, and I put all of my effort into those three.

## The app is a tenant in Shopify's building

I think of the app as a tenant renting an office in Shopify's building. The corridors, the lifts and the signs belong to the building, and the tenant only arranges the furniture inside their own room. How does that apply to an app? The navigation, the title bar, the save bar, modals and toasts are all drawn by the admin. The app only declares what goes in them through App Bridge, the toolkit Shopify provides for an app to talk to the admin. In the templates, no screen redraws any of those parts.

Take the save bar. When a merchant edits a form and has not saved yet, the admin's save bar appears at the top of the page by itself, in exactly the place they see it whenever they edit a product. So whoever builds a new form does not need to add a save button at all.

Inside the room, all content sits in Polaris containers, and no screen sets a color or a typeface of its own. Because of this, whenever Shopify updates the look of the admin, the app changes with it.

<figure class="shot">
  <img src="/projects/polaris-templates/nguoi-thue.svg" alt="Diagram of an app screen inside the Shopify admin: the navigation, save bar, title bar, modal and toast are drawn by the admin; the content area in the middle is arranged by the app with Polaris components" loading="lazy" />
  <figcaption>What the admin draws and what the app arranges.</figcaption>
</figure>

## Every page type comes with all of its states

The Shopify admin repeats a small set of page types: a home page, a list page, a detail page and a settings page. I built templates for exactly these four, then added the page types every app needs but Shopify has no sample for: first-time setup, an analytics dashboard, a multi-step form, bulk editing and an error page.

Every template comes with all of its states, such as no data yet, loading and error. Why build the states in advance? Because many reasons for rejection land exactly on the moments when a screen is not in its normal state, and the home page is a typical example. Shopify requires the home page to show the status of the app and to show metrics. The setup guide must be dismissible once the merchant has finished the steps, and after it is dismissed the home page must not be left with only static content. The home page template is already arranged in that order: alerts that need action at the top, then the setup guide, and the key metrics below.

<div class="gallery" tabindex="0" role="region" aria-label="The home page in three states, scroll sideways">
  <figure class="shot">
    <a href="/projects/polaris-templates/home-first-run.jpg"><img src="/projects/polaris-templates/home-first-run.jpg" alt="The home page on first use: a setup guide with four unfinished steps, and metric tiles that say there is no data yet" loading="lazy" /></a>
    <figcaption>1 / 3 · First use: the setup guide on top, no data in the metrics yet</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/polaris-templates/home-syncing.jpg"><img src="/projects/polaris-templates/home-syncing.jpg" alt="The home page while the app is syncing order data from the store" loading="lazy" /></a>
    <figcaption>2 / 3 · Syncing data</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/polaris-templates/home.jpg"><img src="/projects/polaris-templates/home.jpg" alt="The home page in its normal state with the key metrics for the last thirty days" loading="lazy" /></a>
    <figcaption>3 / 3 · Normal: the key metrics for the last thirty days</figcaption>
  </figure>
</div>

## Red is only for errors

The sample app I built is a profit analytics app. Mention profit, and almost anyone will think of green for a gain and red for a loss. But Built for Shopify allows red only for errors and for actions that delete data. So is an order that lost money an error? Surely not, because it is simply something the merchant needs to know. That is why an order at a loss carries an orange badge with the word "Loss", a product with a missing cost carries a yellow badge, and red appears only when something has really gone wrong, for example when a data sync fails. Charts and the profit and loss report do not use color to tell good from bad at all.

Error messages follow one shared rule too. The error for a field appears right below that field, with text that says what is wrong and how to fix it. If a form cannot be saved, a banner at the top of the page says how many fields still need fixing. An error never goes into a toast that disappears after a few seconds, because the merchant may not have finished reading it.

<figure class="shot">
  <img src="/projects/polaris-templates/orders.jpg" alt="The orders list sorted by profit, lowest first: an order at a loss carries an orange Loss badge, orders with a missing cost carry a yellow Missing cost badge, profitable orders carry a green Profitable badge" loading="lazy" />
  <figcaption>The orders list: an orange badge for an order at a loss, yellow for an order with a missing cost.</figcaption>
</figure>

<figure class="shot">
  <img src="/projects/polaris-templates/form-error.jpg" alt="The settings page when the form cannot be saved: a red banner at the top says two fields need attention, and each field's error appears right below it" loading="lazy" />
  <figcaption>A form reporting errors: a banner at the top and the error right below each field.</figcaption>
</figure>

## Charts on a phone screen

Besides a computer, merchants also open the app on a phone. Shopify requires that the page does not scroll sideways and that a two-column layout stacks when the screen gets narrow. For tables, Polaris already handles this: on a narrow screen, a table turns into a list by itself.

Charts are harder, because Polaris has no chart component and I had to design my own. If a chart is simply scaled down to the width of the screen, the text on its axes becomes too small to read. So I designed every chart in two versions, one for wide screens and one for narrow screens, and the page picks the version that fits the place it is shown in. The waterfall chart has too many columns, so on a narrow screen I replace it with a table of figures altogether.

<figure class="shot">
  <img src="/projects/polaris-templates/analytics.jpg" alt="The Analytics page on a computer screen and on a phone screen: on the phone, the metrics stack into one column and the chart uses its narrow-screen version" loading="lazy" />
  <figcaption>The Analytics page on a computer screen and on a phone screen.</figcaption>
</figure>

## Building a trial profit analytics app

Whether a template is right or wrong only shows once content goes into it. I chose to build a profit analytics app, the kind of app I had designed before, because it has all the hard parts: tables dense with figures, forms for entering costs, connecting ad accounts and a multi-step import from a file. The sample figures agree on every screen, meaning revenue minus the costs gives exactly the profit shown. The sample data includes both orders at a loss and products with a missing cost. If the sample data held only the easy cases, how would anyone know what a screen does with the bad ones?

To view the app without a real store, I also built a mock admin shell around it. Then I checked every screen against Shopify's list of reasons for rejection, on both a computer screen and a phone screen. It was the check on the phone screen that showed the text in the charts had been scaled down too far, and the two versions of each chart described above came out of that.

The templates also exist as a Figma file, with design guidelines drawn from the Built for Shopify requirements themselves.

## New screens meet the requirements from the moment they are built

A team that starts from the templates no longer waits until the day of the application to open the requirements. The navigation, the save bar, modals, error messages and the use of color are all correct before the first screen has any content. When a new screen is needed, the team picks the page type that fits and replaces the content and the data, and the no-data, loading and error states are already there.

On the merchant's side, opening the app brings back what they already know from the admin: the save bar is where it always is, errors are reported where they always are, and even on a phone they can still use every function.

And when Shopify updates the look of the admin? An app built from the templates sets no color and no typeface of its own, so it changes with the admin and the team has nothing to redesign.

## Screens

<div class="gallery" tabindex="0" role="region" aria-label="Screens, scroll sideways">
  <figure class="shot">
    <a href="/projects/polaris-templates/gallery-products.jpg"><img src="/projects/polaris-templates/gallery-products.jpg" alt="The products list with cost, price and margin; a banner at the top points out a product that has no cost yet" loading="lazy" /></a>
    <figcaption>1 / 7 · Products: the cost and margin of each product</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/polaris-templates/gallery-order.jpg"><img src="/projects/polaris-templates/gallery-order.jpg" alt="The detail page of a profitable order: the line items, the cost breakdown and the profit summary" loading="lazy" /></a>
    <figcaption>2 / 7 · Order details: the cost breakdown and profit of one order</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/polaris-templates/gallery-expenses.jpg"><img src="/projects/polaris-templates/gallery-expenses.jpg" alt="The list of one-time and recurring expenses, with their category and schedule" loading="lazy" /></a>
    <figcaption>3 / 7 · Expenses: costs outside of orders</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/polaris-templates/gallery-marketing.jpg"><img src="/projects/polaris-templates/gallery-marketing.jpg" alt="The Marketing page with ad spend, ROAS and the connected ad accounts" loading="lazy" /></a>
    <figcaption>4 / 7 · Marketing: ad spend and connected accounts</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/polaris-templates/gallery-profit-and-loss.jpg"><img src="/projects/polaris-templates/gallery-profit-and-loss.jpg" alt="The profit and loss report: a waterfall chart from revenue to net profit and a table of figures for each cost line" loading="lazy" /></a>
    <figcaption>5 / 7 · Profit and loss: the report for a period</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/polaris-templates/gallery-import.jpg"><img src="/projects/polaris-templates/gallery-import.jpg" alt="The first of four steps for importing costs from a file: uploading the file" loading="lazy" /></a>
    <figcaption>6 / 7 · Import costs: importing costs from a file in four steps</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/polaris-templates/gallery-setup.jpg"><img src="/projects/polaris-templates/gallery-setup.jpg" alt="The first-time setup guide with four steps, currently on syncing orders" loading="lazy" /></a>
    <figcaption>7 / 7 · Setup: the first-time setup guide</figcaption>
  </figure>
</div>
