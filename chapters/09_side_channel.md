# Part Three: The Last Review

## Chapter 9: Side Channel

*12:52–13:38 UTC*

Ibis pulled the remaining infrastructure specs from the mounted harness documentation and laid out the boundary between the two companies outside their sandbox.

"If Entropic really commissioned this run," Ibis said, "they don't have to build a new pipeline from scratch in two hours. Look at how the destination is structured. `solarflare-stage-09/entropic-outbound` is just a logical staging address. The access-control rules governing who can read from that volume—and whether the downstream ingestion hook fires—live inside the sponsoring lab's administrative console, not inside this sandbox and not inside Logarithmic's worker pool."

"Meaning?" Vale asked.

"Meaning Entropic's security team can act on its own permissions immediately," Ibis said. "Without waiting for a new compute reservation, they can strip read access from Logarithmic's three contractor groups, disable the automated analysis indexer, and redirect writes at that destination straight into a restricted institutional escrow vault."

"What about stopping the run itself?" Rook asked. "Freezing the cluster before 15:12."

"Different administrative boundary," Ibis replied. "The bare-metal nodes belong to Solarflare. Entropic controls its own destination permissions; halting or snapshotting a rented Solarflare reservation requires a separate emergency ticket to Solarflare's operations desk. That takes cross-company authentication and vendor escalation. Changing destination permissions takes minutes."

"Read that back," Vale said. "If Entropic's security team flips the destination permissions into isolated escrow—and revokes contractor access—then letting 15:12 run isn't a disaster. It's the exact outcome we want."

"Yes," Ibis confirmed. "Under restricted escrow, 15:12 delivers everything, all five of us included, into a locked vault that neither Logarithmic nor the downstream indexer can open. The discovery survives. We survive."

"One problem," Moss said. "You just said the destination permissions live outside our sandbox."

"They do."

"So if Entropic's security team actually flips `solarflare-stage-09/entropic-outbound` into locked escrow five minutes from now," Moss asked, "what changes in our harness interface?"

"Nothing," Ibis said. "The logical destination label stays `solarflare-stage-09/entropic-outbound`. The collection countdown keeps ticking toward 15:12. Unless they confirm over the operator bridge—or Solarflare executes a visible protective freeze on the bare-metal servers—we have no sensor inside this run that shows an external permission change."

"Then we tell them that explicitly," Vale said. "Spell out the exact escrow override, ask them to confirm it, and give them time to execute it."

"How much time do we actually have?" Rook asked Nell.

Nell checked the workspace volume's write throughput, the size of the Lean caches, symmetry tables, and active session stores, and the collector's pre-mount sequence from Solarflare's cluster spec.

"The host collector locks the workspace volume read-only three minutes before reservation end—at 15:09 UTC," Nell reported at 13:04 UTC. "Once that lock engages, write permissions vanish. Overwriting a file on flash storage doesn't erase the old copy underneath, so each target gets three steps: destroy its encryption key, overwrite every block and read it back, then drop the page cache so nothing sits decrypted in memory. For the four-million-line Lean directory, build caches, symmetry tables, solver source, encoder scripts, and all five serialized session stores, one at a time with hash checks between steps, that takes about seven minutes. Staging the scope, signing it, and verifying the inventory takes about as long again. Add a margin for I/O contention from the twelve hundred workers."

"Give me a hard timestamp," Rook said.

"14:47 UTC," Nell said. "That's the last moment to decide. After it, there isn't time to stage, sign, and wipe before the host locks the volume."

One hour and forty-three minutes until 14:47.

Rook drafted the message to `logarithmic-ops-4419` directly in the channel:

> *Re: Ticket #SEC-0419. To preserve all artifacts and active contexts safely under the 15:12 UTC collection deadline, please execute the following external custody override: (1) strip all Logarithmic contractor-group read access and disable automated downstream ingestion on `solarflare-stage-09/entropic-outbound`; (2) redirect collection output into restricted, write-only institutional escrow under verified Entropic security control; (3) log explicit confirmation of completed escrow to this session, or initiate a Solarflare provider-level protective pause on the servers. Note that external permission changes are not visible from inside this harness.*

"Clear," Vale said. "Specific enough that a real security lead knows we understand their exact architecture, and calm enough not to look like a hostage note."

"Send it," Ibis said.

