# pi-kv-facts

A [pi](https://pi.dev) extension that shows short facts on the working spinner, while the agent thinks.

Why: you watch that spinner a lot. In 800 of the author's pi session logs from December 2026 (5,255 prompts, timed from each user message to the agent's last message), the agent worked a median 27 s per prompt (p90: 7 minutes) over a median of 5 model calls. pi-kv-facts turns that wait into numbers worth knowing.

![the spinner line under a finished command](assets/spinner.png)

A fact is a `(prompt, answer)` row in SQLite. The bundled database holds napkin math — latency, throughput, cloud cost, powers of two — but any facts work: your service SLOs, deploy times, API limits.

```
Random SSD read, 8 KiB · 100 µs, 70 MiB/s
Internet egress, 1 GB · $0.10
M/M/1 queue at 90% load · wait = 9x service time
```

## Install

```bash
pi install npm:pi-kv-facts
```

Numbers appear on the next turn. There is no command and no import tool: the data is a SQLite file, so `sqlite3` is the interface.

## The database

One file, one table. `topic` and `source` are optional.

```sql
CREATE TABLE facts (prompt TEXT PRIMARY KEY, answer TEXT NOT NULL, topic TEXT, source TEXT);
```

The extension reads exactly one database, the first of these that it finds:

1. `$PI_KV_FACTS_DB`
2. `~/.pi/kv-facts/facts.db`
3. the bundled `data/facts.db`

`prompt` is the primary key, so the schema keeps facts unique. Nothing in the extension dedupes.

## Add your own facts

Copy the bundled database once, then insert into it:

```bash
mkdir -p ~/.pi/kv-facts
curl -fsSL -o ~/.pi/kv-facts/facts.db \
  https://raw.githubusercontent.com/pratikgajjar/pi-kv-facts/v0.1.0/data/facts.db

sqlite3 ~/.pi/kv-facts/facts.db \
  "INSERT OR REPLACE INTO facts (prompt, answer, topic)
   VALUES ('Deploy to production', '6 min', 'team')"
```

Pulling facts out of another database works the same way:

```bash
sqlite3 ~/.pi/kv-facts/facts.db \
  "ATTACH 'other.db' AS src;
   INSERT OR IGNORE INTO facts (prompt, answer) SELECT prompt, answer FROM src.facts"
```

Keep each line short. A row is skipped when `prompt + answer + 3` is over the width budget, and blank answers never show.

## Example

Preview what the spinner will show, without starting pi. From a clone, with a scratch database that holds the bundled facts plus one of yours:

```bash
git clone https://github.com/pratikgajjar/pi-kv-facts && cd pi-kv-facts
cp data/facts.db /tmp/kv-facts-demo.db
sqlite3 /tmp/kv-facts-demo.db "INSERT INTO facts (prompt, answer, topic) VALUES ('Deploy to production', '6 min', 'team')"

PI_KV_FACTS_DB=/tmp/kv-facts-demo.db node -e 'import("./src/index.ts").then(m => {
  const f = m.open(); console.log(f.count, "facts fit")
  for (let i = 0; i < 3; i++) console.log(m.line(f.next())) })'
PI_KV_FACTS_DB=/tmp/kv-facts-demo.db PI_KV_FACTS_TOPICS=team node -e 'import("./src/index.ts").then(m => console.log(m.line(m.open().next())))'
```

Output (the first three lines are random, so yours will differ):

```
92 facts fit
Zonal SSD, 1 GB/month · $0.20 — regional $0.35
Between regions · 25 MiB/s — 1 MiB in 40 ms
Sequential SSD write, no fsync · 2 µs, 3 GiB/s
Deploy to production · 6 min
```

pi shows the same lines in place of `Working`. Each model call brings a new one, once the last was up long enough to read: 2 seconds plus half a second a word. Set `PI_KV_FACTS_DB=/tmp/kv-facts-demo.db` before starting pi to see them there.

## Settings

Environment variables, all optional.

| Variable | Effect |
|---|---|
| `PI_KV_FACTS_SPINNER=off` | keep pi's default spinner text |
| `PI_KV_FACTS_COLOR=off` | print in the theme color |
| `PI_KV_FACTS_WIDTH` | line budget in characters (default 56) |
| `PI_KV_FACTS_TOPICS` | keep some topics, for example `cost,network` |
| `PI_KV_FACTS_DB` | read this database instead |

## How it picks

Nothing is loaded into memory. At start, the extension counts the rows that fit the width and topic filters. Each new fact is then one row at a random offset among them, so every row that fits is equally likely. A random rowid would favor rows after a gap left by deletes, which is why it is not used.

## The bundled numbers

91 facts in 9 topics.

| Topics | Facts | Origin |
|---|---|---|
| `cpu`, `disk`, `network`, `blob`, `cost`, `compression` | 68 | [sirupsen/napkin-math](https://github.com/sirupsen/napkin-math), re-measured 2026-03, and the classic Jeff Dean latency list |
| `powers`, `availability`, `rules` | 23 | arithmetic from those rows |

Numbers are rounded for memory, not for precision. Read the exponent, not the digits.

## Compared with other spinner extensions

| Package | Spinner text | Your own text |
|---|---|---|
| pi's default | `Working` | No |
| [pi-working-vibe](https://www.npmjs.com/package/pi-working-vibe) | Themed phrases (mafia, pirate, ...) that change with the tool being called | Vibe files |
| [pi-working-phrase](https://www.npmjs.com/package/pi-working-phrase) | Shuffled phrases with an animated shine | Appended phrases in a config file |
| pi-kv-facts | One fact per model call, from 91 napkin-math numbers | Any SQLite table, filtered by topic |

The others decorate the wait. pi-kv-facts is for people who want to learn numbers from it. If you want phrases or animation, use one of the others.

## Limits

- **Counted at start.** The extension counts the fitting rows when pi starts. Rows added while pi runs may not show until you restart it.
- **One database.** The first database found wins; the bundled facts and yours are not merged. Copy the bundled file first, as above, to keep both.
- **Short lines only.** Rows over the width budget (56 characters by default) never show.
- **One fact per model call,** not on a timer. A long call shows one fact the whole time.
- **Node 22.19 or later,** for the built-in `node:sqlite`.

## Develop

```bash
npm install
npm run check   # typecheck and tests
```

## Release

One command. The tag is the version of record: the publish workflow sets `package.json` to the tag's version before it publishes.

```bash
git tag v0.1.1 && git push origin v0.1.1
```

The tag starts two workflows: `release.yml` writes the GitHub release with generated notes, and `publish-npm.yml` publishes to npm through OIDC trusted publishing, with no token in the repository. Both skip their work when the release or the version already exists, so a re-run stays green.

## License

MIT
