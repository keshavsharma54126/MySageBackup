<!-- lh-notes updated:1796129789 written:1796429134 answers:11 -->
# Electronics from scratch: current, voltage, resistance and power — revision notes

## Concept map
- **Charge and current** — level 3/5 (shaky — only landed on the 5th attempt)
- **Voltage: energy per charge** — level 4/5 (secure)
- **Resistance and Ohm's law** — level 3/5 (introduced)
- **Power P = VI** — level 4/5 (secure)

## Concepts

### Charge and current
Current is a **rate**: how many coulombs pass a point each second. $1\text{ A} = 1\text{ C/s}$. A wire is already packed with loose electrons, so closing a switch doesn't send electrons to the far end — the *push* travels near light speed and every electron in the loop starts drifting at once (the hose that's already full of water).
*"as I = Q/t right basically the charge flowing per unit time"*
Worked: $0.02\text{ A}$ through an LED for $10\text{ s}$ $\rightarrow Q = 0.02 \times 10 = 0.2\text{ C}$.
$$Q = I \cdot t \qquad I = \frac{Q}{t}$$

### Voltage: energy per charge
Voltage is energy **per coulomb**, not an amount of energy and not stored charge. $1\text{ V} = 1\text{ J/C}$. A $9\text{ V}$ battery hands every coulomb passing through it $9\text{ J}$, which the charge then drops off wherever it flows (LED: light, resistor: heat). Battery mAh capacity is a separate number.
*"voltage is basically the electric potential difference between two poles of a battery and when charge flows through the battery it gains energy due to that potential difference"*
Worked: $0.2\text{ C}$ through an LED with $2\text{ V}$ across it: $E = 0.2 \times 2 = 0.4\text{ J}$.
$$V = \frac{E}{Q} \qquad E = QV$$

### Resistance and Ohm's law
The source sets the push (joules per coulomb); the **part** decides how much charge per second actually flows. High resistance = trickle, low resistance (plain wire) = flood, at the same voltage.
*"the resistance comes from the part itself"* — how much it opposes charge flowing through it, at a given voltage.
Worked: $9\text{ V}$ across $1\text{ k}\Omega$ $\rightarrow I = 9/1000 = 9\text{ mA}$.
$$V = I R \qquad I = \frac{V}{R} \qquad R = \frac{V}{I}$$

### Power P = VI
Power is energy per second — the rate, not the total. Two routes to the same number: total energy divided by total time, or (coulombs per second) × (joules per coulomb).
*"E = VIt ... E/t = W = VI = 2*0.02 = 0.04 W"*
Worked: resistor with $5\text{ V}$ across it and $0.1\text{ A}$ through it: $P = 5 \times 0.1 = 0.5\text{ W}$. Against a $0.25\text{ W}$ part that's 2× the rating → it overheats; use a $1\text{ W}$ part.
$$P = V I = I^2 R = \frac{V^2}{R} \qquad E = P t$$

## Mistakes you made
- **Electrons drift slowly yet the LED lights instantly** — answered "I don't know". Behind it: no model of the wire already being full of charge. Fix: the push propagates near light speed; the LED's own electrons were already there.
- **$2\text{ A}$ for $3\text{ s}$** — "I don't know". Behind it: current-as-rate not yet held, so no idea whether to multiply or divide. Fix: amps are coulombs *per second*, so multiply by seconds → $6\text{ C}$.
- **$0.5\text{ A}$ for $4\text{ s}$** — "I don't know". Fix: $Q = I t = 2\text{ C}$. Dividing ($0.125$) or flipping ($8$) both break the definition.
- **$0.02\text{ A}$ for $10\text{ s}$** — "I don't know" (asked three times; kept asking about the roadmap instead of attempting). Fix: $0.2\text{ C}$; $0.02\text{ C}$ alone is only the first second's worth.
- No ⚠️ confident errors: every miss was a refusal to answer, not a confident wrong model. Once you committed, you got $0.2\text{ C}$, $0.4\text{ J}$, $0.04\text{ W}$, $0.5\text{ W}$ overheating and the resistance answer all right.

## Test yourself
1. A wire carries $0.5\text{ A}$. How much charge passes one point in $8\text{ s}$?
2. An LED a metre from the switch lights the instant you close it, even though electrons drift under a millimetre per second. Explain how both are true.
3. A $12\text{ V}$ battery pushes $3\text{ C}$ through a lamp. How much energy does the lamp receive?
4. In one sentence: what does "$9\text{ V}$" tell you about each coulomb?
5. The same $9\text{ V}$ battery drives $1\text{ A}$ through part A and $1\text{ mA}$ through part B. Which has more resistance, and by roughly what factor? Give both resistances.
6. A resistor has $12\text{ V}$ across it and $0.05\text{ A}$ through it. Is a $0.25\text{ W}$ part adequate?
7. An LED has $2\text{ V}$ across it and $20\text{ mA}$ through it. What is its power dissipation?
8. Your LED runs $20\text{ mA}$ at $2\text{ V}$ and drops $0.4\text{ J}$ over $10\text{ s}$ — get its power both ways (from the energy total, and from $VI$).

## Answers
1. $Q = 0.5 \times 8 = 4\text{ C}$.
2. The wire is already full of loose electrons; the switch's push travels near light speed, so every electron in the loop — including the LED's — starts drifting at once.
3. $E = QV = 3 \times 12 = 36\text{ J}$.
4. Each coulomb gains (or loses) $9\text{ J}$ crossing it — energy per charge, not total energy or stored charge.
5. B, by $1000\times$: $R_A = 9/1 = 9\ \Omega$, $R_B = 9/0.001 = 9\text{ k}\Omega$.
6. $P = 12 \times 0.05 = 0.6\text{ W} > 0.25\text{ W}$ — no, it overheats; use a $1\text{ W}$ part.
7. $P = 2 \times 0.02 = 0.04\text{ W}$.
8. Energy route: $0.4\text{ J} / 10\text{ s} = 0.04\text{ W}$. Direct route: $P = VI = 2 \times 0.02 = 0.04\text{ W}$.
