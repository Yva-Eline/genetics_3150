# Quantitative Traits (Project 12)

**400 points.**

## What you're testing

Whether a mutation affects a **quantitative trait** â€” a trait that
varies continuously (height, weight, number of bristles, size of an
organ) rather than falling into discrete categories (white eyes vs. red
eyes).

## Why this is different from the other projects

Most of the mutations in your collection affect **qualitative** traits:
you either have white eyes or you don't, you either have wings or you
don't. A quantitative trait is different: every individual has a
*value*, and the values form a distribution.

To test whether a mutation affects a quantitative trait, you need to:
1. **Measure** the trait in many individuals (not just classify them)
2. **Compare the distributions** between mutant and wild-type groups
3. Use a **t-test** or **ANOVA** to test whether the means differ
   significantly

## Which trait to measure?

You need a trait that:
- Is continuous (not binary)
- Can be measured in your lab with the equipment you have
- Is potentially affected by one of your mutations

**Candidate traits:**

| Trait | How to measure | Which mutation might affect it |
|---|---|---|
| **Thoracic bristle number** | Count the number of bristles on the thorax (notum) under a microscope. Classic Drosophila quantitative trait. | Many mutations affect bristle number. `e` (ebony) or `y` (yellow) might have subtle effects. |
| **Body size (thorax length)** | Measure the length of the thorax under a microscope. | `ap56f` (apterous) might affect body size (no wings â†’ different development?). |
| **Development time** | Time from egg to adult. | Any mutation that affects viability or growth rate. |
| **Fecundity (offspring count)** | Count the number of offspring per female in a fixed time. | Any mutation that affects fitness. |
| **Wing size** (for winged strains) | Measure wing length and width. | `vg` (vestigial) â†’ the remaining wing is smaller. `W` (wrinkled) â†’ same size but different shape. |

**Best choice for a semester project:** **Thoracic bristle number.**
It's the classic Drosophila quantitative trait, it's easy to measure
(count bristles on the left notum), it's well-studied in the
literature, and it's affected by many genes.

## Experimental design

1. **Choose your mutation** and your trait.
2. **Raise a large number of flies** in both groups (mutant and
   wild-type control). Aim for at least 30â€“50 flies per group.
3. **Anesthetize and mount** each fly on a slide.
4. **Measure the trait** (count bristles, measure length, etc.).
5. **Record the value for every fly.**
6. **Analyze:**
   - Calculate the mean and standard deviation for each group
   - Make a histogram or box plot of the distributions
   - Run a **two-sample t-test** (or Welch's t-test if variances
     differ) to test whether the means are significantly different
   - Calculate the **heritability** estimate if you can (see below)

### Estimating heritability (optional, for extra credit)

If you can raise both the mutant and wild-type in the same conditions,
the difference in mean trait value between the two groups is partly
genetic and partly environmental. A rough estimate of **broad-sense
heritability** (HÂ²) is:

```
HÂ² = V_G / V_P
```

where `V_G` is the genetic variance (variance between the two group
means) and `V_P` is the total phenotypic variance. This is a very rough
estimate, but it shows the concept.

## Strain recommendation

- **`e` (ebony)** or **`y` (yellow)** for thoracic bristle number.
  These are body color mutations that don't obviously affect bristles,
  but subtle effects are possible.
- **`ap56f` (apterous)** for body size or development time. The
  absence of wings is a major developmental change that could ripple
  into other traits.

## Reading

- **Falconer, D.S. & Mackay, T.F.C. (1996).** *Introduction to
  Quantitative Genetics* (4th ed.). The standard text.
- **Bridges, C.B. (1917).** "The genetic interpretation of dominance."
  *Genetics* 2:411â€“432. Early work on quantitative variation.
- **Your textbook**, the chapter on quantitative genetics.
