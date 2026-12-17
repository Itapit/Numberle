# Numberle: a Wordle-style math game written in 8086 Assembly

**Guess the hidden equation in 5 tries.** Numberle takes the idea behind Wordle and swaps words for arithmetic: each guess is an 8-character equation like `9*4+2=38`, and every tile comes back colored to show how close you are.

The whole game, including graphics, mouse input, input validation, equation evaluation and randomness, is written from scratch in **~1,400 lines of x86 real-mode Assembly**, with no libraries and no high-level language. I built it in **10th grade (2022)** as my first real programming project.

<p align="center">
  <img src="docs/demo.gif" alt="Numberle gameplay demo: three guesses solving 96+9=105" width="640">
</p>

<p align="center">
  <img src="docs/rules.png" alt="Rules screen" width="32%">
  <img src="docs/gameplay.png" alt="Board with color-coded guesses" width="32%">
  <img src="docs/win.png" alt="Victory screen" width="32%">
</p>

<p align="center"><em>Captured from the real game running in DOSBox: the first guess shows 9 is right and + and = are misplaced, which narrows the answer to <code>96+9=105</code> by the third try.</em></p>

---

## Why this project is interesting

Writing a game in Assembly means there is nothing to lean on. Everything a game engine or standard library would normally hand you had to be built by hand:

| Problem | How it's solved in Numberle |
|---|---|
| Drawing the board | Switches the VGA card to **mode 13h** (320×200, 256 colors) and plots every pixel of every tile through BIOS `int 10h` |
| Mouse input | Talks to the mouse driver through **`int 33h`**, then hit-tests the click against hand-computed button rectangles |
| Parsing a guess | Validates the 8 characters: no operator at the start or end, no two operators in a row, exactly one `=`, no division by zero |
| Evaluating math | Converts digit sequences into 16-bit numbers and evaluates up to two operations left to right with `add`, `sub`, `mul` and `div` |
| Scoring | Compares the guess to the secret equation and colors each tile green, yellow or gray |
| Randomness | Seeds from the **BIOS tick counter** at `0040:006C` to pick one of 16 built-in equations |
| Timing | Builds a delay routine on the same 55 ms BIOS clock tick to debounce clicks |

It also uses a structured, procedural design: about 15 procedures that pass arguments on the stack using `bp`-based stack frames and clean up with `ret n`.

---

## How to play

1. Read the rules on the start screen and press **Space**.
2. Click the on-screen **digit (0–9)** and **operator (+ − × ÷ =)** buttons to build an 8-character equation.
3. Click **Enter** to submit. Click **Delete** to remove the last character.
4. Each tile changes color:
   - 🟩 **Green**: right character, right spot
   - 🟨 **Yellow**: the character is in the equation, but in a different spot
   - ⬛ **Dark gray**: the character isn't in the equation
5. Solve it within **5 guesses** to win. Then press **Y** to play again or **N** to quit.

### Equation rules

- Every guess must be a valid, true equation that is exactly 8 characters long.
- Operations are evaluated **left to right** (no order of operations).
- All numbers are positive integers, and division has no remainder.
- Exactly one `=`, with a single number on its right side.

Example answers: `9*4+2=38`, `12-4-2=6`, `99*4=396`.

---

## Tech stack

- **Language:** x86 Assembly (8086, 16-bit real mode), TASM *Ideal* syntax
- **Toolchain:** Turbo Assembler (TASM) and Turbo Linker (TLINK)
- **Runtime:** MS-DOS, run today in [DOSBox](https://www.dosbox.com/)
- **Interfaces used:** BIOS video (`int 10h`), keyboard (`int 16h`), DOS services (`int 21h`), mouse driver (`int 33h`), BIOS data area timer

---

## Running it

1. Install [DOSBox](https://www.dosbox.com/download.php?main=1).
2. Put `Numblere.asm` in a folder together with `TASM.EXE` and `TLINK.EXE`, then mount that folder in DOSBox:
   ```dos
   mount c C:\path\to\folder
   c:
   ```
3. Assemble, link and run:
   ```dos
   tasm Numblere.asm
   tlink Numblere.obj
   Numblere.exe
   ```

---

## Code tour

Everything lives in [`Numblere.asm`](Numblere.asm). The main procedures:

| Procedure | What it does |
|---|---|
| `Game_Starter` | Prints the welcome screen and rules |
| `The_Great_Reset` | Resets game state and picks a new secret equation |
| `RandomEq` | Chooses an equation using the BIOS tick counter |
| `printButtonsAndSlots` | Generic filled-rectangle drawer used for every tile and button |
| `PrintOutPutBoard`, `PrintInputRow1/2` | Draw the 5×8 guess grid and the on-screen keypad |
| `MouseInput` | Waits for a click, works out which button was hit and records the character |
| `PrintBoxOutput` | Draws a character into the next tile in the given color |
| `checkInputEq` | Validates the guess's structure |
| `calcEq` | Parses the numbers and checks that the equation is actually true |
| `checkEqplacement` | Scores the guess and colors each tile |
| `DoDelay` | Busy-waits a set number of 55 ms timer ticks |

---

## What I learned

This was the project where I learned how a computer actually works underneath higher-level languages: registers, memory segments, the stack and calling conventions, interrupts, and pixel-level graphics. Building a complete, playable game at that level, with input validation and real game logic, taught me to break a big problem into small procedures and to reason carefully about every byte of state.
