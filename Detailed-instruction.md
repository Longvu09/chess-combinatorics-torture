Combinatorics, Zach, and How Chess.com Refused to Save My Game 🐧

If the fastest checkmate in chess history takes just 2 moves (Fool's Mate—so short that Chess.com's anti-spam filter refuses to save it), this experiment explores the exact opposite extreme: maximizing game length until Chess.com's servers give up and return Link: https://www.chess.com/game/computer/undefined. 💀
The test subject is Zach (Elo 1). To legally sustain a match for thousands of moves without triggering either of FIDE's automatic draw mechanisms—the 50-move rule (50 consecutive moves without a capture or pawn push) and Threefold Repetition—the 64-square board was re-engineered into a closed-loop combinatorial and spatial-geometry engine.

1. Operation "Scorched Earth" via Cavalry 🐎

All heavy artillery (Queen, Rooks, Bishops) remains untouched on the back rank. Only the two Knights are deployed to clear the entire board of Black's pieces, leaving the Black King completely isolated before the Knights retreat to their starting squares (b1, g1).

• Technical Objective: Preserve all 8 pawns intact on the 2nd rank as a finite supply of "oxygen tanks" to reset the 50-move counter later on.

2. The 3rd-Rank Great Wall & Combinatorial Buffer (Breaking Chess960)

All 8 pawns are pushed simultaneously to the 3rd rank, solving two critical problems at once:

• Spatial Partitioning: A solid wall of 8 pawns on the 3rd rank controls every single square on the 4th rank. This splits the board into two independent zones, granting the Black King an unobstructed 32-square playground (ranks 5–8) to roam freely without risking accidental check or stalemate.

• State-Space Explosion (15-Puzzle Mechanics): Standard Chess960 is restricted by two rules (opposite-colored Bishops and King placed between the two Rooks). Here, the King-between-Rooks constraint is completely abolished—the White King can stand anywhere. The empty 2nd rank acts as a transit corridor (buffer), allowing the White King, Queen, Rooks, and Bishops to slide past one another and permute freely.

Mathematical Formulation of the Back-Rank State Space

Given 16 available squares across Ranks 1 and 2 (8 light squares and 8 dark squares) for the 8 primary pieces:

• Opposite-colored Bishops: \(8 \times 8 = 64\) valid placements.

• Remaining 6 pieces (1 King, 1 Queen, 2 identical Rooks, 2 identical Knights) across the remaining 14 squares:
\(N_{\text{states}}=64\times \frac{14!}{8!\times 2!\times 2!}=64\times 540,540=34,594,560\text{\ unique\ valid\ positions}\)
With over 34.5 million independent configurations confined strictly to the bottom two ranks, thousands of moves can be executed without ever repeating a board state.

3. Unidirectional "Sweep" Pawn Pushes & Pure Knight Promotions (=N) 🦄

Every 49.5th move of back-rank shuffling, a single pawn is advanced to reset the 50-move clock. Two strict protocols govern this phase:

Protocol A: Unidirectional Sweeping

Pawns are pushed one by one from the 3rd rank all the way to the 8th rank in a single sweep direction (e.g., from the h-file to the a-file):

• Resource Protection: A 1-Elo bot moves randomly. Pushing multiple pawns simultaneously leaves isolated pawns vulnerable to accidental capture, instantly wasting 5 reset cycles (~250 moves) and invalidating state calculations. Escorting one pawn at a time guarantees 100% cavalry protection.

• Contiguous Space Expansion (Anti-Stalemate): Sweeping from one flank expands Black's territory as a single contiguous block rather than punching isolated holes across the board, preventing accidental geometric traps while keeping the remaining 3rd-rank wall intact.

Protocol B: Mandatory Knight Promotion (=N)

Upon reaching the 8th rank, pawns must promote to a Knight and immediately retreat to ranks 1–3:

• Radius Suppression: Trapped along the bottom edge, a Knight's control radius shrinks from 8 squares down to 1–4 squares, never reaching the upper half of the board.

• Line-of-Sight Shielding: As the 3rd-rank pawn wall opens up, the resulting Knights acts as physical blockers directly in front of the Queen, Rooks and Bishops —intercepting long-range orthogonal and diagonal rays that would otherwise cause an accidental stalemate. Meanwhile, the White King and identical Knights continue permuting locally to generate billions of additional move sequences.

4. Empirical Post-Mortem (Two "Failed" Prototypes)

Attempt	Total Moves	Termination Cause	Root Cause Analysis
Game 1 (14/11/2026)
	1,437	Draw by Stalemate	A long-range ray slipped past the knight shield in the late phase, locking the Black King's escape squares.
Game 2 (15/11/2026)
	1,846	Draw by 50-Move Rule	Got too carried away shuffling knights on the back ranks and forgot 2 unpushed pawns on the a- and b-files, letting 50 moves slip by (~250 potential moves wasted). 💀

--Next-Objective: Deploy the refined protocol to surpass 2,400+ moves by utilizing every single pawn push, culminating in a forced checkmate (#) on the exact 50th move of the final cycle.
