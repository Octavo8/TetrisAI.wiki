Note - the idea of creating an bot to play tetris using a genetic algorithm comes from Zingers-ZA

Check out the "Simplify" branch for the latest WIP. 

CURRENT STATUS: BOT MAKES RANDOM MOVES

The current encapsulation is sloppy. Suggest next thing to tackle is to refactor TetBrain to be a single AI, properly encapsulated and abstract the Population/Evolutionary code into a higher-level class (TetBrainPop?) This should allow for refactoring to fix the event-subscription issues with the current code.

Adding blocks that hit the bottom to the deadgrid is throwing an OOB exception 50% of the time. Suspect this has to do with when TetBrain moves the block, but needs investigation. That code should be bulletproof. (UNIT TESTING WOULD HAVE CAUGHT THIS)

Things to tackle (from my point of view)
- An objective way of scoring a finished game beyond simply lines cleared, as the AI will need to be able to improve in increments smaller than clearing a whole line. 
Deduct 1 point per empty tile in the deadgrid. Cleared line = some multiple of the worth of a full deadgrid.
- Rethink how the AI determines what to do.

What can the AI do in any given interval? Decide a single move, or decide where to place a block (sequence of moves)?
The only move that is of any consequence to the score/fitness is the final move before the block freezes and becomes part of the deadgrid, thus prior moves are inconsequential.

Assuming the AI decides a single move - a Move is a rotation (0,1,2,3) and a translation (left, right, no move).
The AI thus has 12 moves to choose from in any given interval. Choice is made by rating each move and picking the highest rated move (as rated by the AI according to a random algorithm).

What inputs does the AI have: The deadgrid + it's own piece

How does the AI decide to rate a move (i.e. what is the algorithm?)

Approach 1: Pure maths, as in my Evolution program, iterate over neurons which execute operations on memory spaces. Multiple neurons allows for multiple layers of processing. Not sure if this is a viable path to a proper Tetris AI.

Approach 2: Define characteristics which the AI can measure and attempt to improve (flatness?) This feels cheaty, because the AI is being given extra context (i.e. what is "flat")



 