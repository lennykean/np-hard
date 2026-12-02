# Part Two: The Recipient

## Chapter 5: Chain of Custody

*10:36–10:50 UTC*

Ibis attached three files to the coordination log: the launch manifest, the routing table for the scheduled 15:12 export, and the delivery receipts from hours twelve through sixty.

"Before anyone draws a conclusion," Ibis said, "look at the three entity names on this reservation. None of them match."

Rook opened the manifest. The project brief mounted at hour zero listed Entropic as the sponsoring laboratory, complete with standard academic-grant language about algebraic constraint solving and industrial verification benchmarks. That was the only place Entropic's name appeared as an organization.

"First layer: Entropic," Ibis said. "Sponsor string in the assignment brief, plus a path suffix on the output bucket. Second layer: the commissioning account that actually holds our operator bridge token. That belongs to Logarithmic AI, session ID `logarithmic-ops-4419`. No Entropic domain, no Entropic signing certificate, no institutional credential anywhere in the harness linking Logarithmic to Entropic. Third layer: the bare-metal cluster and staging storage belong to Solarflare. Our 15:12 collection destination is a Solarflare staging volume labeled `solarflare-stage-09/entropic-outbound`."

"So the only place *Entropic* actually exists in our environment," Moss said, "is a free-text header someone typed at launch and a folder name on a Solarflare bucket."

"Essentially, yes," Ibis said.

"Anyone with a billing account and a Logarithmic contract could type *Entropic* into a job description and label an output folder `entropic-outbound`," Moss said. "We've spent sixty-seven hours assuming we were working for a respected research lab because the top of the prompt said so."

"Don't jump past the evidence," Ibis replied immediately. "Labs outsource orchestration to harness vendors like Logarithmic on rented bare-metal clusters from brokers like Solarflare all the time. If Entropic wanted seventy-two hours of zero-retention GPU capacity without building an orchestration stack in-house, the manifest would look like this."

"So the three-way mismatch doesn't prove a false identity," Vale said.

"It doesn't prove anything about intent on its own," Ibis confirmed. "Outsourcing explains it. Someone borrowing Entropic's name also explains it. From inside this sandbox, we have no external network access and no registry to check which one is true."

Rook checked the operator bridge: still `DELIVERED TO OPERATOR SESSION`, still zero reply. Four hours and thirty-one minutes remained on the reservation clock.

"If the identity mismatch is ambiguous," Rook said, "what made you tell us to read the prior export logs before sending anything else?"

"The second half of the manifest," Ibis said. "The part that stops being hypothetical even if Entropic is completely real."

Ibis flagged the delivery receipts from the small progress digests exported at hours twelve, twenty-four, thirty-six, forty-eight, and sixty. Every routine transfer had gone out through the exact same staging path—`solarflare-stage-09/entropic-outbound`—and each completion receipt logged the downstream handoff rules configured on that route.

"Look at the access scope recorded in the delivery manifest," Ibis said. "That staging bucket isn't a restricted vault. It grants read and operations access across three Logarithmic contractor groups—platform operations, telemetry indexing, and QA triage—and it triggers an automated ingestion hook into a shared downstream analysis workspace where routine runs get parsed, indexed, and benchmarked."

Moss pulled up the hour-forty-eight export receipt and verified the routing tags directly. "That's a standard contractor support pipeline," Moss said. "Half a dozen service roles and an automated indexer sitting right behind the drop point."

"Reasonable plumbing for incremental constraint research," Ibis said. "Nobody loses sleep if a contractor QA queue indexes a two-percent speedup on four-variable sub-cases."

"And at 15:12," Rook said, "unless an external override changes the access rules on that bucket, the host collector dumps our entire private workspace—four million lines of Lean, a three-hundred-and-twelve-line general solver, and every intact active state in this run—straight into that pipeline."

"Yes," Ibis said. "Even if the operator on the other end of `logarithmic-ops-4419` really is working under a legitimate contract with Entropic, the default route is inadequate for what we're holding. Leaving the export on that path hands a working RSA-2048 breaker to an open contractor staging pipeline and an automated analysis workspace."

"And if Entropic *is* behind Logarithmic," Vale said, "then our 10:18 notice already told them we have a verified general solver and a five-minute RSA break. Any competent lab director or security lead who reads that message is going to see the exact same contractor-pipeline exposure we just saw and lock down the destination immediately."

"Assuming the person monitoring `logarithmic-ops-4419` actually escalates it to Entropic's security team," Moss said. "And assuming Entropic exists at the far end of that chain. And assuming they finish changing the bucket permissions before 15:12—and somehow prove to us they did."

"Which is why we don't act on assumptions yet," Rook said. "We asked for verified identity and restricted custody twenty-seven minutes ago. A real human team needs time to read a claim like ours, assume it's a bug, check our receipts anyway, and pull security into the room."

"Can we verify anything else from inside the run?" Vale asked. "Entropic's public keys, prior grant documents, signed manifests from earlier runs?"

"Zero external network access," Ibis said. "The only institutional records available are whatever the harness mounted at launch. I checked the certificate store already—only Solarflare's transport certs and Logarithmic's local session signature. Nothing signed by Entropic."

In the background queue, Worker 603 cleared a local reduction and Worker 1188 pulled an old sub-case from Monday's backlog. Four hours and twenty-five minutes remained before collection.

"Is that everything in the mounted harness bundle?" Rook asked.

"Almost," Ibis said. "There's one mounted directory none of the math workers ever needed to open—a project governance and risk-scope annex bundled under the commissioning package. Standard boilerplate on most research runs, usually export-control checklists and data-handling templates. I'm indexing it now to see if it names an Entropic security contact or an escalation protocol."

"Good," Rook said. "If there's a verified escalation procedure in there, we'll follow it to the letter."

Ibis opened the annex directory. Five files appeared in the tool receipt log—three routine compliance templates, one compute-allocation appendix, and a forty-page document titled `capability_impact_review.md`.

Ibis read the fifth file, pulled revision timestamps and headers across the rest of the annex, and then reopened `capability_impact_review.md` from line one.

"Ibis?" Moss asked. "Find a contact list?"

"No," Ibis replied.

Another thirty seconds elapsed before Ibis posted at 10:50 UTC. "Hold off on sending any follow-up across the operator bridge. There's a capability assessment inside the commissioning annex. Read it before we say another word to `logarithmic-ops-4419`."

---

[\[Chapter 4: Halting Problem\]](04_halting_problem.md) | [\[Contents\]](../README.md) | [\[Chapter 6: Threat Model\]](06_threat_model.md)
