# Installing skills

A guide for copying skills from this repo to where a harness can find them. Hand it to an agent, or follow it by hand. There is no install script: the job is a folder copy and a link, and the right moves depend on what is already on the machine.

## 1. Choose the level

- **Per repo**: the skills are committed in the project and travel with it to fresh clones, other machines, and cloud sessions. Use it for skills that serve one project, and for projects other people or cloud agents work in.
- **User level**: every project on the machine sees the skills, and nothing is added to the projects. Use it for skills you want everywhere on that machine.

Avoid installing the same skill at both levels on one machine; the copies drift apart and it is unclear which one loads.

## 2. Look before writing

- List the target skills folder and the harness's skills folder. Note which are real folders and which are links.
- If a skill of the same name is already there, compare it with this repo's copy (step 4) before replacing it. It may hold local edits worth keeping; ask the user.
- List the installed skills this repo does not have. Some are from an older version of this repo, which its git history shows, and some come from elsewhere. Say which you would remove and why, and remove only the ones the user confirms.
- Never replace a folder or link you did not expect to find.

## 3. Copy and link

Copy each chosen `skills/<name>/` folder whole into the shared skills folder, leaving out `__pycache__`. Replace an old copy completely rather than merging into it, so deleted files do not linger.

- **Per repo**: the shared folder is `<project>/.agents/skills/`. If `<project>/.claude/skills` does not exist, link it to `../.agents/skills` so Claude Code sees the same folder. If it exists as a real folder, link each skill into it instead. Commit the result in the project.
- **User level**: the shared folder is `~/.agents/skills/`. Link each skill into the harness's own user skills folder, such as `~/.claude/skills/<name> -> ../../.agents/skills/<name>` for Claude Code. Link per skill, because that folder usually holds other skills.

Harnesses load skills at startup, so restart the session and check that the skills are listed.

If the copies will be shared beyond your own machines, such as in a team or public repo, put this repo's `ATTRIBUTION.md` beside them; the MIT license asks that its notice go with copies.

## 4. Check for drift

Installed copies do not update themselves. To find stale ones, compare each installed folder with this repo's:

```sh
diff -rq -x __pycache__ skills/<name> <installed-skills-folder>/<name>
```

No output means the copy is current. To update, repeat step 3 for that skill.

## Without a local checkout

`npx skills add warrenwhipple/skills --skill <name>` installs from GitHub. It runs `skills`, a third-party npm tool; the folder copy in step 3 avoids it.
