# grill-flow

A grilling interview that keeps the user in flow. The agent asks at most three questions per round, each with a recommended answer, and runs read-only research in the background while the user thinks and answers. The user never waits long for the next round, and each round is better informed than the last.

This file is for people. Agents load `SKILL.md`, which holds the instructions.

## Attribution

`grill-flow` is based on the `grilling` skill by Matt Pocock:

- Source: https://github.com/mattpocock/skills, file `skills/productivity/grilling/SKILL.md`
- Version read: commit `abeeaf95660ba9e8b7c753eb38f441ca707a8823`

It keeps his design tree and frontier idea, his question format, and some of his wording. It adds the three-question cap, question numbers that run across the whole interview, the research status block, and background research that starts with the first round.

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
