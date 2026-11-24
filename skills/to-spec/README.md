# to-spec

Turns a conversation that has already settled a plan into a spec, and publishes it to an issue tracker. It does not interview you. It checks the test seams with you, then writes the spec from what was already decided. Use it when the work is too big for one agent session; then split the spec with `to-issues`. It works well after a `grill-flow` session.

Run it by typing `/to-spec` (or `$to-spec` in Codex). Agents do not load it on their own.

This file is for people. Agents load `SKILL.md`, which holds the instructions.

## Adjust your installed copy

The skill does not assume an issue tracker or label names. It uses what is clear from context or your instructions, and asks otherwise. Once you install it into a project, consider editing your copy to name your tracker, its labels, and where local spec files go, so it stops asking.

## Attribution

`to-spec` is based on the `to-spec` skill by Matt Pocock:

- Source: https://github.com/mattpocock/skills, file `skills/engineering/to-spec/SKILL.md`
- Version read: commit `d65391149dbb5fe76478e76fa8d5122b2aa5a70e`

It keeps his process, seam check, and spec template, and most of his wording. It drops the dependency on his setup skill: the tracker and labels come from context or a question instead of a setup file. It never applies a ready-for-agent label to the spec, uses a glossary and ADRs only when the repo already has them, and lets refactors skip user stories.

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
