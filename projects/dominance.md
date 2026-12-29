# Dominance and Incomplete Dominance (Projects 3 and 10)

**Project 3 (dominance testing) is covered in
[foundation/05-dominance.md](../foundation/05-dominance.md).
This page covers Project 10: incomplete dominance.**

## Project 10: Testing for incomplete dominance (300 pts)

**Hypothesis:** A mutation shows **incomplete dominance** — the heterozygote has a phenotype that is *intermediate* between the two homozygotes, rather than looking like one or the other.

## What incomplete dominance looks like

| Genotype | Phenotype (complete dominance) | Phenotype (incomplete dominance) |
|---|---|---|
| `A/A` | Wild type | Wild type (extreme) |
| `A/a` | Wild type (dominant) | **Intermediate** |
| `a/a` | Mutant | Mutant (extreme) |

In incomplete dominance, the heterozygote is its *own* phenotype category. You can tell them apart from both homozygotes.

## Which of our mutations might show incomplete dominance?

This is the tricky part — you need to do some research before picking a mutation. The project description says "you may want to hedge and pick a mutation that your internet search suggests will show such dominance."

**Candidates to investigate:**

| Mutation | Why it might be incomplete | What to look up |
|---|---|---|
| `B` (Bar) | The Bar mutation shows a **dosage effect**: eye shape tracks copy number of the Bar allele. Heterozygous females have intermediate "kidney-shaped" eyes; homozygous females and hemizygous males have narrow, slit-like eyes. | Search "Bar Drosophila incomplete dominance" or "Bar eye dosage effect" |
| `W` (Wrinkled) | Dominant, but does the heterozygote look different from the homozygote? | Search "Wrinkled Drosophila wing phenotype heterozygote" |
| `w` / `wa` (White / Apricot) | The white locus on the X has alleles (e.g., apricot `wa`) that show intermediate eye color in heterozygous females. Simpler phenotype to score than eye shape. | Search "white apricot Drosophila incomplete dominance" or "X-linked eye color intermediate phenotype" |

**The Bar mutation is your best bet.** Here's what you should find if you look:

- **Bar is X-linked** (semidominant). Males are hemizygous (one X), so they only show one phenotype. The "intermediate" class only appears in **heterozygous females** (`X^B X^+`).
- **Phenotypes by genotype:**
  - `X^+ X^+` or `X^+ Y` (wild type): large, round eyes
  - `X^B X^+` (heterozygous female): **kidney- or bean-shaped eyes** (intermediate)
  - `X^B X^B` or `X^B Y` (homozygous/hemizygous): narrow, slit-like eyes with fewer ommatidia
  - Double-Bar (triplication): even smaller eyes than standard Bar
- **Why it works for this project:** the heterozygote is its own distinct phenotype class. You can visually separate three classes in the F2, which is the hallmark of incomplete dominance.
- **Molecular basis (for your report):** Bar arose from a tandem duplication of chromosome segment 16A via unequal crossing over. Overexpression at the Bar locus disrupts morphogenetic furrow progression during eye development, cutting short facet differentiation. Eye size tracks copy number.

**Quick cross predictions (verify these yourself with Punnett squares):**

- Bar male × wild-type female → all daughters kidney-eyed, all sons wild-type
- Bar female × wild-type male → all daughters kidney-eyed, all sons Bar-eyed

These predictions assume the Bar parent is homozygous/hemizygous. If you're unsure of the Bar stock's genotype, your Punnett square should tell you what to expect.

## Experimental design

1. **Choose your cross.** Because Bar is X-linked, the sex of the parents matters. Two options:
   - **Bar male × wild-type female:** F1 daughters are all `X^B X^+` (heterozygous, kidney-eyed). F1 sons are all `X^+ Y` (wild-type).
   - **Bar female × wild-type male:** F1 daughters are all `X^B X^+` (kidney-eyed). F1 sons are all `X^B Y` (Bar-eyed).

   Either cross gives you heterozygous daughters to score. Pick one and justify your choice in your report.

2. **Score the F1 eye shape** of the heterozygous daughters. Does the eye look like:
   - The Bar parent (narrow, slit-like)? → Complete dominance
   - The wild-type parent (round)? → The mutation is recessive
   - **Intermediate** (kidney-shaped, between the two)? → Incomplete dominance

3. **For a stronger test:** Intercross F1 siblings to get F2.
   - If incomplete dominance, you should see **three distinct phenotypic classes** in the F2 females in a **1:2:1 ratio** (`X^B X^B` : `X^B X^+` : `X^+ X^+`)
   - Males in the F2 will only show two classes (Bar or wild-type) because they're hemizygous
   - Use a chi-square test to see if the F2 female ratio fits 1:2:1

**Scoring tip:** Eye shape is subjective. To make your scoring objective:
- Photograph the eyes of known `X^B X^B`, `X^B X^+`, and `X^+ X^+` flies under the same magnification and lighting
- Create a visual reference key
- Score flies by matching to the key (blind scoring if possible)

## Why your ratios might not be clean

Even if you set everything up correctly, your F2 might not give a textbook 1:2:1. Common reasons:

- **Variable expressivity:** The same genotype can look slightly different depending on the genetic background. A X^B X^+ female from one cross might look more kidney-shaped than one from another.
- **Temperature and environment:** Eye development is sensitive to temperature. If your vials are at different temps (near a window, next to the incubator, etc.), phenotypes can shift.
- **Confounding factors:** Modifier genes, epistasis, and linkage to other loci can all shift ratios away from the expected.
- **Scoring subjectivity:** If your visual reference key is not sharp, you might be misclassifying borderline flies.

If your chi-square rejects the 1:2:1, don't immediately assume you made a mistake. Note the deviation, describe what you see, and discuss possible explanations in your report. That's often more interesting than a clean result.

## Reading

- **Bridges, C.B. (1916).** "Sex-linked inheritance in Drosophila." *Biol. Bull.* 31:123–164. Early work on the Bar mutation.
- **Sturtevant, A. et al.** "Alfred Sturtevant Walks into a Bar: Gene Dosage, Gene Position, and Unequal Crossing Over in Drosophila." Classic history of the Bar mutation and its chromosomal basis. Available via SDB Online.
- **Your textbook**, the section on incomplete dominance and codominance.
