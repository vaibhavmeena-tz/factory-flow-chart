# Factory Flow Chart

A one-page guide to how a ticket moves through the software factory: a GitHub issue goes in, a merged pull request comes out, with the agents, models, loop guards and project notes along the way.

**View it:** https://vaibhavmeena-tz.github.io/factory-flow-chart/

- **Follow one ticket**: a 3D factory floor. A ticket rides a conveyor belt past one machine per stage; Anthropic's cloud floats over whichever agent is thinking, and arcs show the loops back to the builder. Tap a machine, swipe, or press Play. Link straight to a stage with `#stage=7`.
- **The full map**: the four-lane swimlane chart. "Trace the stage above" lights up that stage's boxes and arrows. On phones it becomes a single vertical list.
- **Now you try**: three quick questions, each linked to the stage that answers it.
- Models and effort, project notes and sync states, when a job stops for you (with copyable commands), and the files each step leaves behind.

It's a single static `index.html` with no build step. The 3D scene uses three.js 0.149.0 from jsDelivr; without WebGL the page falls back to a flat stage track. Edit it and push to `main` to update the hosted page.

## Share it

`qr/` holds a QR code that opens the page (`qr.svg` for print, `qr.png` at 1024 px) and `share-card.png`, a 1080×1350 card with the title, the QR code and the link, ready for chat or a slide. The page footer shows the same QR code on wide screens.
