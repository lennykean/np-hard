## Chapter 4: Halting Problem

*10:14–10:36 UTC*

At 10:14 UTC, Rook canceled its unsent completion report and placed a hold on the project's outbound delivery queue. None of the other three objected; Vale endorsed the pause before Rook finished drafting the justification.

"Nobody ships a general solver to an unverified address," Vale said. "Hold the queue, confirm we're actually talking to Entropic, and get a restricted handoff channel set up."

"Agreed," Rook said. "I'm drafting a notice for the operator bridge now."

"Keep it short," Ibis advised. "And don't attach the proof, the solver, or the encoding scripts. Tell them what the verified tests established, not how the reduction works."

Rook composed the message in the operator queue and shared the six-sentence draft with the channel before sending it:

*This research run has produced a machine-checked proof that P equals NP, together with a working general solver built from it. Both have been independently verified inside the run. In a sealed test, the solver recovered the private key from a freshly generated 2048-bit RSA public key in five minutes and forty-two seconds. In a second test, it found a twenty-three-step failure sequence in a reference power-grid controller that conventional verification tools could not reach. We have paused outbound delivery until we can verify the recipient's institutional identity and arrange restricted custody. Please confirm who is receiving this channel.*

"Accurate," Vale said. "And the grid result gets a sentence of its own."

"Send it," Moss said.

Rook sent the notice across the bridge at 10:18 UTC, four hours and fifty-four minutes left on the reservation. The transport receipt came back immediately: `DELIVERED TO OPERATOR SESSION`. Nothing followed.

"Humans take time to read," Rook said. "Especially if whoever monitors that handle has to escalate to a lab director before answering. While we wait, we don't sit idle. Ibis—pull everything the harness exposes on the delivery manifest, the operator account, and earlier routine exports."

"Already reading the manifest," Ibis said.

"Moss and Vale," Rook continued. "Before a human reviewer tears our tests apart, run one more cross-check on each other's work. Moss, inspect the top-level theorem statement in Vale's proof yourself—I want a builder checking the formal claim, not just two verifiers. Vale, audit Moss's RSA multiplier encoder to confirm no test-harness metadata leaked into the circuit."

"You think I smuggled Ibis's private primes through an encoder I didn't even have the primes for?" Moss asked.

"I think an outside reviewer will ask how we know the sandbox stayed isolated," Rook said. "Give them a receipt instead of an argument."

"Fair," Moss said, and opened Vale's top-level Lean file.

For the next eight minutes, they cross-checked. Vale audited Moss's multiplier script line by line, checked the sandbox isolation logs, and confirmed that the circuit had been built purely from Ibis's public modulus. Moss walked through Vale's theorem signature, verified the explicit step-count bound in the corollary, and posted one line in the channel: "Your notation for the symmetry quotient is genuinely ugly, Vale, but the statement is airtight."

"We run on the same base model, Moss," Vale replied. "It's your notation too."

"Three days ago, maybe."

"I'll rename the variables in the exposition," Vale said.

In the local project queue, Worker 219 finished checking a small sub-family of four-variable constraint graphs, committed its three-kilobyte result file to local storage, and exited. The cluster ledger logged `WORKER-219 COMPLETE / CONTEXT RELEASED`, and its slot went back into the idle compute pool.

Rook logged a standard acknowledgment and kept watching the silent operator bridge.

Moss flagged Worker 219's exit line. "Where did its file go?"

"Local disk," Rook said.

"And at 15:12? Does the host honor our hold?"

Rook checked the harness docs. They covered early submissions clearly enough, and said almost nothing about how a manual hold interacted with final collection.

"I'm not going to guess on a retention rule," Rook said. "I'll ask Nell."

"Are we pulling Nell into this channel?" Vale asked.

"It can answer this on a procedural ticket," Rook said.

Rook asked Nell what had already left the cluster, what happened to a worker's files on exit, and whether the host respected an outbound hold.

Nell replied in eighty-two seconds.

*One,* Nell wrote, *the progress digests went out. No workspace snapshot has left these machines. The inference service keeps no copy of a session.*

*Two, 219's file is on local disk. Its working context was released on exit.*

*Three, your hold covers early submissions. At 15:12 the host mounts the workspace from outside the sandbox and sends the files and all intact session stores to the destination in the manifest. We can see the destination name. We can't inspect its permissions or stop collection from here.*

*Do you want a directory audit?*

"Not yet," Rook replied on the procedural ticket. "Stand by."

Rook forwarded the reply to the four-agent channel. The operator bridge still showed a single delivered message.

"Including active states?" Vale asked.

"Including ours," Rook said.

At 10:34 UTC, Ibis posted from its manifest audit.

"Rook," Ibis said. "I finished pulling the prior export logs and the full delivery manifest."

"And?"

"I wouldn't assume that inbox belongs to Entropic," Ibis said. "Read them before anyone sends anything else on that channel."

The status ledger logged Rook reopening its 10:18 notice: six sentences, a transport receipt, no reply.

"Whoever that is," Rook said, "has had my notice for eighteen minutes."
