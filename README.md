# Haunted Repo

**Your repo is haunted. Let's fix that.**

Your code works. Do you know what it does?

Many people now build software by telling an AI what to write. The program runs, but nobody has read the code. This gap has a name, **comprehension debt**: the distance between the code a project contains and the code a person understands. The term comes from [Addy Osmani](https://addyosmani.com/blog/comprehension-debt).

Haunted Repo helps close that gap. It looks at a public GitHub repository and picks the key files you probably don't understand yet. These files are the **ghosts**. To **exorcise** a ghost, your own Kiro explains the file in plain words and asks you three questions about what it does. The ghost leaves when you really understand the file. The tool is made for beginners, for example first-year programming students who build projects by directing an AI.

## Links

- **Website:** https://devcaos.github.io/haunted-repo/ (nothing to install)
- **Website, simple view:** [plain text without the scene](https://devcaos.github.io/haunted-repo/?view=simple)
- **Demo video:** [watch it on YouTube](https://youtu.be/frjs4b9tGpM), under three minutes, with English subtitles
- **Devpost submission:** [Haunted Repo on Devpost](https://devpost.com/software/haunted-repo-zt15ka)
- **Hackathon:** [Kiroween](https://kiroween.devpost.com/), Costume Contest category
- **The Kiro Power:** see [Use the Kiro Power](#use-the-kiro-power) and the [`packages/power/`](packages/power/) folder

![The haunted house of the website: a stone gate with the form and the Bestiary on the left, and the house of lukeed/sirv with its ghosts in the attic and on the middle floor](docs/readme-house.jpg)

## Try the website

You don't need an account.

1. Open the [website](https://devcaos.github.io/haunted-repo/). It shows the five ghosts of the public repository [lukeed/sirv](https://github.com/lukeed/sirv) (MIT licence). They come from a report saved from a real run: four in the attic and one on the middle floor. The basement of this sample is empty.
2. Choose a floor and open a ghost. You see the file, its difficulty from 0 to 100 and one plain sentence that says why it is hard. The Bestiary shows the creature of each floor: the Wisp, the Lantern Wraith and the Chained Brute.
3. Press **Answer the phone** to exorcise a ghost. Three of the five ghosts can be played on the website: two in the attic and the one on the middle floor. You write an answer and compare it with a model answer. The other two stay locked under glass, because judging a free answer needs a real Tutor, and that is the Kiro Power. After the third exorcism the sun comes up, and the banner links to the Power.
4. Paste the URL of any public GitHub repository into the form and press **Find the ghosts**. The analysis runs in your browser. GitHub allows 60 requests per hour without an account. If it refuses, the page says so and shows the sample again.

The page makes no network call when it opens and saves nothing in your browser. The **Motion** button stops all animations, and the reduced-motion setting of your system is respected. The [simple view](https://devcaos.github.io/haunted-repo/?view=simple) shows the same content as plain text. The whole site must stay under a size budget of 512,000 bytes gzipped, and this is checked on every pull request.

## Use the Kiro Power

The Power is the real tool. It turns your own Kiro into the Tutor for any public GitHub repository. Your Kiro writes the explanations and the questions and judges your answers. The Power's engine decides each step and enforces the rules. Haunted Repo never calls a paid AI API and never asks for a token.

### Install

You need [Kiro IDE](https://kiro.dev) and **Node.js 24 or newer**.

1. In Kiro, open the **Powers** panel and choose **Add Custom Power**.
2. Choose **Import power from a repository URL**. In Kiro IDE versions before 1.4.236 this option is called **Import power from GitHub**.
3. Paste this URL and press **Install**: `https://github.com/devcaos/haunted-repo/tree/main/packages/power`
4. If the Haunted Repo tools don't appear, restart Kiro.

Another way is to clone this repository and use **Import power from a folder** with the `packages/power/` folder. Kiro copies the folder as it is and installs no dependencies. For that reason the server is a single bundled file committed to git: `packages/power/bundle/server.mjs`. See the [Kiro documentation on installing powers](https://kiro.dev/docs/powers/installation/) for more.

### Start your first exorcism

Write something like this in a Kiro chat:

> I want to exorcise the ghosts of https://github.com/lukeed/sirv

The `exorcise-ghosts` skill then guides the session:

1. It asks which public GitHub repository you want and whether you know Java, one question per message.
2. It lists the ghosts from easy to hard and suggests where to start.
3. It explains the file you choose, then asks three questions about what the code does, one at a time. "I don't know" is a valid answer. You get a simpler explanation and the same question again. If you say it a second time, you get a short model answer.
4. The ghost is exorcised when at least two of your three answers are good and the core question (the first one) is not wrong.

Kiro asks for your approval each time a Power tool is called. Your progress is saved for each repository, so you can come back later and continue.

### What is inside the Power

| File | What it does |
|---|---|
| `plugin.json` | The Power's manifest. |
| `mcp.json` | Starts the MCP server with `node`. |
| `bundle/server.mjs` | The MCP server, a single bundled file that talks over stdio and contains the exorcism engine. |
| `skills/exorcise-ghosts/SKILL.md` | Tells Kiro how to behave as the Tutor. |

The server offers six tools: `find_ghosts`, `continue_house`, `pick_ghost`, `send_event`, `judge_answer` and `house_status`. Each reply includes the current `step`, the events allowed next and the instructions for that step. This way the engine, not the chat, decides what happens next.

A judgement must end with exactly one line like `VERDICT: right`. A near miss such as `VERDICT: wrong.` is rejected with `INVALID_VERDICT`, and Kiro writes the judgement again without asking you the question again.

**Privacy.** The server talks only to `https://api.github.com`, without a token, and refuses any other address. It saves one JSON file per repository in the data folder that Kiro gives the Power. It writes nowhere else.

## How it works

The repository is a haunted house with three floors: the **attic** (easy), the **middle floor** and the **basement** (hard).

1. **Find the ghosts.** From the URL of a public GitHub repository, Haunted Repo picks up to five key source files in TypeScript, JavaScript, Java or Python. Each file is a ghost.
2. **Sort them from easy to hard.** A ghost gets a difficulty score from 0 to 100, a floor and one plain sentence that gives the reason. The score is computed by counting lines, decisions, nesting and imports. This step is ordinary deterministic code, with no AI, no account and no token.
3. **Exorcise them.** The Tutor explains the file in plain words, using an everyday comparison. Then it asks three questions about the behaviour of the code, never about a single line. The first one is the core question.

The haunted-house theme has a purpose. The floors tell a beginner where to start. Each floor has its own creature in the Bestiary. The ringing phone is the call to action. The candles in the exorcism room stand for the three questions. A ghost leaves only when you understand it, and then its window gets a lit candle.

| Part | Folder | Status |
|---|---|---|
| Ghost detection | `packages/core/src/ghost-detection/` | Done. Runs in the browser and in the Power. |
| Exorcism engine | `packages/core/src/exorcism/` | Done. Pure TypeScript, shared by the website and the Power. |
| Kiro Power | `packages/power/` | Done. Installed from GitHub and tested live in Kiro. The test notes, in Spanish, are in [docs/spike-power-e2e.md](docs/spike-power-e2e.md). |
| Website | `packages/web/` | Done. Haunted house scene, live form, recorded exorcism of three lukeed/sirv ghosts, simple text view, phone and desktop layouts. |

## Run it locally

You need **Node.js 24 or newer**. From the repository root:

```sh
npm install
npm run check
```

`npm run check` runs the linter, the format check, the build, the size budget of the website and all the tests (more than 1,100). It needs no network and no secrets. All commands also work in Windows PowerShell.

To open the website on your computer:

```sh
npm run build -w @haunted-repo/core
npm run dev -w @haunted-repo/web
```

Then open the address that Vite prints, which ends in `/haunted-repo/`. You need the first command once on a fresh clone, because the website imports the built engine from `packages/core/dist/`.

Other scripts:

- `npm run test:live` calls the real GitHub API on lukeed/sirv, without a token. You run it by hand. It is not part of `npm run check`.
- `npm run shots` takes screenshots of the website with Playwright.
- `npm run sample:make` rebuilds the lukeed/sirv sample from a real run.

## Project structure

```text
packages/core/    ghost detection and the exorcism engine (@haunted-repo/core)
packages/power/   the Kiro Power: manifest, MCP server, skill (@haunted-repo/power)
packages/web/     the website: Vite + TypeScript, no framework, static files on GitHub Pages
.kiro/specs/      one spec per feature: requirements, design, tasks
.kiro/steering/   the rules Kiro follows
.kiro/hooks/      the hook that runs npm run check after each spec task
.kiro/agents/     a read-only reviewer agent
docs/             decisions, frictions, Kiro usage log, spikes and test notes
```

## How it was built with Kiro

This README was written by Kiro.

Kiro wrote the code of this repository. It made every commit and opened every pull request, more than 90 in total. The only other commits are the first one that GitHub created with the repository and the merge commits that the project director made when he approved each pull request. The director is a first-year student who can't review TypeScript yet, so the project was set up to check itself:

- **Specs** in [`.kiro/specs/`](.kiro/specs/). There are seven features: `project-skeleton`, `ghost-detection`, `exorcism`, `pages-deploy`, `web-demo`, `kiro-power` and `scenic-web`. Each one had approved requirements, design and tasks before any code, and each task ended in its own commit.
- **Steering** in [`.kiro/steering/`](.kiro/steering/). Eight files with three inclusion modes: always for `working-rules`, `git-workflow`, `testing`, `product` and `tech`; manual for `#next-task` and `#close-task`, which run the task cycle; and file match for `visual-changes`, which loads only when Kiro touches the website's view.
- **Hook**: [`.kiro/hooks/test-after-task.json`](.kiro/hooks/test-after-task.json) is a `PostTaskExec` command hook. It runs `npm run check` after every spec task.
- **Property-based tests** with fast-check for rules that must always hold. Two deliberate mutation checks of the Power's properties are saved in [`docs/mutation/`](docs/mutation/).
- **Power and MCP.** The product itself is a Kiro Power with an MCP server.
- **Reviewer agent**: [`.kiro/agents/reviewer.md`](.kiro/agents/reviewer.md) is a read-only reviewer. It can only run `git diff`, `git log`, `git show` and `git status`.
- **CI** in [`.github/workflows/`](.github/workflows/). Every pull request runs `npm run check` and checks that the committed Power bundle is up to date. A push to `main` deploys the website to GitHub Pages.

The raw notes are in [docs/kiro-usage-log.md](docs/kiro-usage-log.md). What went wrong is in [docs/frictions.md](docs/frictions.md), and the decisions are in [docs/decisiones.md](docs/decisiones.md). Both are in Spanish.

## Built with AI, declared

Every change reached this repository through Kiro, which ran the tests before each pull request was opened. Other AI tools helped outside the repository. All of them are declared here, in the asset manifest `packages/web/src/view/assets/manifest.ts` and in the Devpost submission:

- **Claude (Anthropic)** helped plan the project, reviewed specs and pull requests in read-only mode, and drafted texts. It drafted the earlier version of this README and other texts, and this version was written by Kiro. For many visual fixes, Claude built and measured a prototype outside the repository. The instructions given to Kiro contained the exact CSS, SVG or code of that prototype, and Kiro applied it, ran the tests and opened the pull request. Claude never committed to the repository.
- **House and exorcism room.** `house-scene.svg` and `room-scene.svg` were drafted with Claude, then Kiro integrated and animated them. The house file keeps its C2PA provenance block.
- **Stone gate.** The gargoyle, the lantern and the pumpkin (`panel-gargoyle.svg`, `panel-lantern.svg` and `panel-pumpkin.svg`) were drawn with ChatGPT (OpenAI) and vectorised with Claude. The stone frame, `panel-frame.svg`, was drawn with Claude after a ChatGPT concept.
- **Gargoyle's eyes.** They are drawn by hand in code in `packages/web/src/view/scenic/art/gate.ts`, from an idea taken from an image made with Gemini (Google).
- **Ghosts, padlock, cloche and candle.** They were ported into code from a reference sheet drafted with Claude.
- **Browser tab icon.** `packages/web/public/favicon.svg`, a small hooded ghost, was drawn with Claude.

Kiro integrated all of these, connected them to the app and animated everything drawn on top: ghosts, rain, fog, candles, lightning and the dawn.

## Credits and licences

- **Haunted Repo** is under the [MIT](LICENSE) licence, © 2026 Luis Miguel Castel. The illustration files listed above have the same licence.
- **Demo data.** The website shows code from [lukeed/sirv](https://github.com/lukeed/sirv) by Luke Edwards, MIT licence. Its notice appears on the page and is served as [`sirv-license.txt`](packages/web/public/sirv-license.txt). The file is `packages/web/public/sirv-license.txt`.
- **Fonts.** Creepster and IM Fell English, under the SIL Open Font License 1.1, served from the site. See [the font credits](packages/web/public/fonts/CREDITS.txt), which are in `packages/web/public/fonts/CREDITS.txt`.
- **Comprehension debt.** The term and its definition come from [Addy Osmani](https://addyosmani.com/blog/comprehension-debt).

Built for [Kiroween 2026](https://kiroween.devpost.com/). See also [the Devpost submission](https://devpost.com/software/haunted-repo-zt15ka).
