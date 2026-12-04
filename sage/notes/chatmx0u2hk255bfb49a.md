<!-- lh-notes updated:1796129789 written:1796422393 answers:11 -->
# Electronics from scratch — roadmap, ESP32 kit, first circuit quantities — revision notes

## Concept map
- **Charge and current** — level 1/5 (foundation)
- **Voltage: energy per charge** — level 2/5 (core)
- **Resistance and Ohm's law** — level 2/5 (core)
- **Power $P = VI$** — level 2/5 (core)

## Concepts

### Charge and current
Current is a **rate**: charge flowing past a point per second, $I = Q/t$. A metal wire is already packed with loose electrons along its whole length, so closing a switch doesn't ship electrons to the LED — the *push* travels near light speed and every electron in the loop starts drifting at once. Drift speed is slow (well under a mm/s); the signal is fast.
Worked example: $2\text{ A}$ for $3\text{ s}$ → $Q = I\cdot t = 6\text{ C}$.
*"I = Q/t … then in 10 second q = 0.02 × 10 = 0.2 C"*

### Voltage: energy per charge
Voltage is **energy per unit charge**: $1\text{ V} = 1\text{ J/C}$. A $9\text{ V}$ battery gives every coulomb $9\text{ J}$, which is dropped off wherever the charge flows next (light in an LED, heat in a resistor). Stored charge (mAh) is a different number; current depends on what you connect.
Worked example: $0.2\text{ C}$ through an LED with $2\text{ V}$ across it → $E = QV = 0.4\text{ J}$.
*"voltage is basically the electric potential difference between two poles of a battery, and when charge flows through the battery it gains energy due to that potential difference"*

### Resistance and Ohm's law
The source sets the push (joules per coulomb); the **part** decides how much charge actually flows per second. That opposition is resistance: high resistance = trickle, low resistance = flood, at the same voltage. $V = IR$.
Worked example: $9\text{ V}$ across $1\text{ k}\Omega$ → $I = 9/1000 = 9\text{ mA}$.
*"the resistance comes from the part itself"*

### Power $P = VI$
Power is energy per **second**. Two equivalent routes: rate of charge × energy per charge ($P = VI$), or total energy ÷ time ($P = E/t$). A part's watt rating is the power it can dissipate — exceed it and it overheats.
Worked example: LED at $2\text{ V}$, $0.02\text{ A}$ → $P = 0.04\text{ W}$; or $0.4\text{ J}$ in $10\text{ s}$ = $0.04\text{ W}$.
*"P = VI = 5 × 0.1 = 0.5 W but the actual power it can take is 0.25 W but gets 0.5 W so it will overheat"*

## Mistakes you made
- **Why the LED lights instantly if electrons drift slowly** — answered "I don't know". No picture of charge already sitting in the wire; he treated current as electrons being delivered from the battery. Fix: the wire is full of free electrons; the push propagates near light speed and all of them drift at once.
- **Charge from current, $2\text{ A}$ for $3\text{ s}$** — answered "I don't know" (redirected to the roadmap instead of attempting). Fix: current is coulombs *per* second, so seconds multiply back out — $Q = I\cdot t$.
- **Charge, $0.5\text{ A}$ for $4\text{ s}$** — answered "I don't know". Fix: same relation, $Q = 2\text{ C}$.
- **Charge, $0.02\text{ A}$ ($20\text{ mA}$) for $10\text{ s}$** — answered "I don't know" three times running, each time steering back to roadmap/kit questions. Fix: $Q = I\cdot t = 0.2\text{ C}$ — which he then produced correctly at 100% confidence once he actually applied $I = Q/t$.

## Test yourself
1. Closing a switch lights an LED a metre away almost instantly, yet the electrons in the wire drift well under a millimetre per second. Explain how both are true.
2. A wire carries $0.5\text{ A}$ steadily for $4$ seconds. How much charge passes one point, and which way do you multiply or divide — and why?
3. A battery is labelled $9\text{ V}$. Say precisely what that means in joules per coulomb, and where that energy goes.
4. $0.2\text{ C}$ flows through an LED with $2\text{ V}$ across it. How much energy does the LED receive?
5. The same $9\text{ V}$ battery is connected to two different parts and different currents flow. What decides the current, and what is that property called?
6. A $9\text{ V}$ battery is across a $1\text{ k}\Omega$ resistor. What current flows?
7. An LED has $2\text{ V}$ across it and $0.02\text{ A}$ through it. Give its power two different ways and say why they agree.
8. A resistor rated $0.25\text{ W}$ has $5\text{ V}$ across it and $0.1\text{ A}$ through it. What happens, and what are your options?

## Answers
1. The wire is already full of free electrons everywhere, including inside the LED. The switch closes and the electric push spreads through the loop at near light speed, so every electron — including the LED's — starts drifting essentially at once.
2. $Q = I\cdot t = 0.5 \times 4 = 2\text{ C}$. Multiply, because amps are coulombs *per* second; dividing flips the definition.
3. Each coulomb that passes through the battery gains $9\text{ J}$ of energy; that energy is dropped off further round the circuit, e.g. as light in an LED or heat in a resistor.
4. $E = QV = 0.2 \times 2 = 0.4\text{ J}$.
5. The resistance of the part — how hard it makes it for charge to get through. High resistance, small current; low resistance (a plain wire), large current.
6. $I = V/R = 9/1000 = 9\text{ mA}$.
7. $P = VI = 2 \times 0.02 = 0.04\text{ W}$; or from $0.4\text{ J}$ over $10\text{ s}$, $E/t = 0.04\text{ W}$. They agree because $Q = It$, so $VI$ is energy per charge times charge per second.
8. $P = 5 \times 0.1 = 0.5\text{ W}$, double the $0.25\text{ W}$ rating, so it overheats. Use a $1\text{ W}$ part, or change the circuit so less power goes through it.
