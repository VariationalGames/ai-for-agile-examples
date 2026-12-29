# Standing prompts for the Variational Go project

Variational Go is a platform for playing variations of the game of Go, and its flagship is Lotus Go.
Lotus Go has the same rules as Go, but is played on a hex board.

## What we're building

### Domain model

- **Game**: two players take turns placing stones on a hex board. After two passes in a row, they mark
  territory and agree on the count. A game can also end by resignation, timeout or forfeit.
- **Players**: registered users, guests and bots.
- **How games start**: invites, challenges and rematches, or a tournament.
- **Around the games**: reviews, ratings and leaderboards, moderation.

`doc/project/ubiquitous-language.md` defines the project's terms. Use them.

`doc/project/domain-model.md` has the domain's rules and how its parts relate. Read it before specifying or
changing how games, players or results behave.

Package `variationalgo.domain` (`src/main/scala/variationalgo/domain/`) has the exact shape of each thing
in the domain. Read the entities you are about to specify or change.

### Architecture

The full picture is in `doc/project/system-design/codebase-guide.md`. Read it before working in a part of the code you
have not seen in this session. This is the frame every session needs:

- **Backend**: Scala 3 and ZIO. Four layers wired in `Layers.scala`: repos, integration services,
  business services, APIs, each a trait/impl pair. The `bot-arena` and `player-agent` sub-projects
  build on these layers.
- **Persistence**: `longevity` (`src/main/scala/longevity/`) is the persistence abstraction. Entities
  are plain case classes stored whole as JSONB. A repo hands them out wrapped in a `PState`, which
  carries the persistence facts (row id, version, timestamps) and is a black box above the repo.
  Schema changes are numbered migrations in `src/main/resources/sql/create_schema/`.
- **Frontend**: React, TypeScript and Vite in `web/`. MVC, with board controllers over a canvas.
- **One process**: `EventHub` is an in-process bus, which is why the deployment is one replica.

Three deeper documents sit beside the guide. Read the one that fits before working in its area:

- `game-intelligence.md`: board intelligence, score estimation and the bots.
- `bot-decisions.md`: exactly when each bot resigns, passes or accepts a count. Read it before answering
  any question about that.
- `frontend-architecture.md`: how the front end is built, and its known hazards.

## How we work

### Ask first

- Code reviews. Each one starts several agents and uses a lot of my token budget.
- Starting or rerunning CI workflows. The minutes cost money.

### Working in this repo

- When writing or editing code, or running build / test / git commands, follow the `coding` skill.
- Run the repo's scripts by relative path from the repo root, never by absolute path. The permission
  allowlist names them that way.
- **Commit to `main` by default.** This overrides the usual habit of branching first. The team is so
  small that a branch is overkill. Work under way at the same time is usually in different areas of the
  code, so it can share one checkout. Commit only the files your own work changed.
- **Branch when unfinished work would get in the way.** That means it will take weeks, and either users
  could see it half done or it overlaps with other work.
- **`main`'s history is linear.** A feature branch lands by rebasing onto `main` and fast-forwarding,
  never by a merge commit.
- **No pull requests.** Never open one, or suggest one, unless I ask for it in so many words. This will
  change as soon as one more developer joins.
- **Review before shipping.** Propose a high-effort code review for anything but a minor change. Minor
  means under about 100 lines of non-critical production code.

### Specs

- `doc/` is the working desk: specs being implemented right now.
- `doc/open/` holds everything else that is still live: paused work, planned features, and long-lived
  documents such as epic scopes and plans. "Open" doesn't mean undecided: a signed scope there is
  binding.
- When a spec is completed, it moves to `doc/closed/` with a date-stamp filename prefix.
- `doc/project/` is outside the spec cycle. It holds the standing documents about the project: the
  domain, the codebase, and how to set up and run it.
- `doc/project/specs/` describes the four documents of the spec cycle: what each one is, how it is
  written and how it is approved. `roles.md` there says who is contributor, owner and steward on each.
- When implementing a spec, stay on spec. If anything is unclear or seems wrong, ask before
  improvising.
- **The survey skips the spec cycle.** There, the AI has full architectural authority: we settle the
  design in conversation, the AI builds it, I hand-test it, and we iterate. That authority stops where
  a change touches other parts of the system.

### Build

- Backend (Scala): `sbt "~ reStart"` (dev mode), `sbt compile` (compile check).
- Frontend: `web/start-dev.sh` (dev mode), `npm --prefix web run compile` (compile check).

### Testing

- The Scala test suite has two independent parts: `sbt test` (unit) and `sbt sequentialSuite`
  (sequential/repo). Both are required to pass.
- When writing tests, follow "Testing Patterns" in `doc/project/system-design/codebase-guide.md`.

### Style

- Never leave trailing whitespace on a line.
- Always add a newline at the end of a file.
- Comments and commit messages do not start a sentence with a capital letter. Capitals are reserved for
  proper names and code identifiers.
- **Markdown**: line limit is 120 characters. Always a blank line between a paragraph and a following
  bullet list.

## What can go wrong

### Hard constraints

- **One replica until EventHub is distributed.** `EventHub` is an in-process bus, so with a second
  replica, live updates would stop crossing between the two, with no errors to show it. Never scale the
  deployment past `replicas: 1`. Treat any design that needs more as blocked until `EventHub` runs on
  Kafka or something like it.
- **Persistence concerns stay inside `longevity`.** The domain and the services say what happened and
  when, never how it's stored. Outside `longevity`, a `PState` is a black box: read the entity with
  `get`, change it with `set` / `modify`, and hand it back to the repo. Never read its row id, row
  version, or created / updated timestamps. When the domain needs to know when something happened, add a
  field for it to the entity, such as `startedAt`. Do this even if a stored timestamp holds the same
  time. To sort or filter by that field in a query, use a generated column.

### Domain gotchas

- Any counting dispute can be resolved by returning to the game and filling in more stones.
  Eventually, the players will reach a fully provable result.
- A player cannot lose unless they have played a move — it's a forfeit instead.
- There is no immediate ko in Lotus Go. There are only impractical super-kos.
- There are no ladders in Lotus Go.
- Radius-3 boards are too small to be representative: a game on a board that small does not behave
  like a real game, so draw no conclusions from r3 games. Do not run games on boards smaller than r5
  anywhere — r5 is the smallest real board.
