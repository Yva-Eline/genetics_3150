# Stats Quick-Reference

*All the statistical tests you'll use in this lab, with formulas and worked examples.*

## 1. Chi-Square Goodness-of-Fit

**Use when:** Testing whether your observed counts match an expected ratio (1:1 sex ratio, 3:1 dominant:recessive, 9:3:3:1 dihybrid, etc.)

### Formula

```
Ï‡Â² = Î£ [(Oáµ¢ - Eáµ¢)Â² / Eáµ¢]
```

Where:
- `Oáµ¢` = observed count in category i
- `Eáµ¢` = expected count in category i
- Sum over all categories

### Degrees of freedom

```
df = (number of categories) - 1
```

### Critical values (Î± = 0.05)

| df | Critical value |
|---|---|
| 1 | 3.841 |
| 2 | 5.991 |
| 3 | 7.815 |
| 4 | 9.488 |

### Worked example: 3:1 test

You cross two heterozygotes for a recessive trait and score 120 F2 offspring. You expect 90 dominant : 30 recessive (3:1).

Observed: 95 dominant, 25 recessive.

```
E_dominant = 90, E_recessive = 30

Ï‡Â² = [(95-90)Â²/90] + [(25-30)Â²/30]
   = [25/90] + [25/30]
   = 0.278 + 0.833
   = 1.111

df = 2 - 1 = 1
Critical value = 3.841

1.111 < 3.841 â†’ fail to reject Hâ‚€. Ratio is consistent with 3:1.
```

### Worked example: 9:3:3:1 test

Dihybrid cross, 200 F2 offspring. Expected: 112.5 : 37.5 : 37.5 : 12.5.

Observed: 108 : 42 : 35 : 15.

```
Ï‡Â² = [(108-112.5)Â²/112.5] + [(42-37.5)Â²/37.5] +
    [(35-37.5)Â²/37.5] + [(15-12.5)Â²/12.5]
   = [20.25/112.5] + [20.25/37.5] + [6.25/37.5] + [6.25/12.5]
   = 0.18 + 0.54 + 0.167 + 0.5
   = 1.387

df = 4 - 1 = 3
Critical value = 7.815

1.387 < 7.815 â†’ fail to reject Hâ‚€. Ratio is consistent with 9:3:3:1.
```

## 2. Recombination Frequency

**Use when:** Estimating map distance between two (or three) linked loci.

### Formula

```
recombination frequency (RF) = (number of recombinant offspring)
                               / (total offspring) Ã— 100

map distance (cM) = RF
```

### Worked example

You score 200 offspring from a mapping cross.
- 89 parental type A
- 87 parental type B
- 18 recombinant type 1
- 6 recombinant type 2

```
RF = (18 + 6) / 200 Ã— 100 = 24 / 200 Ã— 100 = 12 cM
```

The two loci are 12 cM apart.

### Confidence interval for RF

For large samples, the standard error of RF is approximately:

```
SE(RF) = âˆš[RF(1-RF) / N]
```

where RF is expressed as a proportion (0 to 1) and N is total offspring.

A 95% confidence interval is approximately:

```
RF Â± 1.96 Ã— SE(RF)
```

**Worked example:** RF = 0.12, N = 200

```
SE = âˆš[0.12 Ã— 0.88 / 200] = âˆš[0.1056/200] = âˆš0.000528 = 0.023
95% CI = 0.12 Â± 1.96 Ã— 0.023 = 0.12 Â± 0.045 = [0.075, 0.165]
```

So the map distance is 12 cM, with a 95% CI of 7.5 to 16.5 cM.

## 3. Estimating a Selection Coefficient

**Use when:** Project 17 (estimating s for a mutation that has a selective advantage or disadvantage).

### Basic setup

If you track the frequency of a mutant allele `m` vs. wild-type `+` across generations:

- Let `p` = frequency of `m`
- Let `q` = frequency of `+` = 1 - p
- Let `w_mm`, `w_m+`, `w_++` be the relative fitnesses of the three genotypes

The change in allele frequency per generation is:

```
Î”p = p(1-p) [w_m+ - w_++] / wÌ„   (for a recessive mutant)
```

where `wÌ„` is the mean fitness of the population.

For a **dominant** mutation with selection coefficient `s` (where the mutant has fitness `1-s` relative to wild type):

```
Î”p â‰ˆ -s Ã— p(1-p)   (when s is small)
```

### Practical approach

1. Set up vials with known initial allele frequencies (e.g., 50:50 heterozygotes).
2. Score the phenotype of every offspring in each generation.
3. Calculate the allele frequency each generation.
4. Plot frequency vs. generation number.
5. If the mutation is disadvantageous, its frequency should decline. The rate of decline tells you `s`.

## 4. Fisher's Exact Test (alternative to chi-square for small samples)

**Use when:** Your expected counts are too small for the chi-square approximation to be valid (any expected count < 5).

Fisher's exact test computes the exact probability of observing your contingency table (or a more extreme one) under the null hypothesis. Most statistical software (R, Python, Excel) can do this. In R:

```r
fisher.test(matrix(c(obs_a, obs_b, obs_c, obs_d), nrow=2))
```

You rarely need this in this lab, but it's good to know it exists.

## 5. Choosing the right test

| Question | Test | df |
|---|---|---|
| Is my sex ratio 1:1? | Chi-square GOF | 1 |
| Is my F2 ratio 3:1? | Chi-square GOF | 1 |
| Is my F2 ratio 9:3:3:1? | Chi-square GOF | 3 |
| Are two loci linked? (RF significantly < 50%) | Chi-square GOF or z-test on RF | 1 |
| Has allele frequency changed across generations? | Chi-square GOF (per generation) or trend test | varies |
