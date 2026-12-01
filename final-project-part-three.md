# Final Project — Part III

[Portfolio home](./) | [Part I — Proposal](final-project-part-one) | [Part II — Storyboard and user research](final-project-part-two) | **Part III**

## Final data story

**[Does AI help us learn, or just finish?](ai-learning-final.html)**

[Open the standalone story](https://jbejaran-bit.github.io/Javier_Bejarano_Telling_Stories_with_Data/ai-learning-final.html) · [GitHub repository](https://github.com/jbejaran-bit/Javier_Bejarano_Telling_Stories_with_Data)

## Changes since Part II

In Part I, I proposed exploring how AI affects education. Part II narrowed the evidence to Python and physics and helped me understand what readers needed from the visualizations. The three interviews and the in-class critique revealed two major issues: the story needed a clearer explanation of the results and a more substantial evidence base.

For the final story, I expanded the evidence from two experiments to five. The mathematics experiment adds a no-AI comparison and an independent exam. Two further experiments compare AI tutoring with textbook-based independent study under equal study-time conditions within each experiment. The coding interaction patterns provide exploratory evidence about how students use AI. Together, these studies help distinguish completing a task from learning to perform it independently, without assuming that results from different settings are directly comparable.

| Feedback from Part II | Change in final story |
| --- | --- |
| The physics learning-gain calculation was unclear. | Retained the explicit shared baseline, both score differences, and their ratio, with a warning about aggregate medians. |
| Independent study without AI was missing. | Added mathematics and two equal-time independent-study experiments; retained the limitation of the physics comparison. |
| The project title suggested broad conclusions from narrow evidence. | Expanded to five experiments across coding, mathematics, physics and independent study; distinguished populations, outcomes and comparison conditions. |
| The graphs looked too similar. | Used participant squares, a branching study-design diagram, grouped diverging bars, horizontal bars, directly labeled numerical comparisons and decision panels. |
| Colors did not always convey meaning. | Used red to identify unfavorable outcomes, green to highlight favorable measured outcomes, and blue for classroom comparisons or task completion where labeled. |
| The story felt like a summary of existing research. | Calculated mathematics treatment-effect intervals from published regression coefficients and clustered standard errors and made the calculations available. |
| The group found the story straightforward. | Preserved a clear sequence and direct labels rather than adding unnecessary decoration. |

## Intended audience

My intended audience is university students who already use AI or are deciding how to use it for assignments and studying. The interviews suggested that these readers want a quick explanation of what the numbers actually mean, not a long methodological introduction. I therefore begin with a familiar coding scenario and use short explanations beside each chart.

Readers with a quantitative background can inspect the reported estimates and the calculation dataset. Readers without that background can follow the annotations, such as the difference between completing a coding task and scoring well on an independent quiz. I do not assume that all readers are studying programming or physics, so mathematics and independent-study experiments offer additional contexts. A student rushing to finish an assignment and a student preparing for an exam represent two different reading needs, not additional interview participants. The final decision panels address both goals.

## Design decisions and analysis

The standalone HTML story uses a responsive layout with a restrained navy, blue, green and red palette. Every quantitative chart has direct labels and a nearby source. The mathematics effect plot uses a shared zero reference, directly labeled bars and expandable approximate confidence intervals, because a small estimated effect with substantial uncertainty should not be interpreted as proof of no difference. I use separate visual forms for the physics and coding outcomes because they do not share units or comparable controls. The reader moves from a familiar assignment scenario to the coding and mathematics comparisons, then to physics, equal-time independent study, and practical decision panels. Navigation links let readers jump between topics; expandable statistical details keep the main story readable while retaining uncertainty and calculation notes.

### Reproducibility

- [Part II working data](data/part-ii-chart-values.csv)
- [Part III mathematics treatment estimates and intervals](data/part-iii-math-effects.csv)
- [Final story, including all five studies and chart values](ai-learning-final.html)

The mathematics calculations convert coefficients and standard errors on a 0–1 scale into percentage points by multiplying by 100. Approximate intervals are calculated as the coefficient plus or minus 1.96 times the published classroom-clustered standard error. These are secondary calculations using reported statistics, not new regressions or an analysis of individual student records. The intervals do not establish whether changes across phases are statistically different. The coding and physics charts also use published aggregates, with arithmetic transformations stated in the story.

## Reflections and limitations

The final synthesis answers two separate questions: does AI help complete a task, and does it improve independent performance afterward? The two-column decision card compares coding completion and mathematics practice with later unaided assessments. The mathematics tutor improved practice but did not demonstrate better exam performance than ordinary study. The physics study compared a purpose-built tutor with active classroom instruction, not independent study. The two independent-study experiments provide mixed evidence: Slade and Hyk found no statistically clear difference among three methods (p = .534), while Fischer, Rau and Rilke reported a pooled AI-access effect of +0.23 standard deviations versus textbook-only study. The studies differ in populations, tasks, assessments and control groups, so no pooled effect across studies or universal ranking is claimed.

The proposed solution is conditional on the learner's goal. Studying without AI remains reasonable when independent learning matters. If students choose AI, guidance rather than answer generation is an evidence-informed strategy, not a proven improvement over ordinary studying. The example prompt does not replicate a purpose-built tutor. The coding interaction patterns are observational, and the physics gain ratio describes differences between published medians, not individual gains. The tutor session median was 49 minutes; no assumed classroom-duration benchmark is used in the final story. The Fischer subgroup comparisons are exploratory, with limited power and no multiple-testing adjustment. These studies do not establish long-term effects.

I experimented with Shorthand in Part II but selected a separate GitHub Pages story for the final deliverable because it keeps visualizations, accessible text, sources and data together.

## References

- Fischer, M., Rau, H. A., & Rilke, R. M. (2025). *AI tutoring enhances student learning without crowding out reading effort* (IZA Discussion Paper No. 18338). [Working paper](https://docs.iza.org/dp18338.pdf).
- Slade, J. J., & Hyk, A. (2025). AI tutors and open-source textbooks: Bridging the gap in digital learning. [DOI](https://doi.org/10.1177/10711813251369397).
- Shen, J. H., & Tamkin, A. (2026). *How AI impacts skill formation*. arXiv:2601.20245v3 (November 23). [Full text](https://arxiv.org/html/2601.20245v3).
- Bastani, H., et al. (2025). Generative AI without guardrails can harm learning: Evidence from high school mathematics. *Proceedings of the National Academy of Sciences*, 122, e2422633122. [DOI](https://doi.org/10.1073/pnas.2422633122) · [Table 1 and full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC12232635/).
- Kestin, G., Miller, K., Klales, A., Milbourne, T., & Ponti, G. (2025). AI tutoring outperforms in-class active learning: An RCT introducing a novel research-based design in an authentic educational setting. *Scientific Reports*, 15, 17458. [DOI](https://doi.org/10.1038/s41598-025-97652-6).

All data visualizations are original redrawings from published statistics; no copied research figures are used. The final story uses illustrative photographs under the [Pexels License](https://www.pexels.com/license/), not photographs of study participants.

- Yaroslav Shuraev. [Students studying with laptops and books in a library](https://www.pexels.com/photo/students-studying-at-the-library-6281030/). Pexels.
- Nemuel Sereti. [Programming code displayed on a laptop](https://www.pexels.com/photo/programming-code-on-laptop-screen-6424590/). Pexels.
- Max Fischer. [A hand writing geometric formulas in a notebook](https://www.pexels.com/photo/a-person-writing-on-the-notebook-5212341/). Pexels.
- Yan Krukau. [Students attending a university lecture](https://www.pexels.com/photo/lecture-at-the-university-8197534/). Pexels.

AI assistance: ChatGPT assisted with references, graphs, writing and website/documentation edits. Claude provided editorial feedback and a decision-card design reference. The final story and conclusions should be reviewed by me before submission.
