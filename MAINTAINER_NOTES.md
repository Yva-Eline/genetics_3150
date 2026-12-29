# Maintainer Notes

**This file is for the course instructor, not for students.**

It explains the design decisions behind this repository so that future
maintainers can update it without breaking the structure or losing the
institutional knowledge baked in.

## What this repository is

A student-facing reference for a semester-long Drosophila genetics lab.
Students work in small groups, raise flies, design crosses, and write a
final report. The course instructor designs the lab; TAs run it. The TAs
are not the course instructor and may not have genetics training, so this
repository doubles as a quick-reference for TAs grading reports and helping
students in lab.

## The three layers

- **Layer 1 (`foundation/`)** â€” the primer. Students read this in the
  first two weeks. It's also the material for the first two lab sessions
  (fly rearing, ID, cross setup) and the basis for any in-lab quizzes.

- **Layer 2 (`projects/`)** â€” one page per project group. Each page
  gives: plain-English explanation of what's being tested, recommended
  background reading, strain recommendations with rationale, and a sketch
  of the experimental design. It deliberately does *not* give students a
  step-by-step protocol. The point of the lab is for students to design
  their own experiments; the report has a "Experimental Design" section
  that's graded on the quality of the student's plan.

- **Layer 3 (`references/`)** â€” curated open-access papers and external
  links. The PDFs live in `references/papers/` so students can download
  them directly. The professor may prefer to mirror them into Canvas; the
  `paper-index.md` is the list either way.

## Design decisions (and why)

### Why Markdown, not a website?

The instructor has an R / evolutionary biology background and is
comfortable with Git. Plain Markdown in a GitHub repo:
- is editable in the browser (no local setup)
- renders on GitHub Pages with zero config (if he wants a URL for students)
- can be mirrored to Canvas by copying files
- has no dependencies that can break when a tool is deprecated

If a website is wanted later, the Markdown can be fed into any static site
generator (Quarto, Hugo, Jekyll) without reformatting.

### Why is the strain data in CSV?

`data/strains.csv` is the single source of truth for strain information.
The Markdown quick-reference card
(`foundation/06-strain-quick-reference.md`) is a *rendered view* of the
CSV. If a strain changes (new balancer, corrected catalog number), edit the
CSV and regenerate the card. The professor, being R-fluent, can do this in
one line:

```r
strains <- readr::read_csv("data/strains.csv")
# edit strains, then:
writeLines(strains, "foundation/06-strain-quick-reference.md")  # or use a template
```

For now, the CSV and the Markdown card are kept in sync by hand. If the
professor wants, a small R script could automate this.

### Why are projects grouped rather than one-file-per-project?

Several of the 23 projects share conceptual and experimental overlap
(two-point, dihybrid, and three-point mapping are all "map loci" problems;
the inbreeding projects all hit the same inbred-stock limitation; the
selection/drift/environment projects all involve counting survivors across
generations). Grouping them:
- reduces file count
- lets us write the shared background once
- makes the conceptual links explicit to students

The project index in `data/projects.csv` still lists all 23 individually
with their point values, so the instructor can see the full list.

### The inbreeding problem (projects 13, 14, 15)

Carolina stocks are inbred laboratory lines bred for phenotypic
consistency. This means:
- "inbred" vs. "outbred" comparisons within a single stock are
  meaningless (everything is inbred)
- crossing two different Carolina stocks produces F1 hybrids that are
  outcrossed *relative to each other*, but the parents are still inbred
  lines, so the comparison is really "hybrid F1" vs. "inbred P", not
  "outbred" vs. "inbred" in the classical sense

We address this honestly in `projects/inbreeding.md`: explain the
limitation, offer two modified framings students *can* test with our
stocks, and note that if they can't complete the experiment, they can
discuss it in the report and still earn credit for the experimental design
section. The instructor can decide whether to keep these projects on the
list or drop them.

### Strain data: what's confirmed vs. what needs the Carolina handbook

Confirmed (from the TA's Carolina catalog check):
- Yellow, White, Bar â†’ X chromosome (chr 1)
- Apterous, Vestigial â†’ chr 2
- Sepia, Wrinkled, Ebony, Antennapedia â†’ chr 3
- Apterous is the Carolina stock `ap56f` (a wingless allele; differs from
  the standard `ap` at chr 3 in the reference genome)
- Antennapedia is maintained on `TM3` balancer: `Antp(=[73b] ss[a] / TM3
  sb[1]`

Still to confirm from the Carolina handbook:
- Exact genetic distances between linked markers (for the linkage map in
  `foundation/07-linkage-map.md`)
- Whether any other strains are maintained on balancers
- Whether the yellow-white and black-vestigial double mutants are
  balanced, and on which balancers

When the professor (or a future TA) finds the Carolina chromosome figure,
drop it into `foundation/` as `07-linkage-map.png` and the
`07-linkage-map.md` page will reference it.

## How to update the repository

### Adding a new strain

1. Add a row to `data/strains.csv`
2. Add the phenotype to `foundation/02-identification.md`
3. Add it to the quick-reference card
   `foundation/06-strain-quick-reference.md`
4. If it affects a project, update the relevant page in `projects/`

### Adding a new project

1. Add a row to `data/projects.csv`
2. Create a page in `projects/` (or add to an existing group if it fits)
3. Add the relevant papers to `references/paper-index.md` and the PDFs
   to `references/papers/`

### Updating a paper list

Papers are curated in `references/paper-index.md`. Each entry has:
- citation
- one-line "why this paper"
- link to the PDF in `references/papers/` or to the open-access URL

When a paper is replaced, update the index and the PDF file. The PDFs are
named `author_year_shortname.pdf` (e.g., `morgan_1910_drosophila.pdf`).

## What is deliberately NOT in here

- Step-by-step cross protocols (students design their own)
- Point values per project (instructor's call; the `projects.csv` has them
  for reference but the student-facing pages don't repeat them)
- Common failure modes (the instructor wanted students to plan, not to
  follow a checklist)
- Textbook chapter references (the TA doesn't have the textbook; the
  professor can add these if he wants)
