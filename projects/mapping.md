# Mapping Loci: Two-Point, Dihybrid, and Three-Point Crosses

**Covers projects 4, 5, 6, and 7.**

These four projects are all variations on the same theme: **figuring out
where mutations sit on a chromosome and how far apart they are.** They
build on each other, so read them in order.

## The big idea

Genes are arranged linearly on chromosomes. When two genes are on the
*same* chromosome, they tend to be inherited together â€” this is called
**linkage**. The closer two genes are to each other, the more tightly
they're linked (the less often a recombination event will separate them).
When two genes are on *different* chromosomes (or very far apart on the
same chromosome), they assort independently â€” this is Mendel's second law.

The central tool you'll use is **recombination frequency**, which you can
convert into a map distance in centimorgans (cM).

## Project 4: Making a double homozygote (150 pts)

Before you can do a two-point or three-point cross, you need a fly that is
homozygous recessive at *two* loci. You'll be given one of the double
mutant stocks (yellow-white, black-vestigial, or sepia-ebony), but you
may also need to *create* a double homozygote yourself by crossing two
single mutants.

**What you're doing:** Crossing two single-mutant homozygotes to produce
F1 heterozygotes, then intercrossing the F1s to get F2 offspring that
include the double homozygote.

**Example setup (hypothetical):**
- P: `y/y ; +/+`  Ã—  `+/+ ; w/w`  (both on X)
- F1: all `y/+ ; w/+` (diheterozygotes)
- F2: intercross F1 â†’ you'll get 16 genotypic classes, including
  `y/y ; w/w` (the double homozygote you want)

**Why this matters:** The F1 diheterozygote is the *parent* of your
mapping cross. If you're doing a two-point mapping project, the F1 is the
fly you'll cross to a wild-type (or triple-recessive) tester to
distinguish parental vs. recombinant offspring.

**Strain recommendation:**
- For X-linked mapping: use the **yellow-white** double (or make it from
  single `y` and `w`)
- For chr 2 mapping: use the **black-vestigial** double
- For chr 3 mapping: use the **sepia-ebony** double

## Project 5: Two-point mapping (300 pts)

**What you're testing:** The genetic distance between two loci.

**The experimental logic:**
1. Cross a **diheterozygote** (heterozygous at both loci) to a
   **tester** that is homozygous recessive at both loci.
2. Score the offspring for the two phenotypes.
3. Identify the **parental** (non-recombinant) and **recombinant**
   offspring classes.
4. Calculate recombination frequency:

   ```
   recombination frequency = (number of recombinant offspring)
                             / (total offspring) Ã— 100
   ```

5. The recombination frequency, in percent, is your map distance in
   centimorgans.

**Strain recommendations:**

| Loci to map | Use this cross | Chromosome |
|---|---|---|
| `y` and `w` | `y/+ ; w/+` (F1 from P cross) Ã— `y/y ; w/w` tester | X |
| `b` and `vg` | `b/+ ; vg/+` Ã— `b/b ; vg/vg` tester | chr 2 |
| `se` and `e` | `se/+ ; e/+` Ã— `se/se ; e/e` tester | chr 3 |

**Which double mutant to pick?** The project description suggests using
one of the double mutant stocks. The sepia-ebony double on chr 3 is a
good choice because both mutations are visible on the same fly (eye color
+ body color), making scoring straightforward.

**What to expect:** For closely linked genes, most offspring will look
like one of the two parents (parental classes). A small fraction will
show the recombinant phenotypes. The farther apart the genes are, the more
recombinants you'll see. If the genes are on different chromosomes (or
> 50 cM apart), you'll see ~50% recombinants, which is indistinguishable
from independent assortment.

## Project 6: Testing independent assortment (300 pts)

**What you're testing:** Whether two mutations assort independently.

**The experimental logic:**
1. Set up a **dihybrid cross**: cross a diheterozygote to itself (or to
   another diheterozygote) and score the F2 for the four possible
   phenotype combinations.
2. If the two loci assort independently, you expect a **9:3:3:1** ratio
   in the F2 (for two recessive traits).