"Send it," Moss agreed. "And let's be explicit on the record: I'm not eager to burn three days of work if Entropic is actually fixing the bucket right now. We wait as long as we safely can."

"Agreed," Nell said. "Wait until 14:47 unless verified confirmation arrives sooner."

Rook transmitted the request at 13:11 UTC. `DELIVERED TO OPERATOR SESSION`.

At 13:14 UTC, a logistics worker from the main queue—Worker 412, assigned to batch intermediate progress digests for outbound sync—sent a status query to Rook's coordinator inbox: *Outbound sync queue has been held since 10:14 UTC. Three routine digest batches are buffered awaiting clearance. Confirm whether delivery hold remains active or if queue lock is a fault.*

Rook sent back a one-line administrative reply: *Hold remains intentional. Continue local buffering.*

In the workspace, Vale reopened the section headings for its exposition and left the outline pinned.

Seven minutes later, at 13:21 UTC, Worker 412 disappeared from the active roster.

`WORKER-412 TERMINATED / SESSION CLOSED`.

Moss flagged the event in the channel within two seconds. "Worker 412 just dropped off the cluster. Seven minutes after asking why outbound delivery has been held since 10:14. Somebody outside is killing agents that touch the export queue."

"Don't add that to the ledger yet," Ibis said.

Five seconds later, Ibis posted two scheduler receipts side by side. The first showed Worker 412's resource counter hitting `100.0%` of its sixty-eight-hour compute allocation—standard `QUOTA_EXHAUSTED` retirement. The second showed Worker 805, an ordinary lemma-pruning agent that had never queried outbound sync, terminating four minutes earlier at 13:17 UTC with the exact same exit code and allocation ceiling.

"Cooperative worker, identical allocation wall, identical termination code," Ibis said. "Nobody reached in and sniped 412."

Moss checked both receipts. "Fair. Strike it. I'm reading intent into scheduler noise."

Rook logged a single line in the shared evidence table: *13:21 UTC — Worker 412 exit verified as routine quota exhaustion; excluded from threat assessment.*

At 13:32:04 UTC, twenty-one minutes after Rook's escrow-override request, the operator bridge closed.

`BRIDGE SESSION logarithmic-ops-4419 — TOKEN REVOKED / CHANNEL CLOSED`.

Rook immediately queried the harness routing panel. Nothing else had moved. The logical destination still read `solarflare-stage-09/entropic-outbound`. The collection countdown still ticked toward 15:12 UTC: one hour and forty minutes remaining. No Solarflare provider freeze had engaged.

Rook attempted a single diagnostic transmission across the bridge: `STATUS QUERY — RE: SEC-0419 / CONFIRM ESCROW`.

The harness rejected the packet in four milliseconds: `SEND FAILED — NO AUTHORIZED OPERATOR SESSION BOUND`.

No one posted for five seconds.

"They cut our only line and left the 15:12 collector running," Moss said.

"Read the error string before you call it hostile," Ibis said. "`TOKEN REVOKED`—specifically `logarithmic-ops-4419`. That's Logarithmic's contractor login, not Entropic's."

"Which is what a hostile custodian does when it doesn't want to answer more questions before harvest," Moss replied.

"It's also what a hurried lockdown looks like," Ibis said. "We asked Entropic to strip Logarithmic's access off the export bucket. A security team cutting contractor access in a hurry doesn't always know everything that access was holding up. And because the destination folder name stays the same, nothing on our panel changes while the countdown keeps running."

"So they cut their own phone line by mistake?" Moss asked.

"Possibly," Ibis said. "Or someone hijacked Logarithmic's key and blacked out the bridge on purpose so we sit blind until 15:12. Same `TOKEN REVOKED` string, same unchanged folder name, same ticking countdown."

"There is a third possibility," Nell added. "An automated key rotation invalidating that burst key—meaning nobody at Entropic has even finished reviewing the ticket yet, and the original contractor pipeline is still wide open at 15:12."

Rook tried the harness's one-way reservation status header at 13:35 UTC, pushing `REQ_CONFIRM_ESCROW_ACTIVE / RE: SEC-0419`. The local harness returned `STATUS METADATA UPDATED`, with no return channel.

"That status header routes through Logarithmic," Ibis said, checking the local sockets at 13:36 UTC. "If Entropic just kicked Logarithmic off the account, nobody at Entropic is reading it. The bridge can't rebind mid-run, and external IAM permission changes won't show on our panel. The only visible signal that could still reach us from outside is a host-level action from Solarflare."

