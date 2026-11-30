# STAT184-F26-Assign4.3-JohannPrince

## Introduction

This repository includes the contents of the Assignment 4.1 of STAT 184. The main goal of the assignment was to take an R file and translate and transform the code into a Quarto file for proper analysis and make conclusions of the data based on the analysis. The assignment included taking R code which analyzed 1973 Berkley Admission Rates and determining whether gender played a role in their admission process. This was my first time using Quarto and it allowed for me to learn the concepts better. The code remains in 4.1.qmd, while the data must be downloaded and installed locally.

## Implementation

I started with the given R script(**admissions_bias_study.R**), which loads the Berkley admissions data, builds the tables, and makes the three plots. Then, I moved the code into Quarto document and kept the analysis the same. The script's code is split into named chunks, such as 'load_packages', 'load_data', 'explore_data', 'tbl_rates_major', and 'fig-apps-plot', with narrative between them.

For the header, I used the title, two authors, and 'date: last-modified', so the data shows on the PDF. I also set 'format: pdf' with 'toc: true' for the table of contents. In the execute options, I set 'echo', 'warning', and message to False so the code and messages don't appear in the body. One chunk, rates-gender-major, has #| echo: true, so its code prints in the document.

For the tables, I used 'kable()' and 'kable_classic()', with captions set through 'tbl-cap'. For the figures I used 'fig-cap', 'fig-alt', 'fig-width: 8', 'fig-align: center', and 'fid-pos: H'. I gave each table and figure a label and referred to it on the text with '@tbl-rates-gender', '@fig-apps-plot' and so on. I used in-line code in two places. One gives the number of applications with 'r nrow(data)'. The other gives the overall admission percentages for men and women.

For the introduction I added a photo of Sather Tower with a credit in the caption. I generated the citation and added it in the References section with no .bib file. At the end, I also added a pagebreak along with the Code Appendix chunk.

## Results & Conclusion

Overall, men were admitted at a higher rate than women(44% vs 35%). When I looked at each major separately, the picture changed and  I found that the admission rate depended much more on the major than on the gender. Major A admitted about 73% of applicants and Major F only about 7%. Men applied more to Majors A and B, while women applied more to harder majors like Major C.

Figure 4 shows the difference between the male and female admission rate in each major.

Difference between Men and Female Admission Rates by Major

Women had the higher rate in 4 of the 8 groups(A, B, D, and F) and men had the higher rate in the other three(C, E, and Other). The biggest gap was in Major A, where women were about ten percentage points ahead. All the other gaps were within about 5 percentage points, and they go both ways. Based on this data, gender does not seem to have a consistent effect on the chance of getting in within a major. We only compared rates and did not run a statistical test, and the "Other" group combines many majors, so these results have limits.

Overall, in this assignment, I learned how to turn an R script into a Quarto document that renders to a PDF. I learned to use named chunks, chunk options, cross-references, in-line code and a code appendix. I also learned that problems like a missing LaTeX install or a missing file path will always hurt the rendering process as well and these should be checked for the document to render. 

## Contact

Email - jmp8154@psu.edu



