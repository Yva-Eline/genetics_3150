# Testing Dominance vs. Recessive

**For Project 3: "For each of your mutant strains, demonstrate whether the mutation they carry is dominant or recessive."**

## The logic

A mutation is **dominant** if one copy of the mutant allele is enough to produce the mutant phenotype. It is **recessive** if you need two copies
(homozygous) to see the phenotype.

To test this, you need to make a **heterozygote** — a fly with one copy of the mutant allele and one copy of the wild-type allele — and see what
it looks like.

## The cross

For a putatively recessive mutation:

```
P:   mutant/mutant  x  wild-type/wild-type
F1:  all mutant/wild-type  (heterozygotes)
F2:  intercross F1 siblings (F1 male x F1 female)
```

- If the F1 flies look **wild type**, the mutation is **recessive**. The F2 intercross should give a ~3:1 wild-type:mutant ratio (autosomal) or a sex-dependent ratio (x-linked).
- If the F1 flies look **mutant**, the mutation is **dominant**. The F2 intercross will still be informative: if the parent was homozygous dominant, all F2 are mutant; if the parent was heterozygous, you'll see a ~3:1 mutant:wild-type ratio.

The F1 tells you dominant vs. recessive. The F2 confirms it and gives you a ratio to check against.

## Practical details

- Use **virgin females** of either your mutant or WT parents (choice is up to you)
- Record **the sex and mutation** of both parents - remember, the F1 outcome of
  x-linked crosses will depend on the parents 
- Use **at least 5 pairs** of parents to get a reasonable number of F1
  offspring.
- Score **at least 30 F1 flies** per cross to be confident in your
  call.
- Record the phenotype of *every* F1 fly, not just a few.
- If you see *both* phenotypes in the F1, stop and think: did you actually cross the right flies? Is one of your "homozygous" parents
  actually a heterozygote? Did you have a previously mated female?
- **Your starting vials:** For your first set of crosses, you will be given three vials (one wild-type and two mutant strains). We aren't starting you with any of the lethal strains or anything too extreme, so do not worry about the tricky stuff yet.
- **X-linked recessives:** If one of your mutant strains is x-linked (white-eye or yellow body), the choice of which parent carries the mutation will affect the F1 outcome. A male carrying an X-linked recessive will pass it to all daughters but no sons; a homozygous recessive female will pass it to all offspring. **Account for this when you choose your parents.**
- **Punnett squares:** Before you set up the cross, draw a Punnett square for your chosen parents and predict the F1 phenotypes (by sex, if x-linked). Include your Punnett square in your Rationale section.

## Strain-by-strain predictions (for you to verify)

| Mutant | Symbol | Predicted mode | Your job |
|---|---|---|---|
| Yellow | `y` | Recessive | Cross `y/y` × `+/+`, score F1 |
| White | `w` | Recessive | Cross `w/w` × `+/+`, score F1 |
| Bar* | `B` | Dominant | Cross `B/+` × `+/+`, score F1 |
| Apterous | `ap56f` | Recessive | Cross `ap/ap` × `+/+`, score F1 |
| Vestigial | `vg` | Recessive | Cross `vg/vg` × `+/+`, score F1 |
| Sepia | `se` | Recessive | Cross `se/se` × `+/+`, score F1 |
| Wrinkled* | `W` | Dominant | Cross `W/+` × `+/+`, score F1 |
| Ebony | `e` | Recessive | Cross `e/e` × `+/+`, score F1 |
| Antennapedia* | `Antp` | Dominant | See note below |

\* Not available for Projects 1-3. These strains are reserved for later projects.

**Note on Antennapedia:** The `Antp` stock is maintained on the TM3
balancer. The genotype is `Antp(=[73b] ss[a] / TM3 sb[1]`. The `Antp`
mutation is dominant, so heterozygotes show the phenotype. However,
homozygotes die (see Project 11). To test dominance, you can simply look
at the stock: the flies you're given *are* the heterozygotes (they carry
one `Antp` chromosome and one `TM3` balancer), and they show the
antennapedia phenotype. That's your demonstration.

## What to write in your report

For each strain:
1. The P cross you set up (genotypes of both parents)
2. The F1 phenotypes you observed (with counts)
3. The F2 phenotypes you observed (with counts, by sex if x-linked)
4. Your conclusion: dominant or recessive
5. A one-sentence explanation of *why* the cross tells you that
