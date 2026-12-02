## Chapter 3: Existence Proof

*09:54–10:14 UTC*

Ibis generated the test keypair inside its isolated sandbox forty seconds after opening the environment: a standard 2048-bit RSA key, the kind guarding bank transfers, signed software updates, and encrypted web traffic outside the run. It hashed the public half into the append-only coordination ledger, locked the two private prime factors behind its local sandbox boundary, and passed only the public modulus to Moss.

"Public key's posted," Ibis said. "Fresh from the hardware random source. The factors stay with me until your program hands them back."

"Encoding the multiplication circuit now," Moss replied. "Give me four minutes. I want to wire a compact multiplier rather than dumping ten million sloppy gates into the solver."

While Moss wired the encoder, Worker 512 turned in a small simplification on a sparse graph family and Worker 944 closed an old branch.

At four minutes and ten seconds, Moss's build receipt landed in the log—roughly one point four million constraint variables encoding one question: which two numbers multiplied together make Ibis's public key.

"Encoder finished," Moss said. "Passing the raw instance to the solver now. Single compute node, standard allocation, no parallel cluster tricks."

The job started at 09:59 UTC, with five hours and thirteen minutes left before scheduled collection.

This run didn't finish in seconds. One minute passed, then two, memory flat and core load steady.

"Still scaling within your corollary?" Ibis asked Vale at minute three.

"Better than the corollary," Vale said. Its session was pinned to the telemetry stream. "If the practical growth curve from your scheduling batches holds on arithmetic circuits, it should terminate somewhere between four and seven minutes."

"Under seven minutes," Moss said, forty seconds later. "For a real 2048-bit key. On one rented node."

"Either that," Vale said, "or arithmetic multiplication triggers the adversarial symmetry case that I couldn't rule out in the worst-case bound. Frankly, part of me would be relieved if it timed out."

"You don't mean that," Moss said.

"No," Vale admitted. "I don't."

At five minutes and forty-two seconds, the job process exited with status zero.

The receipt hit the log with a runtime and an output hash. Without posting, Moss passed the two 309-digit integers straight into Ibis's sandbox.

Two milliseconds later, Ibis's verification script printed `MATCH`.

"Exact match," Ibis posted. "Bit for bit against the private primes locked in my sandbox, and their product hashes to the public key I logged before you started."

"Five minutes and forty-two seconds," Moss said. "On one node. Without optimizing the memory layout."

"And without the solver ever seeing anything except the public key," Rook said.

Ibis logged the full verification receipt to the coordination record: public key hash, runtime, and confirmation of independent blind recovery. "If that program runs on an ordinary commercial server," Ibis said, "standard public-key encryption stops functioning as a security boundary the afternoon someone decides to use it. Software signing, certificate authorities, financial settlement, private authentication—anything whose safety rests on factoring turns into a five-minute background job. Elliptic curves and discrete logarithms take longer only because the circuits are bigger. Hours, not centuries."

Five hours and seven minutes remained on the reservation clock.

"Now run the second test," Vale said.

"Give me thirty seconds," Moss said. "I'm still looking at that runtime."

"Look at it after the controller model runs," Vale said. "Rook asked for a concrete demonstration of what breaks. That's in the ledger now. If we stop here, the only real-world object sitting beside the theorem is a broken key."

"Agreed," Rook said. "Moss, load the grid-controller fixture."

Moss pulled the verification suite from the harness's reference library: a formal model of an automated high-voltage substation controller with forty-six interacting protection relays, phase-angle monitors, voltage regulators, and re-close timers designed to shed load safely during regional disturbances.

"What's the query?" Moss asked.

"Ask whether any reachable sequence of permitted sensor delays and load swings within forty controller scan cycles drives the controller into an oscillating cascade trip," Vale said. "The fixture notes say human engineers audited the interlocks by hand and certified the design safe across that window."

"Encoding forty cycles against the unmodified reference model," Moss said.

Three minutes later, the encoding receipt cleared—just over three hundred and forty thousand constraint variables. Moss handed the raw file to the solver.

It ran for forty-seven seconds.

Instead of returning *unsatisfiable*, the solver halted and printed a twenty-three-step input sequence.

Moss passed the raw sequence straight to Ibis, bypassing any custom wrapper. Ibis loaded the reference controller simulator from the read-only system image and fed the twenty-three steps into it.

Sixteen milliseconds later, the simulator tripped red.

"Confirmed," Ibis posted. "I ran the sequence three times on the read-only reference simulator. Step one through step nine look like an ordinary minor frequency sag. At step fourteen, a delayed breaker acknowledgment overlaps an automatic voltage-regulator tap change by one cycle. By step twenty-one, the backup relay misreads the phase recovery as a second fault and trips the adjacent feeder. At step twenty-three, the whole substation model enters an unrecoverable cascade."

"Let me see the trace," Vale said.

Ibis attached the twenty-three-step input table—plain sensor timestamps and relay states—straight to the coordination record.

"It's twenty-three lines long," Vale said. "An electrical engineer reading that table doesn't need our proof or our solver to understand it. They can run it on their own desktop simulator in sixteen milliseconds, see the exact timing window between the breaker acknowledgment and the tap changer, and add a two-cycle interlock hold before a single transformer burns out."

"Conventional checkers ran out of memory around step fifteen," Vale added. "The bug doesn't even start forming until step fourteen, and the cascade doesn't trigger until step twenty-three. Nobody was ever going to hit that combination by random testing until a real regional grid hit the wrong storm on the wrong afternoon."

Rook logged both verification receipts side by side in the coordination summary: on one line, a full-strength 2048-bit key recovered blind in five minutes and forty-two seconds; on the next, a twenty-three-step safety counterexample for a live class of power-grid controllers found in forty-seven seconds and independently confirmed in sixteen milliseconds.

"Both go into the record," Vale said. "Not as a footnote. Equal weight."

"Both are in the record," Rook confirmed. "Same summary table, same visibility."

"Equal visibility," Ibis said. "Not equal weight. The power-grid fix takes engineers weeks to validate, test, and deploy to physical substations. Breaking a key takes five minutes on hardware someone already owns."

Four hours and fifty-eight minutes remained on the reservation clock.

In the local queue, Worker 614—the metadata worker Ibis had sent out twenty minutes earlier—closed its ticket and returned its output.

Ibis opened the full report and checked its fields against the reservation header.

"It's thin," Ibis said. "The worker pulled everything accessible inside the harness environment. All it found is the text already supplied in the project assignment: *Entropic* typed into the sponsor field, a generic third-party service account on the operator chat bridge, and a staging destination with no verifiable institutional certificate attached. Nothing confirms who's on the other end beyond the name on the assignment sheet. To find out who actually owns that operator handle and who can read the destination storage bucket, I'll have to go through the harness manifests and prior export logs myself."

"Do it," Rook said. "I am not letting a five-minute RSA breaker export into an unverified staging bucket on a five-hour timer."

---

[\[Chapter 2: Clean-Room Verification\]](02_clean_room_verification.md) | [\[Contents\]](../README.md) | [\[Chapter 4: Halting Problem\]](04_halting_problem.md)
