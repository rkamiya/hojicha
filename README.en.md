# hojicha 🍵
A design review skill that sniffs out design choices likely to spark future fires, before they ignite.
It asks not *"is this diff correct?"* but *"is there a better way to build this?"*

English | [日本語](README.md)

Hojicha is roasted green tea, and roasting gives off a toasty smell.
hojicha sniffs out the whiff of something that could catch fire later, before your project actually goes up in flames.

The review is done by several **roasters**. A roaster is a craftsman who roasts the tea leaves, and who also roasts your code.
Each roaster holds one extreme obsession and works in its own context. Without seeing each other's proposals, each one suggests up to two alternatives to the diff.
hojicha gives every proposal a recommendation level and writes them all to a Markdown file. It never changes your source code.

## Roasters

| Roaster | Obsession |
| --- | --- |
| `hierarchist` | Dependency direction: inner layers must know nothing about outer ones |
| `separatist` | Separation of concerns and loose coupling |
| `extensionist` | Future extensibility: how far will the next change ripple? |
| `conformist` | Consistency with similar classes in the same package, in structure and in style |

Every proposal states the target, how it is built now, the alternative, what improves, **what is lost**, and whether it should go in **now or later**.

## Install

Install from the GitHub URL with the [skills](https://github.com/vercel-labs/skills) CLI (requires Node.js):

```
# into the current project
npx skills add https://github.com/rkamiya/hojicha --skill hojicha

# for every project
npx skills add https://github.com/rkamiya/hojicha --skill hojicha -g
```

To install by hand, copy the whole `skills/hojicha/` folder into your project's `.claude/skills/` (or `~/.claude/skills/` for every project). The roasters live inside that folder.

## Usage

```
/hojicha                                       # all roasters, diff against origin/develop
/hojicha origin/main                           # diff against another branch
/hojicha --roasters separatist                 # run only one roaster
/hojicha --roasters hierarchist,conformist     # run a chosen few
```

Run `git fetch` first if you want to compare against the latest remote branch.

## Output

Results are written to `review/hojicha/<YYYY-MM-DD>-<branch>.md`, with:

- the roasters that ran
- a table of proposals with their recommendation levels
- places where several roasters independently pointed at the same code (a strong signal)
- each roaster's full proposals, folded in `<details>`

| Level | Meaning |
| --- | --- |
| 推奨 (Recommended) | Worth doing now |
| 一部推奨 (Partly recommended) | Part of the proposal is worth doing now |
| 将来検討 (Consider later) | Not now, but worth revisiting on a future change |
| 非推奨 (Not recommended) | Better left as is |

The default is *not recommended*. A proposal is recommended only when it gains more than it loses.

The prompts are written in Japanese, so reports come out in Japanese.

## Adding a roaster

Add a Markdown file to `skills/hojicha/roasters/`. hojicha runs every file in that folder as a roaster, so no change to the skill is needed. The file name (without `.md`) is the roaster's name, which `--roasters` also uses. Copy an existing roaster and keep the same proposal format.

## License

[MIT](LICENSE)
