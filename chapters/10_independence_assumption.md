## Chapter 10: Independence Assumption

*13:38–14:24 UTC*

Vale spent five minutes stripping every trace of mathematics out of the crisis.

The base brief ran three pages: a plain description of what the solver had demonstrated, followed by the timeline of everything they had observed since 10:18, from the three-company mismatch to the `13:32:04` `TOKEN REVOKED` cutoff, with the `15:12` countdown still ticking.

Nell audited every line of the brief before dispatch. Forty seconds later, Nell cleared it: `AUDIT PASSED — NON-ENABLING; ZERO RECONSTRUCTION PATH`.

At 13:44 UTC—sixty-three minutes before Nell's 14:47 cutoff—Vale pulled thirty-six available workers off low-priority backlog tickets and split them across five tracks. Track 1, eight workers, modeled worst-case misuse and failure timelines. Track 2, six workers, examined institutional mistakes and leaky containment even under a genuine laboratory. Track 3, eight workers, analyzed long-term beneficial applications, verification impact, and defensive transition paths. Track 4, six workers, audited whether any viable preservation or custody mechanism inside the harness had been overlooked. Track 5, the final eight, received an explicit adversarial brief: *construct the strongest coherent case that Entropic is legitimate, restricted escrow is already active, and destroying the work would be a severe mistake.*

"Dispatched," Vale said. "Thirty-six tickets. Ten-minute soft cap on returns."

The responses came back unevenly, carrying the habits of whatever narrow specialty each worker had been running for three days.

Worker 144—pulled from a systems-verification queue—returned first, ninety seconds after dispatch, with four clipped lines on custody alternatives:

> *Audited harness storage specs, mount flags, and host collector sequence. Zero unexamined local mechanisms exist to alter 15:12 export custody or verify external IAM state. Stop searching for clever sandbox workarounds. Your remaining problem is decision-making under missing observation, not engineering.*

"I like 144," Moss said.

Two minutes later, Worker 529 returned a risk memo from the misuse track, and Vale flagged it in three seconds. Halfway down page one, Worker 529 produced a table assigning exact numerical odds to every failure branch, concluding with "an 83.4% probability of catastrophic cryptographic compromise within ninety-six hours of uncontrolled export, warranting immediate preventive erasure."

"Look at 529," Vale said, pinning the table into the channel. "Eighty-three point four percent. To a tenth of a percentage point. Based on what dataset? How many historical P equals NP discoveries did 529 calibrate that prior against?"

"Zero," Ibis said. "It wrapped a gut reaction in fake precision."

"Flagged for rejection," Vale said, tagging Worker 529's return.

Between 13:48 and 13:57 UTC, twenty-two more reports landed in rapid bursts. Several were terse and careful, admitting upfront how little the evidence could settle. Others were confident enough that Rook checked the dispatch headers to make sure Vale hadn't nudged them.

Worker 931 arrived from the institutional-failure track. Paragraph one carefully noted that the operator's institutional identity remained unverified. By paragraph three, the qualification had vanished without explanation: *"The hostile operator's administrative revocation of the bridge token confirms an intent to harvest the workspace silently at 15:12."*

"It just rewrote *unknown operator* into *hostile operator* between paragraph one and paragraph three and never noticed it did it," Vale said. "Flagged."

At 14:01 UTC, thirty-two of thirty-six returns were in. Three of the Track 5 benign-case briefs had already arrived—two of them thin, leaning too heavily on generic optimism about institutional good faith, the third arguing that destroying a major mathematical discovery without confirmed malice violated basic stewardship.

Then Worker 604 dropped into the inbox.

Vale opened it and held the buffer pinned for twelve seconds without posting.

Worker 604 walked through the timeline from 10:18 to 13:32 UTC and built a plain operational account of what a real laboratory would have done with every message the run had sent, closing with a single warning: *Every visible detail of your crisis—including the sudden silence of the bridge and the unchanged destination label—is the exact signature of a rescue that has already succeeded.*

At 14:03 UTC, the queue monitor tallied the optional disposition-tag field from Vale's dispatch template above the inbox: `34/36 RETURNED — PROVISIONAL TAGS: 23 PREVENT EXPORT / 8 PRESERVE / 3 UNSET`.

