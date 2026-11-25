# ADR 0003: Install by guide, at either level

Date: 2026-11-25

## Status

Accepted. Supersedes [ADR 0002](0002-per-repo-install.md).

## Decision

Skills may be installed per project repo or at the user level. The choice is made per machine and per skill. Installation follows [`docs/installing-skills.md`](../installing-skills.md), a guide an agent or a person carries out; this repository ships no install script.

Both levels use one layout: copies in a shared `.agents/skills/` folder, linked into each harness's own skills folder.

This repository stays agnostic to the machine it is on: no absolute paths or assumptions about where other repos are checked out.

## Consequences

One machine can carry a common set of skills in every project while another keeps them per repo. Per-repo installs still work in fresh clones and cloud sessions; user-level installs do not. Copies can drift from this repository at either level, so updates are explicit reinstalls, and the guide's `diff` check finds stale copies.

An agent following a guide is less repeatable than a script. The work is small enough, a folder copy and a link, that the guide's "look before writing" step is the safeguard.

## Why ADR 0002 changed

ADR 0002 rejected user-level installs because every skill then served one or two repos. The engineering skills (`to-spec`, `to-issues`, `implement`, and the rest) apply to any project, and orchestrated worker agents need them wherever they start. The install script was dropped because it ran rarely, and each new case, such as a second level or an existing harness folder, needed another flag, where an agent can look at the machine and adapt.
