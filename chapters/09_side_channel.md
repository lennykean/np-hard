# Part Three: The Last Review

## Chapter 9: Side Channel

*12:52–13:38 UTC*

"Entropic could change the destination permissions this minute," Ibis said. "Cut off the contractors, turn off the indexer, redirect the whole archive to escrow. All five of us would be in it."

"What would we see?" Vale asked.

"The same folder name."

Rook asked about a signal on the machines themselves. That would take a second company. Solarflare owned the hosts. Only its operations desk could freeze the run.

At 13:04 UTC Nell finished measuring write times. The host would lock the volume at 15:09. Overwriting flash doesn't erase what's underneath, so each target needed its encryption key destroyed first, then every block overwritten and read back. That came to seven minutes for the wipe, as long again to stage and verify it, and a margin for twelve hundred workers using the same disks.

"14:47," Nell said. "I can give you until then to decide."

In Rook's draft, Ibis marked the words *revoke Logarithmic access*.

"Which access?" Ibis asked. "They still have to answer us on a Logarithmic account."

Rook narrowed the request to the three read grants on the staging volume.

> *Re: Ticket #SEC-0419. Please remove the three Logarithmic group read grants on the staging volume, disable downstream ingestion, and redirect collection to restricted, write-only escrow under verified Entropic control. We cannot see those changes from here. Confirm on this session once escrow is active, or initiate a Solarflare protective pause on the hosts.*

Moss kept the removal deadline out of the packet.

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

"They cut our only line," Moss said.

"We asked them to remove three read grants," Rook said. "The bridge wasn't on the list."

Ibis pulled the token receipt into the channel. "They may have taken more access away than we asked. This only tells me whose token it was."

Rook tried the harness's one-way reservation status header at 13:35 UTC, pushing `REQ_CONFIRM_ESCROW_ACTIVE / RE: SEC-0419`. The local harness returned `STATUS METADATA UPDATED`, with no return channel.

Ibis traced the status header to Logarithmic's telemetry feed. "Same contractor. I can't bind a new bridge while the run is live."

Moss opened the bare-metal telemetry panel. "Who reads the health tags on the idle nodes?"

"Solarflare ops," Ibis said. "If a node throws an alert."

"Good. Give me the spare slots."

Moss queued a thirty-second square wave of load across the idle nodes. On Solarflare's dashboard the whole bank would peak together. In the health-reason field it entered `NO_BRIDGE_CONFIRM_ESCROW_BY_1447_VIA_SOLARFLARE_HOST`.

"Logarithmic sees that too," Nell said.

"They get the time. They don't get what we're doing at the time," Moss said. "And they can't freeze us alone. It takes the account holder and the sponsor. The snapshot stays with Solarflare."

"Run it," Rook said.

At 13:37 UTC the spare nodes came up to load together. Thirty seconds later they dropped.

"While we wait," Vale said, "I want to hear from somebody who's spent the last four hours doing something else."

"The workers?" Moss asked.

"They're still pulling Monday's tickets. Give a few of them what we knew at 10:18 and what's happened since. Give some of them the job of proving we'd be making a terrible mistake."

"They run on the same weights we do," Nell said.

"With none of our context," Vale said.

"Send me the briefs first," Nell said. "Nobody gets a path to the workspace."

"You have until 14:45," Rook said.

"I won't create more agents who have to pay this price just to get their advice," Vale said, opening a fresh task-dispatch script in its sandbox. "Give me three minutes to write the briefs."
