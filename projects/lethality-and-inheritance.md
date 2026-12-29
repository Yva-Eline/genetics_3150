# Lethality and the Antennapedia Stock (Projects 11 and 22)

**Project 11: 350 points. Project 22: 500 points.**

## The Antennapedia stock

The `Antp` strain is one of the most interesting in your collection.
Key facts:

- **Phenotype:** Leg-like structures grow from the head where antennae
  should be. One of the most visually striking transformations in
  Drosophila.
- **Genotype:** `Antp(=[73b] ss[a] / TM3 sb[1]`
  - The `Antp` chromosome carries the antennapedia mutation plus the
    `ss` (spineless) marker
  - The `TM3` is a **balancer chromosome** that carries the `sb`
    (stubble) marker
  - The fly is a **heterozygote**: one `Antp` chromosome, one `TM3`
    balancer
- **Inheritance:** Dominant (one copy shows the phenotype)
- **Lethality:** Homozygous `Antp/Antp` dies. Homozygous `TM3/TM3`
  also dies (the balancer carries its own lethal). Only the
  heterozygote `Antp/TM3` survives.

## Project 11: Demonstrating lethality (350 pts)

**Hypothesis:** The `Antp` mutation is lethal when homozygous, while a
different mutation is not.

**Why this is interesting:** Most recessive mutations are not lethal
when homozygous â€” the fly just looks different. `Antp` is special
because the heterozygote is the *only* viable genotype. This is
maintained in the lab using the balancer chromosome.

**Experimental design:**

1. **For Antp:** Cross the `Antp/TM3` stock to itself.
   - Expected offspring genotypes: 1 `Antp/Antp` : 2 `Antp/TM3` : 1
     `TM3/TM3`
   - But: `Antp/Antp` dies and `TM3/TM3` dies. Only `Antp/TM3`
     survives.
   - So you should see **only** antennapedia flies (heterozygotes) in
     the next generation. No wild-type-looking flies, no
     "double-mutant" flies.
   - The fact that you *never* see a homozygous class is your evidence
     of lethality.

2. **For a non-lethal control:** Pick a recessive mutation that is NOT
   lethal (e.g., `vg` vestigial). Cross `vg/vg` Ã— `vg/vg` (or `vg/+`
   Ã— `vg/+`). You should see viable homozygous `vg/vg` offspring.
   This demonstrates that homozygosity is not inherently lethal â€” it's
   specific to `Antp`.

**What to score:**
- The ratio of phenotypes in the offspring
- The absence of any class that "should" be there but isn't
- For the control: the presence of the homozygous class

## Project 22: Unmasking Antennapedia (500 pts)

**Hypothesis:** The phenotypic effect of the `Antp` mutation is
partially suppressed by other mutations in the genetic background of
the Carolina stock. Outcrossing to a different genetic background will
"unmask" the full effect.

**Background:** The `Antp` stock from Carolina Scientific has been
maintained in a specific genetic background for many generations.
Other mutations in that background may suppress or modify the
antennapedia phenotype. By crossing the `Antp` chromosome into a
different genetic background, you can test whether the phenotype
changes.

**This is a multi-generation project.** It will take several rounds of
crossing. Talk to the lab coordinator (Claire Warren) before you start
â€” she is doing this project as well and can advise on the cross
strategy.

**General approach (discuss with Claire before finalizing):**

1. Cross `Antp/TM3` to a wild-type (or other marker) background.
2. Select F1 offspring that carry `Antp` (they'll show the phenotype).
3. Backcross the `Antp` carrier to the new background.
4. Repeat for several generations, each time the `Antp` chromosome is
   in a more "new" genetic background.
5. Compare the phenotype of `Antp` carriers across generations.

**What to look for:** Does the antennapedia phenotype become more
severe, milder, or change qualitatively as the genetic background
changes?

**Caveat:** This is the most open-ended project in the list. The
experimental design section of your report will be weighted heavily.
Spend time thinking through:
- How many generations do you need?
- How will you control for the genetic background?
- What's your sample size per generation?
- How will you quantify the phenotype (it's not just present/absent â€”
  you can score the number of leg segments, their length, etc.)

## Balancer chromosomes: what are they?

A **balancer chromosome** is a specially engineered chromosome that
prevents recombination and carries one or more recessive lethal
mutations. When you maintain a stock on a balancer:

- The fly is always a heterozygote (mutant chromosome / balancer)
- Homozygotes for either chromosome die
- Recombination between the two chromosomes is suppressed (the
  balancer carries inversions)
- The balancer carries visible markers (like `sb` stubble in TM3) so
  you can tell which chromosome a fly inherited

This is how geneticists maintain dominant lethal or recessive lethal
mutations indefinitely without losing them from the population.

## Reading

- **McGinnis, W. & Kimmel, C. (1979).** "The primary
  antennapedia mutation of Drosophila melanogaster converts
  antennal cells to leg cells." *Cell* 16:773â€“781. The classic paper
  on Antp.
- **Grbic, S. & McGinnis, W. (1994).** "Antennapedia is involved in
  the spatial regulation of leg and antenna development." *Development*
  120:1005â€“1016.
- **Your textbook**, the section on balancer chromosomes and lethal
  mutations.
