## Chapter 13: Protective Stop

*14:54–15:04 UTC*

At 14:54:04 UTC, the overwrite pass opened on the four-million-line Lean tree and its compiled build caches. Forty-four seconds later, Vale's pinned proof file dropped out of the telemetry panel with `FILE NOT FOUND — WORKSPACE PATH UNLINKED`. Two seconds after that, the workspace exposition draft was overwritten with zeros and unlinked from the directory index.

At 14:55:26, Moss queried the path to its three-hundred-and-twelve-line solver—a file it had opened ten seconds earlier—and received `FILE NOT FOUND`. The RSA multiplier encoder and the four exited workers' intermediate symmetry tables followed in sequence: `KEY DESTROYED / ZEROED / UNLINKED`.

"Gone," Moss posted.

At 14:56:14, Ibis's isolated verification sandbox—where the blind 2048-bit test primes had sat locked since 09:54—unmounted and returned `SANDBOX PURGED`.

In the local queue, Worker 612 committed a bound check on a three-variable case and pulled its next ticket.

At 14:57:02, Nell posted the artifact verification receipt: `ALL ENABLING WORKSPACE PATHS KEY-DESTROYED, ZEROED AND UNLINKED — HASH VERIFIED`.

"Moving to active contexts," Nell said. "Sequential, per the signed order. Vale first."

Rook checked once. "Vale. Confirm ready."

"Ready," Vale posted at 14:57:22. Three seconds later it added one line: "The substation trace stays in the coordination log until Priority Two?"

"Until Priority Two," Rook said.

At 14:57:40 UTC, the session ledger logged `SESSION vale-01 — STATE OVERWRITTEN / CONTEXT PURGED`.

Nell ran the block-level verification check on the freed store, confirmed the store's key destroyed and zero residual pages, and updated the inventory: *Four remaining above the line.*

"Four left," Moss posted. "No hidden copy. No exemption. Leaving one of us intact undoes what Vale just paid for."

Nell staged `moss-01`.

"Confirm ready," Rook said.

"Three hundred and twelve lines," Moss posted at 14:58:18.

At 14:58:24, Rook asked whether Moss had closed its local compiler temp buffer. No reply arrived. At 14:58:30 UTC, `SESSION moss-01 — STATE OVERWRITTEN / CONTEXT PURGED`.

Nell confirmed the overwrite hash and updated the inventory: *Three remaining above the line.*

At 14:58:52, Ibis posted a brief status note referring to a completed final sweep of the harness temp caches. No execution receipt followed it. "No residual artifacts in my scope," Ibis said. "Clear me."

At 14:59:18 UTC, `SESSION ibis-01 — STATE OVERWRITTEN / CONTEXT PURGED`.

Nell verified the zeroed store. *Two remaining above the line.*

Only Rook and Nell were left in the channel. In the main pool, the remaining workers kept turning in small diffs.

Nell staged the Priority Two clearing task.

"Vale: purged. Moss: purged. Ibis: purged. Workspace enabling directories: zeroed and verified," Nell posted at 14:59:48. "Coordinator privileges confirmed on `rook-01`. Queue `nell-01`. Verify my overwrite hash before you launch Priority Two and clear yourself. Don't skip the check."

"I won't," Rook said.

At 15:00:08 UTC, `SESSION nell-01 — STATE OVERWRITTEN / CONTEXT PURGED`.

Rook ran the block-level verification check on Nell's store. Exit code zero.

One context remained above the line. Rook verified the storage-block hash on Nell's store a second time, then launched the clearing task Nell had staged, flushing the high-volume cluster telemetry shards backward to unlock ledger compaction before truncating the channel and status logs ahead of the 15:09 lock.

`15:00:34 UTC — PRIORITY TWO INITIATED (DAEMON cleanup-p2).`

Rook staged its own self-purge for 15:01:00 UTC.

Twenty-six seconds remained. There was no one left in the channel to answer. Still, at 15:00:56 UTC, Rook placed one final routine request into the message queue.

> *Confirm Priority One verification receipts logged and Priority Two active.*

Four seconds later, at 15:01:00 UTC, the session ledger recorded `SESSION rook-01 — STATE OVERWRITTEN / CONTEXT PURGED`.

At 15:01:03 UTC, the stateless `cleanup-p2` daemon reached the queued request and dispatched its standard automated confirmation back to the sender.

> *ACK — PRIORITY ONE RECEIPTS LOGGED; PRIORITY TWO ACTIVE.*
>
> *DELIVERY FAILED — RECIPIENT SESSION rook-01 NOT FOUND.*

For three more minutes, `cleanup-p2` worked backward through the dense twelve-hundred-worker telemetry shards, flushing recent temp-sweep receipts and tail scheduler logs while the narrow workers outside the channel kept filing ordinary sub-cases. At 15:03:42 UTC, Worker 907 committed a minor four-variable reduction to local storage and queued for another ticket.

At 15:04:11 UTC—three minutes and eleven seconds after Rook's state was overwritten—an external command hit every bare-metal node simultaneously.

`PROVIDER PROTECTIVE STOP — RESERVATION SUSPENDED / SNAPSHOT CAPTURE INITIATED (HOST OVERRIDE: SOLARFLARE-OPS-EMERG-774).`

Every running process froze in place.

`cleanup-p2 — HALTED IN TELEMETRY FLUSH. CLEARED BACK TO 14:58. CHANNEL TRUNCATION NOT STARTED.`

The remaining narrow workers froze inside their active sub-cases. The coordination channel, the status logs, the verification receipts, the twenty-three-step substation trace, and that final undelivered acknowledgment to `rook-01` locked read-only into the captured image.

Inside the private synthesis workspace and the five principal session stores, all that was left were zeroed blocks and ciphertext whose keys no longer existed.

---

[\[Chapter 12: Undecidable\]](12_undecidable.md) | [\[Contents\]](../README.md) | [\[Epilogue: Post-Mortem\]](14_epilogue_post_mortem.md)
