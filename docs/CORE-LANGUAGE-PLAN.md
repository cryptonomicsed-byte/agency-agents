# Core-language plan (R-agency-agents-01)

**Decision already made:** no runtime. The core target is **None (persona pack)**. Bino approved that plan in chat on 2026-12-08. This document records how the fork follows it. It does not pick a new placement. Placement is still pending, and that choice is not this row.

## What the pack is

This repository is a reference fork of `msitarzewski/agency-agents`. It holds specialist write-ups (personas), plus the small scripts that install or convert those write-ups. It is not an agent that runs, remembers, or settles anything.

Counted on 2026-11-10 (tokei, from the eco map):

| Language | Lines | Share |
|---|---:|---:|
| Shell | 2991 | 75% |
| Python | 948 | 24% |
| PowerShell | 36 | 1% |

Those files are pack tooling (install, convert, checks). They are not a product core.

## Polyglot rule this plan follows

Each product in the eco has one core language that matches its job. A core has to be real code in that language, not a wrapper around a different language.

This pack has no job that needs a core language:

- It does not gate sessions or identity (that would be Rust).
- It does not hold memory (Julia), supervise swarms (Elixir), or keep economic records (Move).
- It does not stream or relay (Go), and it is not the companion app (TypeScript).
- Python here is upstream conversion and install help, not the eco's tool runtime.

So the map assigns **power: No migration**, **core target: None (persona pack)**, **plan: No runtime**.

## What we will not do

- Do not rewrite the Shell, Python, or PowerShell into Rust, Elixir, Julia, Move, Go, Clojure, or TypeScript.
- Do not add a server, a scheduler, a wallet, a memory store, or a language-policy check that pretends this pack is a runtime.
- Do not treat the scripts as the thing the eco "owns." They stay so the persona files can still be installed the way upstream expects.

## What stays allowed

- Keep and patch the existing scripts when an upstream fix needs them.
- Add or edit persona markdown. That is the product.
- Leave placement for a later owner decision. This plan does not guess a sector home.

## Done when

The plan matches the polyglot map and the owner approval already given. Evidence is this file on a pull request. The checklist row stays open until that approval is recorded on the board. This change does not tick the row.
