# Inbreeding, Outbreeding, and Hybrid Vigour (Projects 13, 14, 15)

**400 points each (13 and 15); 200 points for the multi-strain
comparison (14).**

## The important caveat: our stocks are already inbred

Carolina Biological sells Drosophila as **inbred laboratory stocks**,
bred over many generations for phenotypic consistency. This means:

- Every stock you have is already inbred to some degree
- You cannot create a truly "outbred" population from these stocks
- The classical inbreeding depression experiment (progressive
  sibling-mating over many generations) is not feasible in a semester

**This does not mean you can't do a meaningful experiment.** It means
you need to frame your hypothesis carefully.

## Workable framings

### Option A: Hybrid vigour (heterosis) â€” Project 13

**Hypothesis:** F1 hybrids from crossing two different Carolina stocks
have higher fitness (viability, fecundity, development speed) than
either parental stock.

**Why this works with our stocks:** Even though each parent is an inbred
line, the F1 hybrid is outcrossed *relative to the parents*. You're
comparing "inbred P1" vs. "inbred P2" vs. "hybrid F1". This is the
standard way to test heterosis in lab populations.

**Experimental design sketch:**
1. Choose two Carolina stocks (e.g., wild type and `y`).
2. Set up three groups of vials:
   - Group 1: wild type Ã— wild type (self-cross / inbred line)
   - Group 2: `y` Ã— `y` (self-cross / inbred line)
   - Group 3: wild type Ã— `y` (hybrid cross)
3. In each group, use the same number of pairs (e.g., 5 pairs Ã— 10
   vials).
4. Score: number of offspring per vial, sex ratio, development time
   (egg to adult), or any fitness proxy you can measure.
5. Compare mean fitness across the three groups (t-test or ANOVA).

**What to look for:** If the F1 hybrid group has significantly higher
mean offspring count (or faster development) than either parental group,
that's evidence of hybrid vigour.

### Option B: Multi-strain comparison â€” Project 14

**Hypothesis:** The effect of outcrossing (hybrid vigour) is the same
across different strain pairs.

**Extension of Option A:** Instead of one cross, do 3â€“4 different strain
pairs and test whether the *magnitude* of the hybrid advantage is the
same for each pair. If it differs, that tells you something about which
combinations of genetic backgrounds are most compatible.

### Option C: Sibling vs. unrelated mating â€” Project 15

**Hypothesis:** Mating between close relatives (full siblings) produces
fewer viable offspring than mating between unrelated individuals (from
different stocks).

**Caveat:** This is the hardest of the three to do with Carolina stocks
because the "siblings" are already from an inbred line. The effect may
be small. However, you can frame it as: "Does inbreeding *within* an
inbred line (sibling mating) cause further fitness decline compared to
outcrossing *between* inbred lines?"

**Experimental design sketch:**
1. Raise a large number of F1 flies from a cross between two stocks.
2. Group 1: Mate full siblings (from the same vial) to each other.
3. Group 2: Mate unrelated F1s (from different vials, but same cross)
   to each other.
4. Score offspring viability.
5. Compare.

**Honest assessment:** The effect may be hard to detect in one semester
with limited sample sizes. If you attempt this project, be prepared to
discuss the power of your experiment in your report. A well-designed
experiment that doesn't detect a significant effect is still a
valid contribution â€” the key is that your experimental design section
shows you thought through the statistics.

## Reading

- **Falconer, D.S. & Mackay, T.F.C. (1996).** *Introduction to
  Quantitative Genetics* (4th ed.). The standard text on inbreeding
  depression and heterosis. (Not open access, but your library likely
  has it.)
- **Keller, L.F. (2009).** "Inbreeding effects in wild populations."
  *Trends in Ecology & Evolution* 24:62â€“72. Open access review.
  â†’ See `references/paper-index.md`
- **Charlesworth, D. & Charlesworth, B. (1987).** "Inbreeding
  depression and its evolutionary consequences." *Annual Review of
  Ecology and Systematics* 18:237â€“268.

## What to write in your report

- Your framing of the hypothesis (which option you chose and why)
- A clear statement of the limitation of using inbred Carolina stocks
- Your experimental design (groups, n, what you're measuring)
- Your statistical analysis plan (what test, what Î±, what effect size
  you'd consider meaningful)
- Your results and interpretation, including an honest discussion of
  power if the effect was not significant
