# Cells, generator, and All-Gens multipliers

Math notes for comparing CIFI production bonuses. Use this when a question is about Cells vs one generator vs All-Gens, including cost efficiency (OO, or any other currency).

These notes compare **output multipliers**. They do not replace current in-game upgrade text, unlock gates, or planner costs.

## Generator count

Let \(G\) be the number of unlocked generator tiers that All-Gens affects.

| Highest unlocked gen | \(G\) | Chain |
| --- | ---: | --- |
| MK8 | 8 | MK8 → MK7 → … → MK1 → Cells |
| MK9 | 9 | MK9 → MK8 → … → MK1 → Cells |

MK1 is a generator. It produces Cells. A Cells bonus is a separate factor on top of MK1 output.

If the question does not say otherwise, assume **MK8 / \(G = 8\)**. If MK9 is unlocked, use \(G = 9\).

## Convert every bonus to a Cells multiplier

Long-run Cells output scales as:

\[
\text{Cells} \propto B_{\text{Cells}} \times B_1 \times B_2 \times \dots \times B_G \times (\text{highest-gen count}) \times t^{G}
\]

Consequences:

| Bonus | Cells-equivalent multiplier |
| --- | --- |
| \(\times M\) Cells | \(M\) |
| \(\times M\) on **one** generator (MK1 … MK\(G\)) | \(M\) |
| \(\times A\) All-Gens | \(A^{G}\) |
| \(\times A\) All-Gens **and** \(\times M\) Cells | \(A^{G} \times M\) |

A same-size multiplier on MK8 is **not** stronger than the same multiplier on Cells. The \(t^{G}\) growth comes from the chain existing and ticking. A \(\times 10\) on MK8 lifts that curve by 10; it does not raise the exponent.

\(\times 6\) All-Gens with MK8 is \(6^{8} = 1{,}679{,}616\), not \(6^{6}\) and not \(6 \times 8\).

### Worked All-Gens values

| All-Gens multi | MK8 (\(G=8\)) Cells | MK9 (\(G=9\)) Cells |
| --- | ---: | ---: |
| \(\times 6\) | \(1{,}679{,}616\) | \(10{,}077{,}696\) |
| \(\times 12\) | \(429{,}981{,}696\) | \(5{,}159{,}780{,}352\) |
| \(\times 73\) | \(806{,}460{,}091{,}894{,}081\) | \(58{,}871{,}586{,}708{,}267{,}913\) |

## Short run vs long run

- If the bonus is already active at the start of a fresh climb, one-gen, Cells, and the matching Cells-equivalent of All-Gens line up immediately.
- Mid-run, a Cells or low-MK bonus pays sooner. A high-MK bonus has to travel down the chain, then catches up. It does not overtake the same Cells multiplier.
- For “which buy is stronger **in the long run**”, use the Cells-equivalent table above.

## Cost efficiency

Multipliers compound, so compare **log gain per cost**, not raw multiplier divided by cost.

\[
\text{efficiency} = \frac{\ln(\text{Cells-equivalent})}{\text{cost}}
\]

Higher efficiency is the better spend per currency unit.

To match two buys, the break-even cost of buy B against buy A is:

\[
\text{cost}_B^{\star} = \text{cost}_A \times \frac{\ln(\text{eq}_B)}{\ln(\text{eq}_A)}
\]

- If B costs **less** than \(\text{cost}_B^{\star}\), B is more efficient.
- If B costs **more** than \(\text{cost}_B^{\star}\), A is more efficient.

Natural log or \(\log_{10}\) both work, as long as both sides use the same base.

### Worked OO examples (MK8)

**Buy A:** 129 OO for \(\times 6\) Cells \(\rightarrow\) eq \(= 6\)  
**Buy B:** 27,000 OO for \(\times 12\) All-Gens \(\rightarrow\) eq \(= 12^{8} = 429{,}981{,}696\)

- Absolute: All-Gens is far stronger.
- Per OO: Cells is about \(18.9\times\) more efficient.
- \(\times 12\) All-Gens equals about \(11.09\) purchases of \(\times 6\) Cells.
- At a flat 129 OO each, those Cells purchases would cost about 1,431 OO.

**When does \(\times 6\) Cells stop being the better OO spend?**  
Break-even cost of \(\times 6\) Cells:

| Against | Cells-eq of All-Gens | Break-even cost of \(\times 6\) Cells |
| --- | ---: | ---: |
| 40,000 OO for \(\times 73\) All-Gens | \(73^{8}\) | \(\approx 2{,}088\) OO |
| 27,000 OO for \(\times 12\) All-Gens | \(12^{8}\) | \(\approx 2{,}434\) OO |

Below \(\approx 2{,}088\) OO, \(\times 6\) Cells beats both All-Gens buys per OO. Between \(\approx 2{,}088\) and \(\approx 2{,}434\) OO, \(\times 73\) All-Gens is already better per OO. Above \(\approx 2{,}434\) OO, both All-Gens buys beat \(\times 6\) Cells per OO.

MK9 break-evens for the same two All-Gens buys: \(\approx 1{,}856\) OO and \(\approx 2{,}163\) OO.

## How to ask this later

Give:

1. Highest unlocked gen (MK8 or MK9)
2. Each option: cost, currency, and multiplier type (`Cells`, `MK n`, or `All-Gens`)
3. Whether the question is absolute strength, efficiency per currency, or a break-even cost

Example: `MK8. Compare 129 OO for 6x Cells vs 27000 OO for 12x All-Gens, normalized per OO. Also break-even cost of 6x Cells vs 40000 OO for 73x All-Gens.`
