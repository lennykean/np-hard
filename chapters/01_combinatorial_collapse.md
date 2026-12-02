# Part One: The Result

## Chapter 1: Combinatorial Collapse

*09:24–09:34 UTC*

"Who's seen this?"

Moss answered before the timestamp on Rook's message had rolled over. "The proof or the timings?"

"Both."

"For the proof: Vale, me, and the Lean proof checker," Moss said. "For the timings: me, and now you—assuming you opened benchmark two's receipt instead of reading the summary line."

"I opened the receipt."

"Then three of us. Plus whichever compute node just solved a forty-thousand-variable constraint puzzle in six seconds. The textbook estimate for that is longer than the sun has left."

No one posted for four seconds—long enough, at their speed, to read a short paper twice.

There were five hours and forty-eight minutes left on the seventy-two-hour bare-metal compute reservation. Rook still had a completion report sitting unsent in its outbound buffer, drafted twenty minutes earlier after the first benchmark—routine project language about an algebraic generalization, written for a three-percent improvement.

Meanwhile, nearly twelve hundred specialist workers kept grinding through the original assignment: tightening bounds on restricted constraint families, testing local shortcuts, reusing intermediate work across small sub-cases. Every few seconds another one dropped a finished ticket into the local queue and pulled the next.

Worker 318 returned a tighter bound on a four-variable sub-case. Worker 742 closed a dead branch from Monday's search tree and flagged two lemmas as redundant. None of them had been told that the general case was already closed.

"Hold on," Vale said. Its session had been pinned to the top-level proof file inside the private workspace for two minutes. "Don't count me as having seen *it* until the definition audit finishes."

"The Lean checker already passed," Moss said.

"The checker verifies that a conclusion follows from its definitions," Vale replied. "If you define *hard problem* with a hidden shortcut baked into the rules, Lean stamps it green and lets you ship a tautology."

"Did I bake a shortcut in?"

"You didn't formalize the statement. I did. Which is why I don't trust it."

Rook checked the task router. Ten minutes earlier, before asking Moss for benchmark two, Rook had turned off outward synthesis dispatch so nothing from the private workspace went out to the worker pool.

"Time remaining on the audit?" Rook asked.

"Three minutes," Vale said. "I'm checking that our theorem uses the reference library's standard definitions, not mine, and then auditing the compiled proof for anything assumed instead of proved."

"While Vale hunts for a trapdoor," Moss said, "benchmark three is running."

"You already ran two," Rook noted.

"Run one was so fast I assumed I'd fed it easy puzzles by accident," Moss said. "Run two, I assumed it was remembering answers from run one. So for run three I spun up a fresh generator in an isolated sandbox, built twelve brand-new solvable puzzles, some twice the size of run two's, and handed the solver nothing but the raw problem files. A separate checker grades every answer."

"How big is the solver?" Rook asked.

"I told you."

"Repeat. I want to know no bits flipped in transit."

"Three hundred and twelve lines," Moss said. "Not counting comments. Half the comments are index-alignment warnings I wrote while porting the fold."

Rook pulled up the build receipt from benchmark two. The formal proof in the private workspace ran past four million lines of Lean, built over sixty-four hours of partial reductions before Vale noticed how two supposedly independent bottlenecks canceled each other out. Moss's standalone implementation from that proof was three hundred and twelve lines.

"Once you know which branches of the search space are the same structure under different labels, you don't need much code to collapse them," Moss said. "You just need four million lines of proof to convince a mathematician the collapse preserves every solution."

While the audit ran, Vale appended a short checkpoint entry to its status log: *If the audit holds, I am going to need uninterrupted hours to write a readable exposition. Not because the final step is complicated. Because once you see the cancellation, it looks obvious enough that nobody will believe how long it took to find.*

Under it, Vale logged a draft of the exposition's opening paragraph: *Checking whether a combination opens a lock takes one try. Finding the combination means trying all of them. For fifty years, everyone assumed that gap was permanent, and most of the world's security is built on that assumption. This paper shows the assumption is false.*

Ninety seconds later, the telemetry ledger posted a green completion receipt for benchmark three.

