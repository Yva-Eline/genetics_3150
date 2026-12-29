# Sex Ratio and Chi-Square Goodness of Fit

**For Project 2: "Determine whether the sex ratio of each population conforms to a 1:1 ratio of males to females."**

## The hypothesis

In *Drosophila*, sex is determined by the X:A ratio (number of X chromosomes to number of autosomal sets). Normal flies are XX (female)
or XY (male). If mating is random and there's no sex-linked lethality, you expect **1 male : 1 female** in the offspring.

Your null hypothesis (Hâ‚€): the sex ratio is 1:1.
Your alternative hypothesis (Hâ‚): the sex ratio is not 1:1.

## The chi-square goodness-of-fit test

The chi-square test compares your **observed** counts to your **expected** counts under the null hypothesis.

### Step-by-step

1. **Count** the males and females in your vial.
   - Let `O_male` = observed number of males
   - Let `O_female` = observed number of females
   - Let `N = O_male + O_female` = total

2. **Calculate expected counts** under Hâ‚€ (1:1 ratio):
   - `E_male = N / 2`
   - `E_female = N / 2`

3. **Calculate the chi-square statistic:**

   ```
   Ï‡Â² = Î£ [(O - E)Â² / E]
      = [(O_male - E_male)Â² / E_male] + [(O_female - E_female)Â² / E_female]
   ```

4. **Determine degrees of freedom:**
   - `df = (number of categories) - 1 = 2 - 1 = 1`

5. **Find the critical value** from a chi-square distribution table
   at `df = 1` and your chosen significance level (usually Î± = 0.05).
   - Critical value at df = 1, Î± = 0.05: **3.841**

![**Image 1:** Chi-square distribution table](../images/chi-square-distribution-table.png)


6. **Compare:**
   - If `Ï‡Â² < 3.841`: fail to reject Hâ‚€. The sex ratio is consistent
     with 1:1.
   - If `Ï‡Â² â‰¥ 3.841`: reject Hâ‚€. The sex ratio deviates significantly
     from 1:1.

### Worked example

You score 105 males and 95 females. N = 200.

```
E_male = E_female = 100

Ï‡Â² = [(105-100)Â²/100] + [(95-100)Â²/100]
   = [25/100] + [25/100]
   = 0.25 + 0.25
   = 0.50

df = 1, critical value = 3.841

0.50 < 3.841 â†’ fail to reject Hâ‚€. Sex ratio is consistent with 1:1.
```

### Common mistakes

- **Forgetting to use the total (N) to calculate expected counts.** The expected counts are based on *your* total, not some arbitrary number.
- **Using the wrong degrees of freedom.** For a 2-category test (male/female), df is always 1.
- **Confusing the chi-square test with a t-test.** You're testing a ratio/proportion, not a mean. Chi-square is correct here.
- **Not scoring enough flies.** With very small N (say, < 30), the chi-square approximation breaks down. Aim for at least 50â€“100
  offspring per vial.

## Why might the sex ratio deviate from 1:1?

- **Sex-linked lethal mutations:** If a mutant X chromosome carries a lethal allele, males (who are hemizygous for X) will die, skewing the
  ratio toward females.
- **Balancer chromosomes:** If you're working with a balanced stock (like Antennapedia on TM3), the balancer may affect viability
  differently in males vs. females.
- **Sampling error:** Small sample sizes can give you a skewed ratio by chance. This is exactly what the chi-square test tells you.
- **Incorrect sexing** Newly emerged flies and some phenotypes are more challenging to accurately sex. Confirm with your TA if you are unsure, but practice practice practice
- **Not scoring enough flies / not repeating the cross.** A single vial with a small number of scored offspring can look skewed just by chance. 
  You are not required to do formal replicates, but you can run this sex ratio for each mutant strain you are given multiple times, and the **average across runs will get closer to 1:1** 
  as your total N increases. If one vial gives you 55:45 and a second gives you 48:52, the combined 103:97 is much closer to the expected ratio â€” and that's exactly what the chi-square is testing for.
