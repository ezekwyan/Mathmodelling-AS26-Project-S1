# Mathmodelling-AS26-Project-S1

**Ribosomes Moving along an mRNA: a Poisson Process**

Project S1 of the course *Mathematical Modelling* (ZHAW, HS2026), from the
project catalogue "Modelling translation: from the ribosome to codon optimization".

## Research question

A ribosome translates an mRNA codon by codon. The waiting time at each codon is
assumed to be exponentially distributed with rate λ = 1/t̄ (assumption A3), so the
number of translated codons N(t) is a Poisson process. Two ribosomes that do not
interact (assumption A1) start a time τ = 1/α apart. The project asks:

1. How do the distributions of the positions of both ribosomes, and of the distance
   between them, change as the ribosomes travel along the mRNA?
2. How much do the distributions of the arrival times at codons 100, 200, 300 and
   the 3′ end overlap?
3. How often does the second ribosome come closer than ℓ codons to the first one
   before the first one leaves the mRNA?

Assumptions examined: **A1** (independent runs) and **A3** (exponential waiting).
Partner project: **D3** (advection–diffusion equation).

## Suggested parameter values

| Parameter | Symbol | Value |
|---|---|---|
| mRNA length | L | 350 codons |
| Elongation rate | λ | 15 s⁻¹ |
| Initiation rate | α | 0.5, 1, 2 s⁻¹ |
| Ribosome footprint | ℓ | 10 codons |
| Simulated pairs | – | 10 000 |

Variants: λ between 5 and 20 s⁻¹, α between 0.1 and 2 s⁻¹, ℓ between 8 and 12 codons.

## Repository structure

```
.
├── README.md          # this file
├── WORKFLOW.md        # how we work together
├── code/              # simulation and analysis code
└── report/
    └── report.md      # report source; the submitted PDF is generated from it
```

## Building the report

The report is written in Pandoc Markdown with LaTeX math. To generate the PDF
(requires [Pandoc](https://pandoc.org) and a LaTeX distribution):

```bash
cd report
pandoc report.md -o report.pdf --citeproc --pdf-engine=xelatex
```

## Submission

- Deadline: **22 January 2027**, via Moodle
- One PDF (3–6 pages, excluding code and references) and the code as a separate file
- Use of AI tools is declared in the report

## Authors

- Lorena Quieroz
- Yannik Ezekwu
