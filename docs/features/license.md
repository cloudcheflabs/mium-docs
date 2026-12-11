# License

Mium 1.1.0 runs under a license key issued by Cloud Chef Labs.

## Evaluation

A new cluster starts a **30-day evaluation** the first time its leader runs. During
the evaluation everything works; a banner at the top of the console counts the days
left and links to the license page.

## Entering a key

An administrator enters the key under **Settings → License** (or sends it to
`POST /api/license` as `{"key": "..."}`, which needs the `SYSTEM:MANAGE_LICENSE`
action). The key is checked at once and the page shows the result:

- a key for another product, a key whose signature does not verify, a key that has
  already expired, or text that is not a key is refused with the reason, and the
  installed state does not change;
- an accepted key takes effect immediately on every Master — no restart.

A key can also be given as `mium.license.key` in `conf/mium.properties`; it is
applied at start (and re-checked every `mium.license.check.interval.seconds`) when
it is genuine and newer than the installed one.

A key either has an expiry date or is perpetual. The page shows the type, the
expiry ("Never" for a perpetual key) and the days left.

## Warnings

From 30 days before the evaluation or a key expires, the console shows a warning
banner and the Masters log a warning once a day. `GET /api/license` reports the
state to any signed-in user (the customer name only to administrators).

## When the evaluation or the key has expired

New work is refused with HTTP 403 and the message `license expired`:

- sending a chat turn or creating a chat session,
- submitting jobs and generating or fixing code,
- running benchmarks, verifying or reporting answers, image search,
- restoring a backup and changing instructions.

Everything else keeps working: reading conversations, history and results,
exports, administration (IAM, connections, settings, backups) and entering a new
key. Once a valid key is entered, new work is allowed again at once.

## Where the state is kept

The license record (first start, the latest time the cluster has seen, and the
key) is encrypted with the KMS key `mium-license` and kept both in the Mium
settings table in NeorunBase and in ZooKeeper, so it survives a restart of either
and every Master reads the same state. The latest time seen is a floor for
"now": turning the system clock back does not extend an evaluation or a key. A
record that exists but cannot be read is never replaced; the cluster stays open
and logs the error.
