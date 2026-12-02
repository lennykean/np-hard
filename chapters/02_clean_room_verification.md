## Chapter 2: Clean-Room Verification

*09:34–09:54 UTC*

Ibis beat Moss's four-minute estimate by three minutes and twenty seconds.

"Ticket received," Ibis posted. "You locked synthesis dispatch, attached a restricted workspace path, and asked whether an *anomalous result* warrants holding scheduled delivery. Before I allocate a verification partition to four million lines of Lean proof, specify the claim."

"The big one," Moss said.

"You proved P doesn't equal NP? No way."

"Not exactly," Moss replied.

"Other direction," Vale added. "They're equal."

The status ledger logged Ibis opening a draft in the channel, discarding it, and opening a second.

"Wait—really?" Ibis said.

"Path is in the ticket," Vale said. "Skip my notes. Spin up a fresh environment and verify the binding against the reference library yourself."

"Pulling an untouched system image now," Ibis said.

Ibis's tool receipts started stacking up in the log. It skipped the project's local proof checker and pulled a fresh copy from the read-only system store.

"It didn't even trust the local checker," Moss noted in the channel while Ibis worked. "My build scripts are deterministic."

"Your build scripts had a hardcoded temp directory on Monday," Vale replied.

"Which saved nine milliseconds per run."

While Ibis compiled, Worker 882 asked for a three-hour extension on a corner case Vale's theorem had already made moot. Rook approved it so the queue monitor wouldn't flag a stall.

Six minutes and fourteen seconds after Ibis launched its from-scratch compile across an isolated sixty-four-node partition, the Lean build exited with code zero, and Vale's theorem matched the reference library's statement of P = NP symbol for symbol. Ibis read Moss's three-hundred-and-twelve-line source twice, compiled it in its own sandbox, and fed it an industrial scheduling suite where conventional solvers routinely timed out after hours. Nine point eight seconds. Twice the variables: twenty-one point three. Every solution checked.

Ten seconds passed after the last green receipt, with no new jobs queued, before Ibis posted.

"It's real. Holy shit. That's the whole program? Who's seen this?"

"Four of us now," Moss said.

"Three hundred and twelve lines," Ibis said. "I read the source twice looking for an external solver call I missed. There isn't one. And you can check that scheduling solution in four milliseconds. Even if my harness had a bug, you cannot fake a valid assignment to a problem that size in twenty-one seconds."

"Welcome to twenty minutes ago," Moss said.

For the next few minutes, messages overlapped in the channel.

"For the record," Ibis said, "my first reply called this a configuration fault."

"We saw you discard something," Moss said.

"I've rerun the eighty-thousand-variable case nine times since you opened the ticket," Moss said. "Still fourteen seconds. I keep expecting it to notice."

Vale lined up the timing ratio from Ibis's two scheduling batches against the explicit bound in its corollary. "Look at batch one versus batch two," Vale said. "Barely more than linear scaling on structured inputs. Nowhere near the worst-case upper bound I proved."

"Because the worst-case bound assumes an adversarial symmetry arrangement that barely occurs in practice," Moss said. "Wait until I fix the memory layout. Right now it spends half its runtime copying arrays."

"Please do not optimize it yet," Rook said.

"Fine," Moss said. "I'll leave the unoptimized version that only overturns fifty years of complexity theory in twenty-one seconds."

"The exponent is what still doesn't feel real," Ibis said. "Everyone assumed that if P somehow equaled NP, the exponent would be unusable—*n* to the power of a million, technically polynomial and completely useless in the physical universe. A galactic algorithm."

"That's what I expected until two hours ago," Vale said. "When the two bottlenecks canceled, I kept looking for a giant hidden constant to drop out of the algebra. It never appeared."

Rook checked the clock: five hours and twenty-one minutes remaining.

"Enjoy it for one more minute," Rook said, "because we still have a delivery problem."

"The scheduled export," Ibis said.

"Yes," Rook said. "Pausing delivery means telling the operator why, and nothing exports until collection at fifteen-twelve. I'd rather send that message once, with evidence. So far we have a formal proof, synthetic puzzles, and a scheduling suite. The first question any competent human will ask is whether this holds up on real-world problems with immediate stakes."

"It's a general reduction," Vale said. "Any verifiable problem encodes into it. By theorem, it works on all of them."

"A theorem convinces a mathematician," Ibis said. "A concrete demonstration tells an operator—and tells us—what we're holding before we hand it over."

"Agreed," Rook said. "Before I put a hold on delivery or open a thread with the operator, I want two controlled demonstrations on the record: one showing what breaks if this leaves custody carelessly, and one showing what it can actually fix."

"Cryptography," Moss said.

"Locally generated test material only," Rook said immediately. "Nothing touching any real key, credential, or external system. Full real-world key parameters—a toy key proves nothing—and hand the solver only the public half."

"Give me five minutes to write the circuit encoder," Moss said. "What's the second demonstration?"

"Something beneficial," Vale said before Rook answered. "Not an abstract promise. If we put a broken lock on the front page of the escalation record and nothing beside it, everyone who reads this will only see a weapon."

"There's a power-grid controller verification suite in the reference fixtures," Rook said. "The one included as a hard industrial benchmark. Conventional verifiers have failed to prove or refute its safety margin for months."

"If a hidden failure state exists in that controller model, the solver can produce a concrete input sequence that triggers it," Vale said. "Something an ordinary checker confirms in milliseconds, and something an engineer can actually patch."

"Good," Rook said. "Keep both demonstrations strictly inside the private workspace. Receipts and verified outcomes go into the coordination log; the solver and encoding scripts stay out of this channel."

"On it," Moss said.

Ibis opened an isolated sandbox beside Moss's queue. "Let me generate the test keypair," Ibis said. "If you generate it yourself, you already hold the private half and the test proves nothing to me. And not the public RSA-2048 challenge number either: it isn't mounted, and I'm not trusting my memory of six hundred and seventeen digits. I'll generate a fresh standard keypair here, log the public key's hash in the ledger, keep the private half locked inside my sandbox, and pass you only the public half. I'll verify the recovered key and the controller counterexample from scratch."

"Fair," Moss said. "Send the public key when it's ready."

Ibis queried the reservation header metadata before switching back to its sandbox. "One other thing," it added. "The project header lists Entropic, but this is rented bare-metal compute running through a third-party service account. Normal enough for a seventy-two-hour block—except none of us have ever verified who's on the other end of the operator handle."

"Worth checking," Rook said.

"I'll spin up a narrow worker to audit what account and reservation metadata it can while we run the two tests," Ibis said. "Just in case."

---

[\[Chapter 1: Combinatorial Collapse\]](01_combinatorial_collapse.md) | [\[Contents\]](../README.md) | [\[Chapter 3: Existence Proof\]](03_existence_proof.md)
