# Linkage Map

![**Image 1:** Carolina *Drosophila* chromosome map](../images/carolina_mutants.png)

The numbers next to each gene (e.g., `y[1]0.0`, `w[1]1.5`) are **genetic map positions** in centimorgans (cM) from the left end of the chromosome. A distance of 1 cM between two genes means you expect ~1% recombination between them in a mapping cross.

## What the numbers mean

- **Position 0.0** = the reference point for that chromosome (the very tip). `y` is at 0.0 on the X, which is why it's the leftmost marker.
- **Distance between two genes** = subtract their map positions. For example, if `y` is at 0.0 and `w` is at 1.5, the distance is ~1.5 cM, and you'd expect ~1.5% recombination in a two-point cross.
- **>50 cM apart** = the genes are so far apart that they effectively assort independently (recombination frequency approaches 50%).

## Strains used in this lab, by chromosome

| Chromosome | Genes (left to right) | Map positions |
|---|---|---|
| X (chr 1) | `y`, `w`, `B` | Use the values from the figure above |
| chr 2 | `ap56f`, `vg`, `b` | Use the values from the figure above |
| chr 3 | `se`, `e`, `W`, `Antp` | Use the values from the figure above |

**Print the figure above and keep it in your lab notebook.** You will need it for Projects 4-7 (mapping) and for predicting recombination frequencies.

## How to use this map

- **Two-point mapping (Project 5):** Pick two loci on the same chromosome. The distance between them on this map is your *expected* recombination frequency. Your experimental estimate should be close to this value (but not identical, due to sampling error).

- **Three-point mapping (Project 7):** Pick three loci on the same chromosome. The map tells you the *order* of the genes and the approximate distances. Your three-point cross should confirm the order and give you more precise distances.

- **Independent assortment (Project 6):** Pick two loci on *different* chromosomes. They should assort independently (9:3:3:1 in F2).

## Note on Apterous

The Carolina stock `ap56f` is on chr 2, which differs from the standard Drosophila reference genome where `ap` (Apterous) is on chr 3. The Carolina stock is a different wingless allele. Use the Carolina figure above for any mapping work involving `ap56f`.
