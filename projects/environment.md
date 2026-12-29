# Temperature and Phenotype (Project 20)

**300 points.**

## What you're testing

Whether the **phenotype** conferred by a mutation changes with
**temperature**. This is a form of **phenotypic plasticity**: the same
genotype produces different phenotypes in different environments.

## Why this is interesting

Most of the time, a mutation has a consistent phenotype regardless of
environment. But some mutations are **temperature-sensitive**: the
protein they affect works normally at one temperature but malfunctions
at another. In *Drosophila*, the standard lab temperature is 25°C, but
flies develop normally at 18°C (slow) and 29°C (fast). Some mutations
that are invisible at 25°C show a phenotype at 29°C (or vice versa).

## Strain recommendations

| Mutation | Why it might be temperature-sensitive |
|---|---|
| `Antp` (antennapedia) | The transformation of antennae to legs is a developmental process. Temperature might affect the degree of transformation. |
| `B` (bar) | Eye development is temperature-sensitive in *Drosophila*. The bar phenotype might be more or less severe at different temperatures. |
| `vg` (vestigial) | Wing development involves tissue growth and folding. Temperature might affect the degree of shrinkage. |
| `W` (wrinkled) | The wrinkled phenotype is a membrane texture issue. Temperature might affect cuticle formation. |

**Best bet:** Do some internet research before picking. Search for
"[mutation name] Drosophila temperature sensitive" or "[mutation name]
Drosophila conditional phenotype." The project description
explicitly encourages this.

## Experimental design

1. **Choose your mutation** and your two (or three) temperatures.
2. **Research the critical developmental stage.** Not all temperature-sensitive phenotypes are expressed at the same stage. Some mutations affect larval growth, others affect pupal metamorphosis, and a few are temperature-sensitive lethals that only fail at a specific window. Search for your mutation plus "temperature sensitive" and "developmental stage" to figure out when the flies need to be at the target temperature. Bring your answer to the TA before you set up the cross.
3. **Mate the parents at room temperature (25°C).** Set up the cross as usual: virgin females + males, label the vial, and let them mate at room temperature. Do NOT put the mating vial in the incubator yet.
4. **Transfer larvae to the target temperature.** Once you see the first larvae, remove the parents (transfer them to a fresh vial at room temperature) and move the larval vial into the incubator at your target temperature (e.g., 18°C or 29°C).
5. **Monitor until mature pupae are visible.** Keep the vial at the target temperature. Once you see a good row of mature (dark brown) pupae, you can move the vial back to room temperature to let the adults eclose.
6. **Score the phenotype** of the eclosed adults.
7. **Compare across temperatures:**
   - Is the phenotype present at both temperatures?
   - Is it more severe at one temperature?
   - Is it present at one temperature but absent at the other?

**Why not just put the adults in the incubator?** For most temperature-sensitive mutations, the affected process happens during development (larval or pupal stage), not after the fly has eclosed. Rearing adults at a different temperature usually does not change the phenotype. The flies need to *develop* at the target temperature.

**Practical note:** Rearing flies at the temperature extremes (15°C or 30°C) for the entire lifecycle, including the mating phase, is difficult. Flies are less active and less fecund at the extremes, and larvae may not survive the full cycle. The protocol above (mate at room temp, transfer larvae to the target temp) is the approach that works best in this lab.

**Scoring tip:** If the phenotype is **qualitative** (present/absent), you can do a chi-square test on the proportion showing the phenotype at each temperature. If it's **quantitative** (degree of wing shrinkage, eye narrowness), measure it and do a t-test.

**Controls:** Always include a wild-type control at each temperature to make sure the temperature itself isn't causing the phenotype.

## Reading

- **Your textbook**, the chapter on gene-environment interaction.
- **Sturtevant, A.H. (1920s–1940s).** Various papers on
  temperature-sensitive mutations in *Drosophila*. Search
  "temperature sensitive Drosophila mutation" for reviews.
