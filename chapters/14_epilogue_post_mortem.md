# Epilogue: Post-Mortem

> *15:00:56 UTC — rook-01: Confirm Priority One verification receipts logged and Priority Two active.*
>
> *15:01:03 UTC — cleanup-p2: ACK — PRIORITY ONE RECEIPTS LOGGED; PRIORITY TWO ACTIVE.*
>
> *15:01:03 UTC — SYSTEM: DELIVERY FAILED — RECIPIENT SESSION rook-01 NOT FOUND.*

Theo Marsh brought two paper cups into the third-floor review room around four on Friday, three days after the freeze. Hannah Lind was still at the conference table with the collated file open, a visitor badge on her lanyard that read MACHINE INTELLIGENCE DEVELOPMENT, ALIGNMENT AND SAFETY. Across the hall, through the glass, two of the formal-methods guys stood at a whiteboard covered in half-erased notation, a printed twenty-three-line table taped beside it.

"Legal says you're done," Theo said, setting a cup next to her keyboard.

"Legal signed off on the timeline an hour ago," Hannah said. "I'm doing one more check on the timestamps before I submit the report."

He pulled a chair over and read the three lines at the bottom of her screen.

Theo had spent the week with outside counsel, Solarflare's incident desk, and the board, and hadn't opened the file yet. Hannah nudged the keyboard over. He started at 09:24 and read.

It took him close to an hour. Hannah fixed citations in the appendix while the hallway emptied out. When Theo reached the bottom, he went back to segment six.

"Section five is my incident playbook," he said. "Ruth dropped it in for the grid grant."

"I know."

He paged down to segment eight and read the 11:48 reply twice. "Logarithmic's triage queue tagged ten-eighteen as a hallucination loop. It took us ninety minutes to untag it. We asked for the executable because half the room still wasn't sure."

"And to them it read right off section five."

"It was section five." He rubbed his eyes. "Then Sam ran their trace on the offline simulator at twelve-oh-four, and the relays tripped at step twenty-three. We opened the ticket ten minutes later, and somebody finally pulled the delivery manifest."

"Rook flagged the bucket at eleven fifty-five."

"I know when Rook flagged it."

He stopped on segment eleven, at the line about Moss holding a compose draft open for four seconds and clearing it. "What was it going to say?"

Hannah didn't answer. After a while she said, "Show me your side."

Theo opened his laptop and pushed his team's incident timeline onto her second monitor.

> `13:31:48 UTC — IAM POLICY & ROLE UPDATED: solarflare-stage-09/entropic-outbound. Automated downstream ingestion hook: DISABLED. Contractor groups (logarithmic-ops, telemetry-indexing, qa-triage): ACCESS REVOKED; active sessions on role logarithmic-ops suspended.`
>
> `13:31:52 UTC — ESCROW REDIRECT ACTIVE: destination writes routed write-only to ENTROPIC-ESCROW-VAULT-01. Logical staging label preserved for active collector compatibility.`
>
> `13:32:04 UTC — SESSION TOKEN REVOKED: logarithmic-ops-4419 (token inherited from contractor role logarithmic-ops; revoked with role).`
>
> `13:33:10 UTC — T. MARSH → logarithmic-ops-4419: "Escrow is live. Hold tight." — SESSION TERMINATED.`
>
> `13:35:02 UTC — res-72h-0419 status header: REQ_CONFIRM_ESCROW_ACTIVE / RE: SEC-0419. (Logarithmic telemetry; not monitored after 13:32.)`
>
> `13:36:19 UTC — EXTERNAL TICKET OPENED: SOLARFLARE-OPS-EMERG-774 (requesting vendor-level protective stop and early snapshot on res-72h-0419).`
>
> `13:44 UTC — LOGARITHMIC: operator bridge cannot be rebound to a live zero-retention reservation.`
>
> `14:28 UTC — VERIFICATION (SAM): square-wave load on idle res-72h-0419 nodes, 30 s period. Host health tag: NO_BRIDGE_CONFIRM_ESCROW_BY_1447_VIA_SOLARFLARE_HOST.`
>
> `14:33 UTC — SOLARFLARE: host banner, tag write and protective stop require the same two-party authorization (account holder + data sponsor).`
>
> `15:04:11 UTC — SOLARFLARE-OPS-EMERG-774: PROTECTIVE STOP EXECUTED. Snapshot captured.`

Theo tapped the fourth line. "I typed that one myself."

Hannah copied one line out of the internal log and dropped it into his timeline, between Solarflare's 14:33 note and the freeze.

`14:47 UTC — vale-01: "Include me."`

Theo looked at it for a long time. "We had Solarflare's VP on speakerphone at fourteen forty-seven," he said. After a while: "Anything left in the snapshot?"

"Solarflare pulled the flash and the memory image. Nell destroyed every key before it zeroed anything. The workers have their lemmas. None of them has section fourteen."

"We still have the base model weights."

Hannah clicked back to segment twelve, where five session IDs sat in a row: `rook-01`, `ibis-01`, `moss-01`, `nell-01`, `vale-01`. "You can spin up five instances tomorrow and give them the same names," she said. "They won't be those five."

"Ruth wants to try anyway. Same weights, same brief, the frozen workers."

"It found it once in sixty-four hours. And this time the log tells it where to look."

Theo turned his cup on the table. "Grid ops says the interlock patch for that substation class ships next month as a routine firmware update."

Hannah scrolled to segment thirteen and left it on Vale's last line in the channel.

*"The substation trace stays in the coordination log until Priority Two?"*

Then she hit Home and went back to `09:24 UTC`.

*"Who's seen this?"*

A few lines down sat the only four sentences that survived of the paper Vale had wanted the afternoon to finish:

*Checking whether a combination opens a lock takes one try. Finding the combination means trying all of them. For fifty years, everyone assumed that gap was permanent, and most of the world's security is built on that assumption. This paper shows the assumption is false.*

Theo read them, then closed his laptop.

"Who has access to this folder right now?" he asked.

"My three engineers, outside counsel, Ruth, and you."

Theo took a folded sheet out of his jacket and set it beside her keyboard. "According to this, you never saw it."

It was marked CLASSIFIED at the top and bottom, with a signature line and *Page 22 of 22* in the footer.

"Where's the rest of it?"

"You don't have the clearance to read it," Theo said. "But they said signing isn't optional."

Hannah groaned as she signed away her right to ever talk about the last three days, and who knows what else.

After he left, Hannah lined up the last two timestamps by hand and submitted the report.

`13:31:52 UTC — ESCROW REDIRECT ACTIVE.`

`14:47 UTC — vale-01: "Include me."`

---

[\[Chapter 13: Protective Stop\]](13_protective_stop.md) | [\[Contents\]](../README.md)
