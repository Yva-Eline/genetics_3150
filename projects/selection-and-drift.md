# Selection, Genetic Drift, and Environment (Projects 16, 17, 18, 21)

**Project 16: 400 pts. Project 17: +100 pts. Project 18: 700 pts.
Project 21: 400 pts.**

These four projects all involve tracking allele frequencies or
phenotype frequencies across generations under different conditions.
They share a common experimental framework: set up replicate vials,
score offspring each generation, and track how the frequency of a
particular allele changes.

## The common framework

1. **Choose a mutation** that has a known (or suspected) fitness effect.
2. **Set up replicate vials** with a known starting allele frequency
   (e.g., 50% heterozygotes, or a known ratio of mutant: wild-type).
3. **Score every offspring** in each generation for the phenotype of
   interest.
4. **Calculate the allele (or phenotype) frequency** each generation.
5. **Repeat for 3â€“6 generations** (depending on the project).
6. **Analyze** how the frequency changed and why.

## Project 16: Selective advantage or disadvantage (400 pts)

**Hypothesis:** A mutation imposes a selective advantage or
disadvantage (i.e., flies carrying the mutation have different
viability or fecundity than flies without it).

**Strain recommendations:**

| Mutation | Why it might have a fitness effect |
|---|---|
| `vg` (vestigial) | Can't fly â†’ harder to find food/mates â†’ likely disadvantage |
| `ap56f` (apterous) | No wings at all â†’ same as above, possibly worse |
| `W` (wrinkled) | Wrinkled wings â†’ impaired flight â†’ possible disadvantage |
| `y` (yellow) | Body color â†’ possible effect on mate choice or predation |
| `B` (bar) | Reduced eye size â†’ impaired vision â†’ possible disadvantage |

**Pick your mutation based on a hypothesis.** Don't just pick one
at random â€” think about *why* the mutation might affect fitness and
what prediction that gives you.

**Experimental design sketch:**
1. Set up vials with a known starting frequency of the mutant allele
   (e.g., cross `vg/+` Ã— `vg/+` to get a 1:2:1 ratio, or mix known
   numbers of mutant and wild-type flies).
2. Let them reproduce for 3â€“5 generations.
3. Each generation, score the phenotype of a sample of offspring.
4. Calculate the mutant allele frequency each generation.
5. Plot frequency vs. generation.
6. If the frequency declines, the mutation is disadvantageous. If it
   rises, it's advantageous. If it stays the same, it's neutral.

## Project 17: Estimating the selection coefficient (+100 pts)

**Extension of Project 16.** Once you've shown that the mutation's
frequency changes, estimate the **selection coefficient** `s`.

**How:**
- Track the allele frequency `p` (mutant) across generations
- If the mutation is **recessive** and disadvantageous with selection
  coefficient `s`:
  - In heterozygotes, the effect is masked (fitness = 1)
  - In homozygotes, fitness = 1 - s
  - The frequency change per generation is approximately:
    `Î”p â‰ˆ -s Ã— pÂ²(1-p) / (1 - s Ã— pÂ²)` (for small p, `Î”p â‰ˆ -s Ã— pÂ²`)
- If the mutation is **dominant** and disadvantageous:
  - Both heterozygotes and homozygotes are affected
  - `Î”p â‰ˆ -s Ã— p(1-p)`

**Practical approach:**
1. Calculate the observed `Î”p` each generation.
2. Compare to the expected `Î”p` for different values of `s`.
3. The `s` that best fits your data is your estimate.
4. You can do this by eye (try a few values) or with a simple
   optimization in R or Excel.

## Project 18: Environmental shift in selection (700 pts)

**The highest-value project in the list.**

**Hypothesis:** The selective advantage or disadvantage of a mutation
changes when the environment changes. Ideally, the mutation goes from
advantageous to disadvantageous (or vice versa) when you change the
environment.

**Why this is interesting:** This is the core of **frequency-dependent
selection** and **environment-dependent selection**, two of the main
mechanisms that maintain genetic variation in natural populations.

**Environmental variables you can change in a lab:**
- **Temperature:** 18Â°C vs. 25Â°C vs. 29Â°C (Drosophila develop at all
  three; 25Â°C is standard)
- **Food type/quantity:** Rich medium vs. lean medium
- **Population density:** High density vs. low density in the vial
- **Light cycle:** 12:12 vs. 18:6 light:dark

**Strain recommendations:**
- `vg` or `ap56f` (wingless) at different temperatures: Does the
  fitness cost of being unable to fly change with temperature? (At
  lower temperatures, flies move less, so the cost of no wings might
  be smaller.)
- `y` (yellow body) at different light cycles: Does body color matter
  more under certain light conditions?
- `B` (bar eyes) at different temperatures: Does impaired vision
  matter more when flies are more active (warmer)?

**Experimental design sketch:**
1. Choose your mutation and your two environments.
2. Set up replicate vials in EACH environment (e.g., 5 vials at 18Â°C
   and 5 vials at 29Â°C).
3. Start with the same initial allele frequency in both.
4. Track the allele frequency in both environments for 3â€“5
   generations.
5. Compare the trajectory in the two environments.
6. If the mutation rises in one environment and falls in the other,
   you've demonstrated environment-dependent selection.

**What makes this project worth 700 points:** It requires a
factorial design (mutation Ã— environment), larger sample sizes, more
generations, and a more sophisticated analysis (interaction term in a
statistical model).

## Project 21: Genetic drift in small vs. large populations (400 pts)

**Hypothesis:** Genetic drift (random change in allele frequency) is
stronger in small populations than in large populations.

**The classic experiment (inspired by Peter Buri, 1937â€“1945):**
Buri set up many replicate populations of Drosophila with a known
initial allele frequency (50:50 for a marker gene) and let them
reproduce for many generations. In small populations, the allele
frequency fluctuated wildly and often went to fixation (100%) or loss
(0%). In large populations, the frequency stayed close to 50%.

**Experimental design sketch:**
1. Choose a **visible marker** that is neutral (no fitness effect).
   Good candidates: `y` (yellow body â€” probably nearly neutral), `se`
   (sepia eyes â€” probably nearly neutral).
2. Set up two groups of replicate vials:
   - **Small populations:** 2â€“5 pairs per vial, 10â€“20 replicates
   - **Large populations:** 20â€“50 pairs per vial, 5â€“10 replicates
3. Start each vial with a known initial frequency (e.g., 50:50).
4. Each generation, transfer a fixed number of flies to fresh medium
   (bottleneck). Record the phenotype of each transferred fly.
5. Track the allele frequency in each replicate over 5â€“10 generations.
6. Compare the **variance** in allele frequency across replicates in
   the small vs. large group.

**What to look for:**
- Small populations: high variance, many lines fix or lose the allele
- Large populations: low variance, frequencies stay near the starting
  value
- The variance in small populations should be approximately 4Ã— the
  variance in large populations if the populations are 2Ã— the size
  (variance of drift âˆ 1/N)

**Caveat:** This is a long project (many generations) and requires many
replicates. Start early.

## Reading

- **Buri, P.W. (1956).** "Genical changes in populations of Drosophila
  pseudoobscura during migration in a laboratory environment."
  *Evolution* 10:131â€“157. The classic drift paper.
- **Wright, S. (1931).** "Evolution in Mendelian populations."
  *Genetics* 16:97â€“159. The theoretical foundation for drift.
- **Your textbook**, the chapter on genetic drift (the project
  description references chapter 25).
- **Keller, L.F. (2009).** "Inbreeding effects in wild populations."
  *Trends in Ecology & Evolution* 24:62â€“72. (Also relevant for the
  inbreeding projects.)
