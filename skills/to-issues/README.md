# to-issues

Breaks a spec, plan, or conversation into tracer-bullet issues: thin slices that each work end to end and fit in one fresh agent session. Each issue lists the issues that block it. The skill shows you the breakdown first and publishes nothing until you approve it. It usually follows `to-spec`; run both in the same session so the spec does not have to be fetched back.

Run it by typing `/to-issues` (or `$to-issues` in Codex). Agents do not load it on their own.

This file is for people. Agents load `SKILL.md`, which holds the instructions.

## Adjust your installed copy

The skill does not assume an issue tracker or label names. It uses what is clear from context or your instructions, and asks otherwise. Once you install it into a project, consider editing your copy to name your tracker, its labels, how it links blockers and parent issues, and where local issue files go, so it stops asking.

## Attribution

`to-issues` is based on the `to-tickets` skill by Matt Pocock:

- Source: https://github.com/mattpocock/skills, file `skills/engineering/to-tickets/SKILL.md`
- Version read: commit `d65391149dbb5fe76478e76fa8d5122b2aa5a70e`

It keeps his vertical-slice rules, blocking edges, wide-refactor sequencing, quiz step, and most of his wording. It says "issue" instead of "ticket". It drops the dependency on his setup skill: the tracker and labels come from context or a question instead of a setup file. It applies no ready-for-agent label unless asked, and uses a glossary and ADRs only when the repo already has them. It adds a Demo line to each issue, a check that acceptance criteria can fail, and a nudge toward fewer slices.

The original is under the MIT license:

```
MIT License

Copyright (c) 2026 Matt Pocock

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
