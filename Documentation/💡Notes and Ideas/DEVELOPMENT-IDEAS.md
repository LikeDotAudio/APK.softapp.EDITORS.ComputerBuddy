# Design ideas in EDITORS.ComputerBuddy

These ideas are visible in the code and its history. Roadmap items live only in the root `roadmap.htm`.

## Scoring instead of a type flag

The bus has no single "this is a computer" fact. Each fact adds or removes points and keeps its reason.

## Timelines keep agents fresh

Retained tables change rarely. The 30 s `BareMetalTimeline` post is folded into them.

## A pure core

`networkComputers.js` takes `(topic, text)` pairs. The tests feed it a capture of a real bus.

## Read next

[Character](../%F0%9F%8F%9BPhilosophy/CHARACTER.md) and [Principles](../%F0%9F%8F%9BPhilosophy/PRINCIPLES.md).