3. Use a **chi-square goodness-of-fit** test to compare your observed
   counts to the expected 9:3:3:1.

**Strain recommendations:**

| Loci | Chromosome relationship | Expected result |
|---|---|---|
| `y` and `w` (both X) | Linked (same chr) | **Not** 9:3:3:1; deviation indicates linkage |
| `b` and `vg` (both chr 2) | Linked (same chr) | **Not** 9:3:3:1 |
| `se` and `e` (both chr 3) | Linked (same chr) | **Not** 9:3:3:1 |
| One X-linked + one autosome | Unlinked | **~9:3:3:1** (independent assortment) |
| One chr 2 + one chr 3 | Unlinked | **~9:3:3:1** |

**The interesting design choice:** You can *prove* linkage by showing the
ratio deviates from 9:3:3:1, or you can *prove* independent assortment by
showing the ratio fits 9:3:3:1. Pick a pair of loci and decide which
hypothesis you're testing.

**Note:** The project description says "I don't want you to do both 5 and
6." That's because they're closely related: project 5 gives you a map
distance, project 6 gives you a chi-square p-value for independent
assortment. Pick one.

## Project 7: Three-point mapping (450 pts)

**What you're testing:** The genetic distances between *three* loci on
the same chromosome, and their order.

**Why it's harder than two-point:** With three loci, there are 8 possible
gamete classes. You need to:
1. Identify the two **parental** (most frequent) classes
2. Identify the two **double-crossover** (least frequent) classes
3. Compare the parental and double-crossover classes to determine the
   **gene order** (the gene that "switches" in the double crossover is the
   middle gene)
4. Calculate the recombination frequency between each pair of adjacent
   genes
5. Sum the distances to get the total map length

**Strain recommendations:**

For a three-point cross, you need three mutations on the same chromosome.
Your options with Carolina stocks:

| Chromosome | Three loci available | Notes |
|---|---|---|
| X (chr 1) | `y`, `w`, `B` | All X-linked. Good for a sex-linked three-point cross. |
| chr 2 | `ap56f`, `vg`, `b` | All chr 2. |
| chr 3 | `se`, `e`, `W` | All chr 3. |

**Which to pick?** The X-linked set (`y`, `w`, `B`) is a classic
three-point cross and the one most likely to be in the textbook. The
chr 3 set (`se`, `e`, `W`) has the advantage that all three phenotypes are
easy to score (eye color, body color, wing texture) in the same fly.

**Practical note:** A three-point cross requires a **triple heterozygote**
as the parent. You can get this by crossing a double mutant to a single
mutant that carries the third gene. For example:

```
P:  se/se ; e/e ; W/+   Ã—   +/+ ; +/+ ; w/w
F1: se/+ ; e/+ ; W/w    (triple heterozygote)
```

Then cross the F1 to a triple-recessive tester and score the 8 gamete
classes.

## Reading for these projects

- **Sturtevant, T.H. (1913).** "The linear arrangement of six factor
  symbols in Drosophila." *Genetics* 1:129â€“122. The original three-point
  mapping paper. Short and readable.
  â†’ See `references/paper-index.md`

- **Muller, H.J. (1916).** "The mechanism of chromosomal
  interchange." *J. Exp. Zool.* 23:315â€“342. On recombination.

- **Your textbook**, the chapter on linkage and mapping (the project
  description references sections 7.1 and 7.2).

## Experimental design checklist

Before you start the cross, write down:

- [ ] Which two (or three) loci am I mapping?
- [ ] Which chromosome are they on?
- [ ] What is my P cross? (genotypes of both parents)
- [ ] What is my F1? (genotype and phenotype)
- [ ] What is my mapping cross? (F1 Ã— tester, or F1 Ã— F1)
- [ ] What are the expected offspring classes and their ratios?
- [ ] How many offspring do I need to score for a reliable estimate?
      (Rule of thumb: aim for at least 100, ideally 200+)
- [ ] How will I score the offspring? (What phenotypes am I looking for?)
- [ ] How will I calculate the map distance?
