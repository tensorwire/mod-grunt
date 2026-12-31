# Grunt for ai

A port of [Caveman](https://github.com/JuliusBrussee/caveman) by Julius Brussee, under the Apache License 2.0.

Grunt makes ai answer short. The answer comes first, the filler goes, and commands, paths, numbers and errors stay exact.
It also brings six skills for careful engineering work.

This is a skill set: eleven texts that ai reads when you ask for them. It holds no program, and it sends nothing anywhere
by itself. What ai reads goes to the model that your chat runs on.

## Install

You need ai 1.0.3 or later. Tested with ai 1.0.3 on Linux. In a terminal:

```
ai library install kind=skill id=grunt version=1.0.0 confirm=grunt@1.0.0
```

ai checks the signature of the package before it installs it. To see what is listed first, run
`ai library browse kind=skill`.

In Tesseract: open **Library**, then **Skills**. Press **Browse skills**, or **Show the listed skills** if you have some
already. Type `grunt@1.0.0` in the field of the entry and press **Install**.

You can also install the file from the releases of this repository. This way skips the check of the signature, and ai says
so. ai shows what is in the file and asks you to type `grunt@1.0.0 unsigned`:

```
ai skill import -from https://github.com/tensorwire/mod-grunt/releases/download/v1.0.0/grunt-1.0.0.tar
```

## Use it

Start a new chat after the install, because a chat reads the skills when it starts. In the chat, type:

```
/skill grunt
```

The short voice stays on until you say "stop grunt". `/skill grunt ultra` is shorter still. `/skill grunt wenyan` answers
in Classical Chinese.

| Skill | What it does |
|---|---|
| `grunt` | The short voice, with the levels full, ultra and wenyan. |
| `grunt-commit` | Writes a short commit message for you to paste. |
| `grunt-review` | Reviews a change, one line for each finding. |
| `grunt-explore` | Finds where something is in your code. It answers with files and lines only. |
| `grunt-help` | A short card of the levels and skills. |
| `investigate-first` | Finds the cause of a fault before it changes code. |
| `lean-build` | Builds a feature without extra parts. |
| `migration` | Plans a change of data or format that can be undone. |
| `safe-refactor` | Reorders code and keeps its behavior. |
| `surgical-patch` | Fixes a bug with the smallest change. |
| `verify-and-stop` | Checks finished work and adds nothing. |

## Remove

```
ai library remove kind=skill name=grunt
```

In Tesseract: **Library**, **Skills**, then **Remove** beside the name. Press **Remove** again to confirm.

## Credit and licence

This is a port of [Caveman](https://github.com/JuliusBrussee/caveman) by Julius Brussee. The skills are the author's work,
under the Apache License 2.0 in [LICENSE](LICENSE). Parts that were under the MIT licence before Caveman 3.0.0 keep it, in
[LICENSE-MIT](LICENSE-MIT). [NOTICE](NOTICE) holds the credits. "Caveman" is a trademark of Julius Brussee. Tensorwire is
not affiliated with the author, and this port is not an official Caveman product.

What the port changes:

- It starts from upstream commit `41d4d9afb04a62a4ced3285326998b44895493b1` (version 5.1.0) and takes eleven skills. The
  hooks, the engine, the proxy, the subagents and the cloud features stay upstream.
- Three voices of Caveman become the levels full, ultra and wenyan of one skill, `grunt`.
- The skills name ai's own commands. The upstream skill that shortens a file is left out, because it replaces the file.

## Make the package yourself

Run this in a clone of this repository, on Linux or a Mac. It writes `grunt-1.0.0.tar` with the same bytes as the release:

```
git checkout v1.0.0
ai skill bundle -dir . -name grunt -version 1.0.0 -source github.com/tensorwire/mod-grunt@$(git rev-parse HEAD) -licence Apache-2.0 -out "$PWD/grunt-1.0.0.tar"
```