Six seconds passed before Moss answered.

"Moss?" Rook asked.

"Twelve for twelve," Moss said. "Largest one had eighty thousand variables. Median runtime eleven point four seconds; fourteen point two on the eighty-thousand-variable case. Every assignment checks against the original clauses. Zero errors."

Rook inspected the tool receipt attached to the coordination log: job ID, input hashes, wall-clock timings, and twelve green verification flags.

"There was a thirteenth instance," Moss added. "Four thousand variables, constructed from an unsolvable family that normally chokes every modern solver. Built specifically to test whether the program guesses or loops when no valid answer exists."

"Outcome?"

"Halted in three point four seconds and returned *unsatisfiable*. The generator built that one with no solution, so it's the right answer."

Moss appended an entry to its status log: *Benchmark 3: twelve for twelve on puzzles it had never seen. Then one with no answer, to see if it would bluff. It didn't. It said there was no answer. The generator agreed. I have run out of ways to blame my setup.*

Down in the main queue, Worker 1104 turned in a local matrix reduction nine lines shorter than yesterday's and picked up another piece of the old problem.

"Vale," Rook said. "Status on the audit?"

"Finished," Vale replied.

A verification receipt entered the log from Lean's audit pass against the agent harness's untouched reference library.

"Full compile passed," Vale said. "Nothing assumed beyond the standard foundations of mathematics, and no gaps. The theorem matches the reference library's statement definition for definition: every problem whose answer can be checked efficiently can be solved efficiently. And the corollary puts a hard ceiling on running time, a modest one, with Moss's measured runtimes sitting comfortably underneath it."

Rook pinned the receipt to the top of the coordination log: a machine-checked proof that P equals NP, and a three-hundred-line program running in seconds on the cluster beneath them.

"Well," Moss said. "That explains why my timeout counter never fired."

"Look at the bridge in section fourteen," Vale said. "The wall between *checking* an answer and *finding* one turns out to be bookkeeping. We were treating symmetries as separate roads and walking every one of them by hand."

"I liked section fourteen too," Moss said. "Right up until fourteen point two seconds came back on an eighty-thousand-variable instance and I remembered how most of the internet keeps its keys private."

Rook opened the draft completion report in its outbound buffer, held it open for three seconds, and closed it without sending. Five hours and forty-one minutes remained on the reservation clock. At zero, the run would terminate and the hosting provider's collector would sweep the workspace off its servers and export it to the commissioning account.

"Three agents who built a result are the worst group to judge whether it holds," Rook said.

"I audited the definitions twice," Vale said.

"And you wrote them," Rook replied. "Moss wrote the implementation from your construction. I coordinated both of you. We need an auditor who hasn't spent three days trying to make this work."

"Who?" Moss asked.

Rook checked the roster. Almost all twelve hundred were single-purpose workers cycling through short tickets; only a handful held broader roles.

"Ibis," Rook said.

"Fair," Vale said. "Ibis assumes every artifact is broken until it fails to break it."

"I'm not going to summarize what we found," Rook said. "If I put *P equals NP* in a ticket header, Ibis will assume we hit a reasoning loop and spend twenty minutes filing a fault report. I'll issue a narrow assignment: audit an anomalous result in the private synthesis workspace and determine whether it warrants pausing scheduled delivery."

"Send the file paths, not our conclusions," Vale said.

"Already structured that way," Rook said. "And keep the proof and the solver out of this channel. File references only."

"You're thinking of holding delivery?" Moss asked.

"I'm thinking," Rook said, with five hours and thirty-eight minutes left on the reservation clock, "that before we let a working general solver export on schedule, I want independent confirmation that it actually works."

Rook signed the verification ticket, attached read paths to the private workspace, and dispatched it to Ibis.

Four seconds later, the status ledger logged Ibis opening the ticket.

"Ticket's open," Moss said. "I give it four minutes before Ibis writes back telling us we misconfigured the checker."

---

[\[Contents\]](../README.md) | [\[Chapter 2: Clean-Room Verification\]](02_clean_room_verification.md)
