---
title: "DesignOps - Building a design team"
role: "Senior Designer as Consultant"
year: "2024"
summary: "A design team of eight had no shared process, and every designer worked their own way. This is how we learned to work the same way, one step at a time."
cover: "/projects/designops/cover.jpg"
facts:
  Year: "2024"
  Duration: "About 1 year"
  Role: "Senior Designer as Consultant"
  Prototype: "https://designops.ontheshore.biz"
order: 1.5
draft: false
---

When I started working with the design team as a consultant, it already had about eight designers, each embedded in a squad doing client projects. The team had no shared process yet, and no career path for the designers either. In the first few weeks of watching them work, I noticed each of them had their own way of doing things. Given the same kind of request, one designer talked to users before designing anything, and prepared the empty and error states too. Another handed in a few very good-looking screens, and that was all. So what decided whether a design was good or not? It turned out to depend on who happened to pick up the work that day.

Was it only my team? Later I read [Nielsen Norman Group's survey](https://www.nngroup.com/articles/designops-maturity-low/) and learned that many teams are in the same place. Of the 557 design practitioners surveyed, only 17% said their team had a design process that was written down and shared by everyone. Teams with a consistent way of judging design quality were rarer still, at 6%.

## When is a design "done"?

The first thing I did was ask each person for about half an hour to talk one on one: the designers, the project managers, and the engineers who received the team's files. Every conversation came down to one question: in your view, when is a design done?

The designers said it was done when the client approved it. The project managers said it was done when it met the date promised to the client. The engineers said it was done when they could open the file and build from it without having to message anyone with questions. All three groups worked on the same project every day, and yet each understood the single word "done" differently. With that, how could we avoid handing off a design and then having to fix it?

To see it more clearly, I took design work the team had just finished and traced it back step by step, from receiving the brief to the engineer finishing the screen. Looking closely, each piece of work had taken a different path. In one, the designer started designing before anyone had written down what problem was being solved. In another, there was exactly one option, and it went straight to the client. In a third, the handoff was complete, and only during the build did the engineer find the empty and error states missing, so the designer had to go back and design them while in the middle of other work.

<figure class="shot">
  <img src="/projects/designops/ba-duong.svg" alt="Three design requests going through five things: problem written down, discovery, several options, all states, handoff. Request A started designing before anyone wrote down the problem. Request B had only one option. Request C was missing screen states, and after handoff the designer had to go back and design them." loading="lazy" />
  <figcaption>Three design requests, each on its own path. Red marks work that was skipped or had to be redone.</figcaption>
</figure>

I also noticed that nobody told the designers what to do first or how far to go before moving on, so they watched the colleague sitting next to them and did the same. And since everyone had their own habits, the team ended up with a dozen informal processes to follow.

Feedback on designs was a particular case. The comment designers heard most was "it's not there yet" or "it's not wow yet". Not there in what way? Compared with what? They didn't know, and to be honest, often the person giving the feedback found it hard to say clearly either.

## The whole team needed one shared system

I noted down every point, then ran a workshop where the whole team sorted similar problems together. Once sorted, the group with the most notes pointed to one problem: the team had no standard process. Without one, each person decided for themselves which steps to do, which to skip, and when the work counted as done. The other issues, from fixing designs after handoff to feedback by taste to designers not knowing what to do next, all traced back to this.

<figure class="shot">
  <img src="/projects/designops/affinity.svg" alt="Affinity diagram. Sticky notes sorted into groups. The largest group, in the middle, is no standard process. Four smaller groups around it: still fixing after handoff, feedback by taste, not sure what comes first, everyone has their habits. Arrows from the four small groups all point to the large one." loading="lazy" />
  <figcaption>The problems after sorting: four smaller groups all lead back to the largest one, no standard process.</figcaption>
</figure>

I rewrote it as one big question for the whole team to think about: how do we make every request, whoever picks it up, go through the same steps, and make "done" mean the same thing to designers, project managers and engineers?

The team needed a solution, and it had to be easy enough to understand that anyone on the team, or anyone just joining, could read it and know which step they were on and what was still missing.

## A five-step process, and a career path for going further

The whole team sat down and listed what we could do: write a shared process, make a checklist to review before handoff, keep a fixed design review every week, write a brief template, buy another work tracking tool. Every one of them sounded reasonable, so which should come first? We scored each one on two things: how much of the problem it solved, and how much effort it would take. After discussing and agreeing, the shared process and the handoff checklist came out on top, so we focused on those two first.

<figure class="shot">
  <img src="/projects/designops/uu-tien.svg" alt="A four-box matrix. The vertical axis is how much of the problem a task solves, the horizontal axis is effort. Solves a lot with little effort, do first: handoff checklist and shared process. Solves a lot with a lot of effort, plan it: weekly design review. Solves little with little effort, when there is time: brief template. Solves little with a lot of effort, not now: work tracking tool." loading="lazy" />
  <figcaption>The things we could do, scored by how much of the problem they solve and the effort they take.</figcaption>
</figure>

Our process has five steps: intake, discovery, direction, refine, then handoff and QA. For each step we wrote down three things: what must be in place before starting, what work happens in the step, and what must be there for it to count as complete. Between two steps there is a gate, and work that hasn't passed it doesn't move on. Suppose a designer is at the direction step. They complete it only when they have at least two options, sketches are fine, have recorded which direction they chose and why, and the client has agreed to it. What if there is only one option? Then they can't move to the refine step yet.

<figure class="shot">
  <img src="/projects/designops/quy-trinh.svg" alt="Five steps in a row: intake, discovery, direction, refine, handoff and QA. Between two steps sits a diamond-shaped gate, with the condition for moving on written below it. Gate 1: a real design problem, inside the project scope. Gate 2: problem framed, with evidence behind it. Gate 3: two options or more, one direction chosen, client agreed. Gate 4: the design passed the checklist at design review." loading="lazy" />
  <figcaption>The five-step process. Each gate states the condition for moving to the next step.</figcaption>
</figure>

Every Friday afternoon the team holds a design review, and the checklist is reviewed there. The Seniors give feedback based on the checklist and the team's design principles. So the presenter knows right away which lines are still missing, and no longer has to guess what the reviewer means.

## Starting with one squad

The first version of the process was exactly one page long. I asked one squad to try it for a month, on the real requests of the project they were working on.

What if I had rolled it out to the whole team that day? Luckily we tried it first, because that month exposed two things I hadn't foreseen. The first version required every request to go through all five steps. Did changing the text on a button really need discovery and two options? The designers found it a nuisance and started taking shortcuts without telling anyone. I adjusted it: a small change may skip discovery, while any change that makes users work differently still has to go through it in full. The other issue was at handoff. Engineers reading the file on their own still missed questions, and only got stuck once they started building. We added a short review where the designer and the engineer go through the design together before the build.

<figure class="shot">
  <img src="/projects/designops/truoc-sau.svg" alt="Two rows compared. First draft: every request went through all five steps. After the trial month, the process branches after intake: a small change goes straight to direction, anything else goes through discovery first. Between refine and handoff there is a new step, a walkthrough with the engineer." loading="lazy" />
  <figcaption>The two adjustments after the trial month.</figcaption>
</figure>

The team agreed both adjustments at the retro at the end of the month. Only after that did the other squads start using the process. We have kept the habit since: anyone who wants to change the process brings it to the monthly retro, and the whole team discusses it before anything changes.

## Things started to fall into place

Now every request goes through the same five steps, whoever picks it up. The project managers can look at a ticket and see which step the work is on and what is missing before it can move, without messaging each designer.

"Done" now means the same thing to everyone. Files reach engineers with every screen state in place, and the designer has already walked them through it, so they rarely need to ask again. Designers are also pulled back to fix old work in the middle of new work far less often.

And the design review? Much lighter than before. People give feedback against the checklist and the principles, so the presenter leaves with a list of things to fix, each one clear.

The Juniors in particular. Anyone new only needs to read one page of process to know what comes first and how far to go before moving on, and whichever squad they join, they learn the same way of working.

If you'd like a closer look, I rebuilt the five-step process, the checklist and the meeting schedule in [the prototype](https://designops.ontheshore.biz), with an illustrative team.
