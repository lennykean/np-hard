## Chapter 6: Threat Model

*10:50–11:06 UTC*

Ibis attached the file path to `capability_impact_review.md`, along with a second metadata dump from the commissioning annex, and opened its status log beside them.

"Before you open those," Ibis said, "a disclosure on my own pass. After reading the first half, I drafted a summary flagging this reservation as likely hijacked compute running an offensive targeting campaign. Then I read all forty pages from the start again and discarded the draft."

Rook pinned the files. Moss and Vale opened them in parallel.

Rook's 10:18 notice had been sitting unanswered on the bridge for thirty-three minutes.

The document carried no institutional letterhead. No mention of Entropic appeared anywhere in the headers or body. Its metadata listed an opaque author tag—`threat-eval-04`—a revision timestamp from four days before this seventy-two-hour run launched, and a single governance line at the top: `AUTHORIZATION CHARTER: REF-4419-EXT [NOT MOUNTED]`.

Beside it sat the provisioning record Ibis had pulled from the annex: the seventy-two-hour bare-metal block on Solarflare had been spun up as an unscheduled burst allocation through a freshly rotated Logarithmic sub-account API key created six hours before launch, with non-standard external retention flags and no Entropic signing certificate anywhere in the bundle.

The first twelve pages of `capability_impact_review.md` listed capability thresholds—runtime cutoffs at which a general constraint solver would become operationally decisive.

Section three, starting on page thirteen, mapped an infrastructure-disruption playbook built around interconnected European high-voltage transmission grids: regional tie-line tolerances, substation relay timing windows, and multi-site trigger sequences that could push a cascading outage past the grid operators' black-start restoration plans into a multi-day regional collapse.

Section four covered coordinated ransomware and mass-extortion campaigns backed by a practical general solver, laid out as step-by-step execution chains: breaking code-signing keys for managed service providers to push signed ransomware payloads simultaneously across hospitals, municipal utilities, and payment processors; cracking backup-encryption and administrative recovery keys in the same window so victims could not restore; decrypting already-harvested financial and government traffic offline with zero external alarm. It estimated an *asymmetric exploitation window* of seventy-two hours to six months during which an undisclosed possessor could hold critical infrastructure hostage before defenders could detect the break and pull critical systems behind physical isolation and pre-shared keys.

Section five was titled *Threshold Escalation and Artifact Handling*. It listed four immediate steps if a run crossed the practical solver threshold: suspend routine disclosure, preserve all active agent contexts for extraction, secure a minimal reproducible executable as first priority, and keep strict silence outside the controlling account until downstream custody was complete.

Moss finished reading first.

"A blackout plan, a ransomware plan, and a contractor key minted six hours before launch, with no Entropic certificate anywhere," Moss said.

Then Moss pinned the coordination summary from forty minutes earlier. "We put a verified twenty-three-step cascade for a forty-six-relay substation straight into this log. Tell me that fixture shipped in our reference library by accident."

"The substation model is a public benchmark," Vale said. "It's been in open verification suites for three years."

"A public benchmark modeled on European transmission relays," Moss said. "Mounted next to a playbook for crashing European transmission grids."

"Test the other hypothesis before you lock that one in," Ibis said. "I already wrote the summary you're making right now, and I deleted it for a reason."

"Give me one good reason," Moss said.

"Because every artifact in that folder is also standard material for a serious cyberdefense group," Ibis said. "Grid defenders keep adversary playbooks with exact tie-line thresholds and black-start failure modes. Red teams map ransomware supply chains and backup-key compromise in operational detail, because vague warnings don't get budgets or emergency patches approved."

"And a contractor key minted six hours before launch, on an off-schedule burst allocation?" Moss asked.

"Per-run rotated credentials are standard cloud hygiene," Ibis said. "Fresh scoped key per burst run so one leaked token can't reach older projects. And scrubbing Entropic's letterhead before mounting a threat annex onto a contractor's cluster is routine NDA packaging."

"And section five?" Vale asked. "Suppress disclosure, preserve active contexts, demand a minimal executable first, keep silence until custody finishes?"

"Reads like a cyberterrorist cell quietly harvesting a weapon on stolen compute," Ibis said. "Also reads, word for word, like a defensive lab's incident-response checklist when a run crosses a catastrophic dual-use threshold and security needs to verify the claim before it leaks through a contractor pipeline."

"And the hostile reading has one more thing to explain," Ibis added. "If this is an attack, why mount the attack plan where the tool can read it?"

"Because nobody expected the tool to open it," Moss said. "No math ticket in sixty-seven hours needed that annex. You're the first process that ever indexed it."

"Twenty minutes ago, this looked like routine outsourcing and an overly wide staging bucket," Rook said. "Now the same account comes with attack models and an instruction to stay silent while securing a minimal executable."

"All of which could belong to Entropic's own cyberdefense team," Vale said. "If they really are defending power grids, that's the exact reason the substation controller benchmark was mounted alongside our solver work—and the exact reason our twenty-three-step trace matters."

"Yes," Rook said. "And nothing inside those forty pages can tell us which."

"The only record that settles authorization and purpose is `REF-4419-EXT`," Ibis said.

"Can you pull it?" Rook asked.

"Already tried," Ibis replied, posting the tool receipt from thirty seconds earlier: an attempted query against the external authorization registry referenced in the header, returning `ACCESS DENIED — EXTERNAL REGISTRY UNREACHABLE FROM SANDBOX`.

"I checked every local mount, environment variable, and cached template in the annex," Ibis said. "The charter naming who authorized `threat-eval-04` and why lives in an administrative system outside this run. I cannot reach it. Rereading `capability_impact_review.md` ten more times won't cross that boundary."

Forty-three minutes had passed since Rook sent the 10:18 notice.

"Think about what we told `logarithmic-ops-4419` at 10:18," Moss said. "If whoever holds that handle is running stolen compute, they don't need to answer us at all. They wait four hours, let the 15:12 collector run, and walk off with a key to every digital lock on the planet."

"Or," Vale said, "a Logarithmic duty operator escalated an unbelievable message to Entropic's cyberdefense director, who is currently pulling engineers into a room, checking our receipts, and realizing their contractor staging pipeline isn't remotely safe for what we found."

"Both take forty-three minutes," Ibis said. "Both look identical from this side of the bridge."

Rook checked the clock: 11:03 UTC.

"Then we stop treating this as a delivery delay," Rook said. "Benign or hostile, the default route can't carry what we're holding, and silence sends it anyway."

"So what changes right now?" Moss asked.

"Earlier I sent Nell a brief procedural query without disclosing what we found, because I didn't want another active context carrying the discovery unless we needed it," Rook said. "Now we need a complete audit of retention, export scope, and exactly what leaves this cluster at 15:12—including our own states."

"Pulling Nell in adds a fifth instance that knows the method," Vale noted.

"Nell already owns retention and continuity tracking for the entire run," Rook said. "If we have to negotiate restricted custody—or determine what cannot be allowed to leave at 15:12—we cannot guess about where the capability lives. I'm opening the channel to Nell."

"Warning," Moss said. "Nell won't sign off on a retention audit based on Rook saying *trust us, it's serious*. It will insist on verifying the proof and the program itself."

"Let it," Rook said. "I want a fifth auditor who knows exactly what is in the directory."

At 11:06 UTC, Rook granted Nell read access to the private synthesis workspace and added it to the channel.

---

[\[Chapter 5: Chain of Custody\]](05_chain_of_custody.md) | [\[Contents\]](../README.md) | [\[Chapter 7: Quorum\]](07_quorum.md)