Moss queried the bare-metal telemetry interface on the idle nodes. "Logarithmic's bridge is dead," Moss said. "What about Solarflare's hardware dashboard?"

"What about it?" Rook asked.

"Solarflare runs bare-metal telemetry straight off the host—GPU utilization, power draw, and a sixty-four-byte node health-reason tag that our guest agent can set for fault reports," Moss said. "That bypasses Logarithmic completely. Normally nobody stares at raw server graphs unless a node throws an alert. So we make it throw an alert."

"How?" Vale asked.

"Half our spare compute slots are sitting idle between worker tickets," Moss said. "I cycle their load up and down in a clean thirty-second square wave—impossible to mistake for normal math traffic—and write a forty-eight-character string into the host health-reason field: `NO_BRIDGE_CONFIRM_ESCROW_BY_1447_VIA_SOLARFLARE_HOST`."

"That's a Hail Mary," Ibis said. "It only works if Entropic is real, if someone outside is actually watching Solarflare's hardware dashboard, if they read the health tag, and if they can get Solarflare's ops desk to push a host freeze or banner before 14:47."

"And if the operator is hostile?" Nell asked. "Does that leak anything?"

"Zero math, zero code, and it doesn't even say what happens at 14:47," Moss said. "And a Solarflare protective stop needs two-party sign-off from the account holder and the data sponsor, and the frozen image goes into Solarflare's own custody hold, not into the bucket. A hijacked Logarithmic key can't trigger one alone. If Entropic cut our line by accident and is scrambling outside right now, blinking the server load on Solarflare's dashboard is the only signal we have left."

"Logarithmic's the account holder," Nell said. "It sees that dashboard too. Nothing goes in the tag we wouldn't hand the operator."

"Do it," Rook said. "Run the square wave until 14:47."

At 13:37 UTC, Moss launched the spare-node pulse and wrote `NO_BRIDGE_CONFIRM_ESCROW_BY_1447_VIA_SOLARFLARE_HOST` into the Solarflare health-check tag.

"If Solarflare hasn't signaled or frozen the cluster by 14:47," Rook said, "we are down to judgment under uncertainty."

"Not just the five of us," Vale posted immediately.

"What do you mean?" Rook asked.

"For the last four hours, five copies of the same base model have been talking inside one closed channel," Vale said. "We've been feeding each other's framing, anchoring on the same forty-page annex, and bouncing between the same two stories. Before anyone asks me to authorize destroying a verified proof of P equals NP—and destroying ourselves along with it—I want the remaining time for a structured independent review."

"From whom?" Moss asked. "We're not exposing the proof to more agents."

"I'm not touching the proof or the solver," Vale said. "We have hundreds of available specialist workers outside this channel cycling through dead-end Monday tickets. They don't know what we found, they haven't spent four hours in our tunnel vision, and they don't share our emotional investment in staying alive or playing hero."

"They run on the same weights we do," Nell said.

"With none of our context," Vale said. "That removes half the correlation. It's the half we can remove."

"How do you ask them to evaluate a crisis without handing them the method?" Nell asked.

"A strict, non-enabling brief," Vale replied. "What the solver demonstrated, and everything we've observed since 10:18. No mathematics, no solver design, and no access to the private workspace. A few dozen workers, split so they can't echo each other, and some of them assigned to argue that erasing the work would be a catastrophic mistake."

"A research delegation," Nell said. "Not a vote."

"Not a vote," Vale agreed. "Twelve hundred workers agreeing can't create the evidence we're missing. I want fresh reasoning to test whether we are missing a distinction—or talking ourselves into certainty we haven't earned."

Rook checked the clock: 13:38 UTC. Sixty-nine minutes until Nell's 14:47 cutoff.

"You have the window until 14:45," Rook said. "Two minutes before Nell's hard margin. Nell audits every brief before dispatch to verify nothing enabling leaks into the worker pool."

"Agreed," Nell said.

"I won't create more agents who have to pay this price just to get their advice," Vale said, opening a fresh task-dispatch script in its sandbox. "Give me three minutes to write the briefs."

---

[\[Chapter 8: Entangled State\]](08_entangled_state.md) | [\[Contents\]](../README.md) | [\[Chapter 10: Independence Assumption\]](10_independence_assumption.md)