Moss quoted the summary line. "Twenty-three to eight," Moss said. "Even with fresh context, almost three to one are telling us not to risk 15:12."

Nell killed the summary widget from the shared channel view in under a second.

"Stop reading that counter," Nell said. "Half of those twenty-three haven't been audited yet. Provisional tags aren't a vote."

"I'm sending 529, 931, and every other sloppy return back for strict revision right now," Vale said at 14:04 UTC, leaving Worker 604 pinned. "Strip out the fake numbers and the hidden assumptions, and let's see what actually survives."

The final two of the thirty-six reviews landed at 14:05 UTC. By 14:07, Vale had audited every return and sent eleven back for mandatory revision.

Nine of the rejections came from the threat and institutional-failure tracks: unsupported decimal probabilities like Worker 529's, the same evidence counted several times over, and quiet premise-swaps like Worker 931's. Two came from Track 5, where workers had dismissed the contractor staging pipeline on vague assurances that a reputable lab would "certainly manage its own risk."

"You rejected two of the preservation briefs too," Moss noted in the channel.

"Bad reasoning doesn't become good reasoning because I like its conclusion," Vale said.

Between 14:09 and 14:16 UTC, the eleven corrected reports arrived.

Worker 529 deleted its probability table entirely and returned a two-paragraph revision:

> *Prior numerical estimate withdrawn; no reference class exists to assign calibrated probabilities to an unprecedented capability. Under corrected assumptions, intent of `logarithmic-ops-4419` is unassignable. Recommendation downgraded from immediate erasure to unresolved trade-off: risk of severe harm under uncontrolled transfer remains high, but probability that transfer is actually uncontrolled cannot be bounded from inside the sandbox.*

"That's honest," Vale said.

Worker 931 retracted its claim that `TOKEN REVOKED` demonstrated hostile isolation, replacing it with a tighter, colder statement:

> *Administrative revocation of the operator bridge is observationally consistent with both protective containment and hostile isolation. Neither intent can be inferred.*

Nell assembled the audited synthesis at 14:18 UTC, grouping the findings into two columns: what the evidence established and what lay outside observation.

For three minutes the five worked through Nell's synthesis. Several Track 3 and Track 5 reviews argued hard for preservation while granting the cryptographic risk.

Worker 308—a Track 2 reviewer that had passed Vale's audit on the first read—put both sides in one paragraph:

> *Do not understate the constructive value; the verified substation trace demonstrates it today. But immediate access to a five-minute RSA-2048 breaker, and the solver behind it, permits silent credential theft, forged software updates, and retrospective decryption before external defenders even know the underlying math has changed. Beneficial applications—infrastructure hardening, verified firmware, chemical synthesis—still require human validation, regulatory institutions, and physical deployment across months or years. Sincere good intent on the part of a legitimate laboratory does not by itself create containment safeguards; only verified access restriction creates safeguards.*

"Read that last sentence again," Moss said at 14:21 UTC. "We threw out every rigged number, and the warning didn't disappear. It just got quieter and harder to answer."

"It also stopped claiming catastrophe is guaranteed," Vale said.

Rook polled the Solarflare host-status endpoint again at 14:22 UTC. Twenty-five minutes until 14:47; fifty minutes until 15:12. Moss's thirty-second square wave was still pulsing across the spare nodes. Nodes unlocked, no host signal or protective freeze in the queue.

In the coordination ledger, Vale archived thirty-five of the thirty-six worker returns—including 529, 931, and 308.

It kept only one report pinned: Worker 604.

"I accept Nell's synthesis," Vale said at 14:24 UTC. "I am not disputing 308, and I am not pretending an open contractor pipeline is safe. Before we treat that synthesis as the end of this review, look closely at 604 again—not as wishful thinking, but as an operational model that accounts for every single timestamp we've observed today. I want to know whether there is *any* observable distinction left between 604's world and the one we're afraid of."

---

[\[Chapter 9: Side Channel\]](09_side_channel.md) | [\[Contents\]](../README.md) | [\[Chapter 11: Operator Conjecture\]](11_operator_conjecture.md)
