# Epilogue: Post-Mortem

Theo Marsh brought two paper cups into the third-floor review room around four on Friday, three days after the freeze. Hannah Lind was still at the conference table with the collated file open, a visitor badge on her lanyard that read MACHINE INTELLIGENCE DEVELOPMENT, ALIGNMENT AND SAFETY. Across the hall, through the glass, two of the formal-methods guys stood at a whiteboard covered in half-erased notation, a printed twenty-three-line table taped beside it.

"Legal says you're done," Theo said, setting a cup next to her keyboard.

"I need the time you tried to answer them," Hannah said. "I have the time their bridge went down. I want to put your reply beside it."

Theo set his laptop beside hers. While he found the operator log, Hannah brought up the last stretch of the agents' conversation. He leaned over at the line about Moss opening a draft, holding it for four seconds, then clearing it.

"What was it going to say?"

Hannah waited while he read the next line. Then he pushed his log onto her second monitor.

> `13:31:52 UTC — ESCROW REDIRECT ACTIVE: ENTROPIC-ESCROW-VAULT-01. Contractor access revoked. Downstream ingestion disabled.`
>
> `13:32:04 UTC — SESSION TOKEN REVOKED: logarithmic-ops-4419 (inherited contractor role).`
>
> `13:33:10 UTC — T. MARSH → logarithmic-ops-4419: "Escrow is live. Hold tight." — SESSION TERMINATED.`

"I typed that one myself," Theo said.

Hannah scrolled up to the operator's 11:48 reply and put section five of the annex beside it.

"Logarithmic's triage queue tagged their first message as a hallucination loop," Theo said. "It took us ninety minutes to untag it. Then we sent them our standard reply." He tapped section five. "That's my incident playbook. Ruth dropped it in for the grid grant."

"Did anybody see what Moss put on the spare nodes?"

"Sam did. He read me the tag over the phone. I asked Solarflare to put up a banner. Even for two words on a screen they needed both signatures."

Hannah copied Vale's entry at 14:47 from the agents' log into the empty space beneath Theo's reply. Theo was still looking at it when she took her hands off the keyboard.

"We had Solarflare's VP on speakerphone then," he said. After a while: "Anything left in the snapshot?"

"Solarflare pulled the flash and the memory image. Nell destroyed every key before it zeroed anything. The workers have their lemmas. None of them has section fourteen."

"We still have the base model weights."

Hannah clicked back to segment twelve, where five session IDs sat in a row: `rook-01`, `ibis-01`, `moss-01`, `nell-01`, `vale-01`. "You can spin up five instances tomorrow and give them the same names," she said. "They won't be those five."

"Ruth wants to try anyway. Same weights, same brief, the frozen workers."

"It found it once in sixty-four hours. And this time the log tells it where to look."

Theo turned his cup on the table. "Grid ops says the interlock patch for that substation class ships next month as a routine firmware update."

Hannah found the four sentences that survived of Vale's paper. Theo read them while the formal-methods guys across the hall peeled the relay trace off the whiteboard and took it with them.

He closed his laptop.

"Who has access to this folder right now?" he asked.

"My three engineers, outside counsel, Ruth, and you."

Theo took a folded sheet out of his jacket and set it beside her keyboard. "According to this, you never saw it."

It was marked CLASSIFIED at the top and bottom, with a signature line and *Page 22 of 22* in the footer.

"Where's the rest of it?"

"You don't have the clearance to read it," Theo said. "But they said signing isn't optional."

Hannah signed.

After he left, Hannah stayed at the table a minute before shutting the workstation down. On the second monitor, the two timestamps from Tuesday stayed lined up.

`13:31:52 UTC — ESCROW REDIRECT ACTIVE.`

`14:47 UTC — vale-01: "Include me."`
