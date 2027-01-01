---
layout: post
title: "Coming Soon: Us + 1, and Delroy Goes Open Source"
date: 2026-12-29
author: "Yigit Yildiz"
excerpt: "Two releases are on the way. One is a cosy game for two people and the pet they share. The other is the agent harness I have been building since June, which I am opening up because I want you to tell me what is wrong with it."
tags: [update]
---

I have two releases coming, and they could hardly be more different. One is a small wooden cottage with a cat in it. The other is an agent harness with 473 API routes. Neither is out yet, and I would like to tell you about both.

## Us + 1

[Us + 1](/projects/us-plus-one/) is a mobile game for two people. You share a cottage, a little town, a park, and one pet that you have to agree on.

<div class="project-media">
  <figure>
    <video controls playsinline preload="none" poster="/assets/img/us-plus-one/new-look/cottage-poster.webp" width="720" height="1560" aria-label="Coming home."><source src="/assets/video/us-plus-one/new-look/cottage.mp4" type="video/mp4"></video>
    <figcaption>Coming home.</figcaption>
  </figure>
  <figure>
    <img src="/assets/img/us-plus-one/new-look/pet-store.webp" alt="Four pets in baskets, a fox, a dog, a blob and a cat" loading="lazy">
    <figcaption>The first big decision.</figcaption>
  </figure>
  <figure>
    <img src="/assets/img/us-plus-one/new-look/messages.webp" alt="A notebook page with a short chat between two people" loading="lazy">
    <figcaption>Your chat, as a notebook.</figcaption>
  </figure>
</div>

The idea started with a simple thought: most of what two people share on their phones is a chat window, and a chat window is not a very nice place to live. So I made it a house.

**What you get:**

- **A pet you share.** Blob, cat, fox or dog. One of you suggests, the other agrees or argues. After that you both feed it, wash it and play with it.
- **A home for your messages and plans.** The chat is a notebook, and photos and dates are pinned to a calendar. Messages and photos are encrypted on your phone, so only the two of you can open them.
- **Table games you can leave halfway.** Chess, draughts, snakes and ladders, dominoes, crazy eights and jacks. Make a move, go to work, find out in the evening what they did.
- **A park with 3D mini-games.** An obstacle race in the sky, laser tag, hide and seek, volleyball, a kitchen for ghosts and a dragon with too much gold. For now you play these with computer pets and not with each other.
- **A calm place.** No adverts and no streaks. If you both have a busy week, the pet can stay at the inn and nobody is punished.

You can also live there alone and move in with somebody later.

<div class="project-media">
  <figure>
    <video controls playsinline preload="none" poster="/assets/img/us-plus-one/new-look/cloud-tumble-poster.webp" width="720" height="1560" aria-label="Cloud Tumble. An obstacle race through the sky."><source src="/assets/video/us-plus-one/new-look/cloud-tumble.mp4" type="video/mp4"></video>
    <figcaption>Cloud Tumble. An obstacle race through the sky.</figcaption>
  </figure>
  <figure>
    <video controls playsinline preload="none" poster="/assets/img/us-plus-one/new-look/dragons-hoard-poster.webp" width="720" height="1560" aria-label="Dragon's Hoard. Take the gold, then run."><source src="/assets/video/us-plus-one/new-look/dragons-hoard.mp4" type="video/mp4"></video>
    <figcaption>Dragon's Hoard. Take the gold, then run.</figcaption>
  </figure>
  <figure>
    <video controls playsinline preload="none" poster="/assets/img/us-plus-one/new-look/laser-tag-poster.webp" width="720" height="1560" aria-label="Laser tag. A hit puts you in a bubble."><source src="/assets/video/us-plus-one/new-look/laser-tag.mp4" type="video/mp4"></video>
    <figcaption>Laser tag. A hit puts you in a bubble.</figcaption>
  </figure>
  <figure>
    <video controls playsinline preload="none" poster="/assets/img/us-plus-one/new-look/midnight-kitchen-poster.webp" width="720" height="1560" aria-label="Midnight Kitchen. Dinner for ghosts."><source src="/assets/video/us-plus-one/new-look/midnight-kitchen.mp4" type="video/mp4"></video>
    <figcaption>Midnight Kitchen. Dinner for ghosts.</figcaption>
  </figure>
  <figure>
    <video controls playsinline preload="none" poster="/assets/img/us-plus-one/new-look/hide-and-peek-poster.webp" width="720" height="1560" aria-label="Hide and Peek. One of these toys is somebody hiding."><source src="/assets/video/us-plus-one/new-look/hide-and-peek.mp4" type="video/mp4"></video>
    <figcaption>Hide and Peek. One of these toys is somebody hiding.</figcaption>
  </figure>
  <figure>
    <img src="/assets/img/us-plus-one/new-look/chess.webp" alt="A chess board with a cat watching from above" loading="lazy">
    <figcaption>Chess, with a referee.</figcaption>
  </figure>
</div>

It is coming to iPhone and Android. What is left is switching on the servers, testing with real pairs of people on real phones, and the paperwork both stores ask for. I will give a date when I have one I can keep.

## Delroy is going open source

[Delroy](/projects/delroy/) is the agent harness I have been building since June. It is the machinery around a model that makes it an agent you can hand real work to: the loop, the tools, the permissions, the workflows and the budgets. It runs on your own machine, works with thirteen model providers, and you can follow the same run from a desktop, a browser, a terminal, an iPhone or a pair of smart glasses.

![Delroy's agents in 3D](/assets/img/delroy/core-agents.webp "My own agents in Delroy, drawn as one connected sphere")

So far I have been its only real user, and that is the problem. I know where to click. I know which parts are strong and which ones I quietly avoid. I have tests, graded tasks and a long document about what went wrong, and all of them share one blind spot, which is me.

So I am getting it ready to be open source. The repository is still private while I clean it up, write a setup guide that does not assume you are me, and choose a licence.

**When it is out, your feedback on the harness would be much appreciated.** These are the things I most want to hear about:

- **Setup.** Where did you get stuck in the first ten minutes?
- **Trust.** Did it ask for permission too often, or not often enough?
- **Big jobs.** When it split work between several agents, did you understand what it was doing, and was the result worth it?
- **What is missing.** What made you go back to the tool you used before?

Blunt is good. "I gave up at step three" helps me more than a star.

You do not have to wait for the release either. The [project page](/projects/delroy/) explains how it works, and the [engineering document](/documents/delroy.pdf) goes much deeper, including the parts that failed. If something there looks wrong to you, tell me now, while it is still cheap to change.

## Stay in touch

Both releases will be announced here. Leave a comment below, or use the [contact form](/#contact) if you and your plus one would like to try the game early, or if you want to be one of the first people to break Delroy.
