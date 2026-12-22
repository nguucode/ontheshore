---
title: "Marram - Design System"
role: "Lead Product Designer"
year: "2025"
summary: "A design system shared across many projects, built for a design team that had never worked with one. Each project gets its own colors without touching a component."
cover: "/projects/marram/cover.jpg"
facts:
  Year: "2025"
  Duration: "6 weeks"
  Role: "Lead Product Designer"
  GitHub: "https://github.com/nguucode/marram"
  Storybook: "https://marram.ontheshore.biz/storybook/"
  Figma: "https://www.figma.com/community/file/1703248516247985173/marram-design-system"
order: 1
draft: false
---

My previous company took on many projects, but the design team had no design system. On every project they drew everything again from scratch, from a single button to a full data table. They did not yet know what a design system is or what goes into one, let alone how to apply one system to many projects. I built Marram to solve those two problems.

## Every project started from scratch

Every project began with an empty file. A screen needed a button, so someone drew a button. It needed a date picker, so someone drew a date picker, and each designer drew for their own screens. The same button ended up looking different in every file, and developers coded from whichever file they happened to open. Each time a client asked for a change, nobody on the team could be sure they had fixed every screen it touched.

Nobody on the team had worked with a design system before either. Which parts a design system has, which must come first, which are built on which: all of it was unclear to them. Even if they had wanted to start, they would not have known where.

## No two projects look alike

Each project also has its own identity. Brand colors differ, as you would expect, and beyond that one client likes sharp square corners while another prefers soft rounded ones. A set of components drawn for one project could not be carried over to the next. And if every project needs its own set drawn, having a design system is pointless.

<figure class="shot">
  <img src="/projects/marram/rieng.svg" alt="Three projects compared on four things. Brand color: blue, green, violet. Gray tone: neutral, warm, cool. Corner radius: slightly rounded, fully rounded, square. Appearance: light, light, dark." loading="lazy" />
  <figcaption>Four things each project has of its own: brand color, gray tone, corner radius, and a light or dark appearance.</figcaption>
</figure>

## To solve this, I needed...

I set two requirements for Marram. Someone who knows nothing about design systems should open it and still understand what it contains and find what they need right away. The whole company should share one set of components, and a project that needs its own colors or shapes should be able to customize them without touching the components.

Designers work in Figma and developers work in code. So however Figma is organized, the code has to be organized the same way.

<figure class="shot">
  <img src="/projects/marram/cau-truc.svg" alt="The structure of Marram in three stacked layers. At the bottom, Foundations: Color, Typography, Spacing, Sizing, Radius, Elevation, Motion, Focus, Layering, Breakpoints, Cursors, Icons. In the middle, Tokens: names by purpose that point to values in Foundations. On top, Components in groups: Atomic Elements, Buttons, Controls, Inputs, Data Display, Navigation, Notifications, Overlays, Loaders, States, Charts. On the right, Theme: accent color, gray tone, light or dark, radius, changing the tokens for each project." loading="lazy" />
  <figcaption>The structure of Marram: Foundations at the bottom, tokens in the middle, Components on top; a Theme changes the tokens for each project.</figcaption>
</figure>

## Foundations and Components

I split Marram into two layers. Foundations is the base layer: color, typography, spacing, radius and elevation. Components is the layer above: buttons, inputs, tables, notifications and many more, which I grouped by what they do. Every component is built from what already exists in Foundations.

The same split holds in all three places the team works every day: the docs on Storybook, the code folders and the Figma file.

Marram follows the design token principle. Take color as the example. The base palette holds only color scales running from light to dark, and says nothing about which color is for what. Tokens do that part. Each token is named for its purpose, such as the background of the primary button or the border of a focused input, and points to one color in the base palette. Components use tokens only and never take a color straight from the base palette.

<figure class="shot">
  <img src="/projects/marram/token.svg" alt="Three columns joined by arrows. Components, a button and an input, use tokens. Tokens are named for their purpose, primary button background and focused input border, and point to one color in the base palette. A red dashed line reads: components never take a color straight from the base palette." loading="lazy" />
  <figcaption>Components use tokens, and each token points to one color in the base palette.</figcaption>
</figure>

To make sure the rule is followed, I let the tools enforce it. In Figma the base palette is hidden from the color picker, so designers only see tokens. In code, components are only allowed to call tokens.

For newcomers, the docs lay out a reading order: start at the Overview page of Foundations, read through Foundations, then move on to Components. Every component page has the same three parts:

- Overview: what the component is and what it is for.
- Specs: a numbered drawing of each part, with sizes and colors.
- Guidelines: when to use it and when not to.

Figma follows the same three parts. Once you have read one component, every other one reads quickly.

<figure class="shot">
  <img src="/projects/marram/trang-component.jpg" alt="The Button page in the Marram Figma file. On the left, every variant of the button. In the middle, the Specs section with a numbered drawing of the parts and tables of sizes and colors. On the right, the Guidelines section with when to use it and when not to, do and don't examples, and accessibility notes." loading="lazy" />
  <figcaption>The Button page in Figma: the button's variants, with Specs and Guidelines beside them.</figcaption>
</figure>

## One design system, every project

Because components use tokens only, giving a project its own colors just means pointing that project's tokens to different colors. The components stay exactly as they are.

All customization goes through Theme. Each project sets its accent color, gray tone, light or dark appearance and corner radius in a Theme. Once that is set, every component in the project changes to match. If one area of an app needs different colors from the rest, it gets a Theme of its own.

<figure class="shot">
  <img src="/projects/marram/ba-theme.jpg?v=2" alt="The same group of components, tabs, radio buttons, a select, a switch, an input and a Save button, shown under three Themes. The first is blue with medium rounded corners. The second is green with fully rounded corners. The third is violet on a dark appearance with square corners." loading="lazy" />
  <figcaption>The same group of components under three Themes, differing in accent color, gray tone, corner radius and light or dark appearance.</figcaption>
</figure>

Each project picks its own accent color, so I cannot check every color in advance to see whether text on it stays readable. I gave that job to the machine. All of Marram's colors live in one set of source files. From those files a program generates the palette for code and the color variables for Figma, so the two always match. The program also measures the contrast of each accent color against white text and black text, then picks a background and text pair with enough contrast to read easily. If a color has no pair that passes, the program reports an error and stops.

<figure class="shot">
  <img src="/projects/marram/nguon-mau.svg" alt="Process diagram. A set of source files holds every color in Marram. A program reads them, builds the palette, measures contrast and picks readable text colors, then produces the palette for code and the color variables for Figma, so the two always match. If a color lacks contrast, the program reports an error and stops." loading="lazy" />
  <figcaption>One set of source files produces the palette for code and the color variables for Figma.</figcaption>
</figure>

## The whole team works on one design system (and its smaller variants)

The whole design team moved to Marram. Buttons, date pickers, data tables: there is now exactly one version of each. Designers take what they need and nobody redraws anything, so one person's screens sit next to another's as if the same person had made them all. Developers no longer wonder which file is the right one, because Figma and code use the same names.

When a client asks for a change, the team makes it in one place and every screen that uses the component updates with it.

New projects no longer begin with an empty file. The team takes the existing components and sets a Theme for the project, and the colors and shapes are done. Someone new to the team only has to read the docs from Foundations to Components to know what the design system contains.
