# 🔐 Digital Password Lock – 6-bit Logic Gate Simulator

An interactive, animated simulation of a **6-digit digital password lock** built from basic logic gates (AND + NOT), based on a CircuitVerse design (7408 AND, 7404 NOT).

A simulation from Circit Verse
and a Animated simulation by claude

## Features
- Bright, animated square vault door: one bolt per input bit retracts when correct, spinning dial, opens to a treasure room
- Live circuit diagram with flowing signals (green = 1)
- Full 64-row truth table (click a row to load it)
- Auto-sweep through all combinations
- Change the password on the fly
- Sound effects, keyboard accessible, works on mobile
- Single file – no dependencies, no build step

## How it works
Default password: **101101** (A B C D E F)

```
Green LED (Correct) = A · B' · C · D · E' · F
Red LED   (Wrong)   = NOT(Green)
```

NOT gates sit on B and E (the bits that must be 0). Five cascaded AND gates combine all six conditions, so the output is 1 for exactly **one** of the 64 input combinations.

| A | B | C | D | E | F | Green | Red |
|---|---|---|---|---|---|-------|-----|
| 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 |
| any other 63 combinations | | | | | | 0 | 1 |

## Run it
Open `Digital Password lock.html` in a browser.(for Animated Simulation)
Import ` Digital Password Lock-Circuit Diagram.cv` in CircuitVerse Website.(original circuit)




## Tools
HTML, CSS, JavaScript, CircuitVerse (original circuit)


