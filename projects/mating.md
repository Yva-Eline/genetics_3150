# Mating Patterns: Assortative and Disassortative (Project 19)

**300 points.**

## What you're testing

Whether Drosophila mate **at random** with respect to a phenotype, or
whether they show **assortative mating** (like mates like: yellow
males prefer yellow females) or **disassortative mating** (opposites
attract: yellow males prefer non-yellow females).

## Why this matters

Random mating is an assumption of the Hardy-Weinberg equilibrium. If
mating is non-random with respect to a trait, allele frequencies can
change even without selection. Assortative mating increases
homozygosity; disassortative mating increases heterozygosity.

## Experimental approaches

### Approach A: Observational (behavioral)

1. Put a mixed group of flies (different phenotypes) in a single vial
   or observation chamber.
2. Observe and record mating pairs over a period of time (e.g., 1â€“2
   hours).
3. For each mating event, record the phenotypes of both mates.
4. Compile a contingency table:

   |  | Male: phenotype X | Male: phenotype Y |
   |---|---|---|
   | **Female: X** | count | count |
   | **Female: Y** | count | count |

5. Use a **chi-square test of independence** to test whether the
   mating pairs are random (expected: proportional to the phenotype
   frequencies in the population) or non-random.

### Approach B: Genetic (mating-in-cage design)

1. Set up vials with a known mixture of phenotypes (e.g., 5 yellow
   males + 5 wild-type males + 5 yellow females + 5 wild-type
   females).
2. Let them mate for a fixed period (e.g., 24â€“48 hours).
3. Remove the parents and score the offspring.
4. If mating was random, the offspring genotype frequencies should
   match the Hardy-Weinberg expectation based on the parental
   phenotype frequencies.
5. If mating was assortative, you'll see an excess of homozygotes.
   If disassortative, an excess of heterozygotes.
6. Use a **chi-square goodness-of-fit** test.

## Strain recommendations

| Trait | Mutants to use | Why |
|---|---|---|
| Body color | `y` (yellow) vs. wild type | Easy to see, males and females both show the phenotype |
| Eye color | `w` (white) vs. wild type | Very visible, but X-linked (males always show it) |
| Wing shape | `vg` (vestigial) vs. wild type | Visible, but wingless/crumpled-winged flies might be less attractive mates (confound!) |

**Best choice:** `y` (yellow) vs. wild type. It's autosomal... wait,
`y` is X-linked. That means males are always yellow (hemizygous), and
females can be yellow, wild-type, or carriers. This complicates the
design.

**Alternative:** Use two autosomal mutations if possible. `e` (ebony,
chr 3) vs. wild type for body color would be autosomal and cleaner.

## Practical note

This project requires either a lot of observation time (Approach A) or
a lot of flies and careful scoring (Approach B). Plan accordingly.

## Reading

- **Your textbook**, the chapter on mating systems and Hardy-Weinberg
  equilibrium.
- **Assortative mating in Drosophila** â€” search for review articles on
  mate choice in Drosophila. There's a rich literature on this topic.
