# Nondisjunction (Project 8)

**500 points.**

## What you're testing

The rate at which **nondisjunction** â€” the failure of chromosomes to
separate properly during meiosis â€” occurs in Drosophila. You'll use a
**sex-linked recessive mutation** to detect nondisjunction events.

## The biology

During normal meiosis in females:
- The two X chromosomes separate â†’ each egg gets one X
- The two autosomes separate â†’ each egg gets one copy of each autosome

During **nondisjunction**:
- Both X chromosomes go to the same egg (or neither does)
- An egg with **two X chromosomes** fertilized by an X-bearing sperm
  â†’ XXX female (triple-X, usually inviable)
- An egg with **no X chromosome** fertilized by a Y-bearing sperm
  â†’ Xâ°Y male (aneuploid male, **viable** but sterile)
- An egg with **no X** fertilized by an X-bearing sperm â†’ Xâ° female
  (aneuploid, usually inviable)

The key observable: **Xâ°Y males** are viable. If you're tracking a
recessive X-linked mutation, an Xâ°Y male that inherited the mutant X
from its mother (via nondisjunction) will show the mutant phenotype.

## The classic Morgan-Bridges experiment (1910)

Morgan and Bridges crossed a white-eyed female (`w/w`) to a red-eyed
male (`+/Y`). In the offspring, they found a rare class of **white-eyed
males** that shouldn't exist under normal Mendelian inheritance:
- The mother is `w/w` â†’ all her eggs carry `w`
- The father is `+/Y` â†’ his sperm carry either `+` (X) or `Y`
- Normal sons: `w/Y` (white-eyed) â† this is expected
- **Nondisjunction sons:** Xâ°Y males that got NO X from mom and a Y
  from dad â†’ these are `wâ°/Y`... wait, that doesn't work.

Let me restate: The key nondisjunction event in the *mother* produces an
egg with **two X chromosomes** (`ww`) or **no X** (`Xâ°`).
- `ww` egg + Y sperm â†’ `wwY` female (disomic for X, viable, white-eyed)
- `Xâ°` egg + Xâº sperm â†’ `Xâ°Xâº` female (monosomic X, usually inviable)
- `Xâ°` egg + Y sperm â†’ `Xâ°Y` male (aneuploid, viable, **red-eyed**
  because he got the `+` X from dad... no wait, he got NO X from mom
  and Y from dad, so he's Xâ°Y with no X-linked genes at all)

The actual observable in Morgan-Bridges: rare **white-eyed males** and
rare **red-eyed females** in the offspring, which are the nondisjunction
classes. The frequency of these rare classes gives you the
nondisjunction rate.

## Experimental design

1. **Choose your X-linked recessive mutation.** `w` (white) is the
   classic choice.
2. **Set up the cross:**
   - P: `w/w` female Ã— `+/Y` male
3. **Score ALL offspring** (you need a large number â€” the project
   description says "more than a thousand").
4. **Count the rare classes:**
   - White-eyed females (nondisjunction `ww` females)
   - Red-eyed males (nondisjunction Xâ°Y males that got the `+` X...
     actually these are the `w/Y` males, which are normal. The
     nondisjunction males are Xâ°Y and have no eye color phenotype per
     se â€” they're identified by being aneuploid, which is hard to score
     phenotypically)

**Practical note:** Scoring >1000 offspring is a lot of work. Plan your
time accordingly. You'll likely need multiple vials and multiple days
of scoring.

## Strain recommendation

- **`w` (white)** Ã— wild type: Classic, dramatic phenotype, easy to
  score.
- **`y` (yellow)** Ã— wild type: Also works, but the phenotype
  difference (yellow vs. tan body) is subtler than white vs. red eyes.

## Reading

- **Morgan, T.H. & Bridges, C.B. (1913).** "The mechanics of
  heredity." *Carnegie Institution of Washington Publication* 153.
  The original nondisjunction paper. (Section 4.2 of your textbook.)
- **Your textbook**, chapter 4, section 4.2.
