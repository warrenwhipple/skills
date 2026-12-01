# skills

Personal agent skills with one canonical copy per skill under `skills/`.

Most of them form the flow stack: `flow-run` and the skills it calls, which carry one piece of coding work from a request to an open pull request. The skills are young and lightly tested in real runs. Running work in separate worker agents leans on the Orca app and its `orchestration` and `orca-cli` skills, which are not included here.

## Install

Install skills per project repo or at the user level. [docs/installing-skills.md](docs/installing-skills.md) is a short guide to hand to an agent or follow by hand.

From GitHub, without a local checkout, using the third-party `skills` npm tool (copying the folders by hand, as the guide describes, avoids it):

```sh
npx skills add warrenwhipple/skills --skill yt-md
```

## Tailor your installed copy

Skills here avoid assuming your issue tracker, labels, or project layout. They use what is clear from context or your instructions, and ask otherwise. After installing a skill, consider editing that copy to name your tracker, labels, and conventions so it stops asking. For the engineering skills, [docs/engineering-stack-setup.md](docs/engineering-stack-setup.md) walks through that setup.

See [AGENTS.md](AGENTS.md) for the skill inventory and repository conventions, and [ATTRIBUTION.md](ATTRIBUTION.md) for skills adapted from other people's work.
