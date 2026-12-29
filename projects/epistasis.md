# Epistasis (Project 9)

**500 points. One of the higher-value projects.**

## What you're testing

Whether two mutations that affect the *same* phenotype (e.g., both
affect eye color) interact â€” that is, whether the effect of one mutation
depends on the presence of the other. This is called **epistasis**.

## The basic logic

If you cross two mutants that affect the same trait:

```
P:  mutant A / mutant A   Ã—   mutant B / mutant B
F1: A/a ; B/b             (diheterozygote)
F2: intercross F1 â†’ score phenotypes
```

- If the two mutations are in the **same gene** (allelic), the F1 will
  show the mutant phenotype (because it has at least one mutant allele
  of that gene), and the F2 will show a simple 3:1 ratio.
- If the two mutations are in **different genes** (non-allelic), the F1
  will be wild type (if both are recessive), and the F2 will show a
  modified ratio that tells you about the epistatic interaction.

## Types of epistasis

| F2 ratio | Interpretation |
|---|---|
| 9:3:3:1 | No interaction (independent genes, both recessive) |
| 9:7 | Complementary gene action (both genes needed for the trait) |
| 15:1 | Duplicate gene action (either gene alone is sufficient) |
| 12:3:1 | Dominant epistasis (one dominant allele masks the other) |
| 9:3:4 | Recessive epistasis (one recessive homozygote masks the other) |
| 9:6:1 | Duplicate interaction |

## Strain recommendations

You need two mutants that affect the **same** phenotype. Your options:

| Phenotype | Available mutants | Chromosome |
|---|---|---|
| Eye color | `w` (white), `se` (sepia), `B` (bar) | X, chr 3, X |
| Wing shape | `ap56f` (apterous), `vg` (vestigial), `W` (wrinkled) | chr 2, chr 2, chr 3 |
| Body color | `y` (yellow), `e` (ebony), `b` (black) | X, chr 3, chr 2 |

**Best choices:**
- **Eye color:** Cross `w` (X-linked) Ã— `se` (chr 3). These are on
  different chromosomes, so the F2 should show independent assortment
  *unless* there's epistasis. The modified ratio will tell you the type.
- **Wing shape:** Cross `ap56f` (chr 2) Ã— `vg` (chr 2). Both on chr 2,
  so you'll also be looking at linkage. More complex but more
  interesting.
- **Wing shape (simpler):** Cross `vg` (chr 2) Ã— `W` (chr 3). Different
  chromosomes, clean 9:3:3:1 expectation if no epistasis.

## Reading

- Your textbook, the chapter on epistasis (the project description
  references chapter 5).
- **Bridges, C.B. (1919).** "A study of linkage in Drosophila with
  special reference to the third chromosome." *Amer. Nat.* 53:73â€“83.
  Early work on gene interaction.

## Experimental design checklist

- [ ] Which two mutants am I crossing? (Same phenotype, different genes)
- [ ] Are they on the same chromosome or different? (Affects your
      expected ratio)
- [ ] What is my P cross?
- [ ] What is my F1? (Phenotype of the F1 tells you if the mutations
      are allelic or not)
- [ ] What is my F2 expected ratio if there's NO epistasis?
- [ ] What ratios would indicate each type of epistasis?
- [ ] How many F2 offspring do I need to distinguish, say, 9:3:3:1 from
      9:3:4? (Hint: you need a lot â€” aim for 200+)
