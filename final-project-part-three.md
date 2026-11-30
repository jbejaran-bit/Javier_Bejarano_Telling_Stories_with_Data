# Final Project — Part III

[Portfolio home](./) | [Part I — Proposal](final-project-part-one) | [Part II — Storyboard and user research](final-project-part-two) | **Part III**

## Final data story

**[Are we learning more, or just finishing faster?](ai-learning-final.html)**

[Open the standalone story](https://jbejaran-bit.github.io/Javier_Bejarano_Telling_Stories_with_Data/ai-learning-final.html) · [GitHub repository](https://github.com/jbejaran-bit/Javier_Bejarano_Telling_Stories_with_Data)

## Changes since Part II

In Part I, I proposed exploring how AI affects education. Part II narrowed the evidence to Python and physics and helped me understand what readers needed from the visualizations. The three interviews and the in-class critique revealed two major issues: the story needed a clearer explanation of the results and a more substantial evidence base.

For the final story, I added a third experiment on high school mathematics. This addresses the missing no-AI study comparison that came up during the interviews, although it does not fill that missing treatment arm within the original physics experiment. I also added the coding researchers' exploratory interaction-pattern analysis. Rather than summarize three papers separately, I organize the story around the difference between assisted performance and independent learning.

| Feedback from Part II | Change in final story |
| --- | --- |
| The physics learning-gain calculation was unclear. | Retained the explicit shared baseline, both score differences, and their ratio, with a warning about aggregate medians. |
| Independent study without AI was missing. | Added a mathematics experiment with a no-AI control and an unaided examination; retained the physics limitation. |
| The project title suggested broad conclusions from narrow evidence. | Added another learning context and explicitly distinguished study populations and comparison conditions. |
| The graphs looked too similar. | Used participant squares, a study-design diagram, uncertainty intervals, proportional bars, and a cross-study evidence matrix. |
| Colors did not always convey meaning. | Used red to identify unfavorable outcomes, green to highlight favorable measured outcomes, and blue for classroom comparisons or task completion where labeled. |
| The story felt like a summary of existing research. | Calculated mathematics treatment-effect intervals from published regression coefficients and clustered standard errors and made the calculations available. |
| The group found the story straightforward. | Preserved a clear sequence and direct labels rather than adding unnecessary decoration. |

## Intended audience

My intended audience is university students who already use AI or are deciding how to use it for assignments and studying. The interviews suggested that these readers want a quick explanation of what the numbers actually mean, not a long methodological introduction. I therefore begin with a familiar coding scenario and use short explanations beside each chart.

Readers with a quantitative background can inspect the reported estimates and the calculation dataset. Readers without that background can follow the annotations, such as the difference between completing a coding task and scoring well on an independent quiz. I do not assume that all readers are studying programming or physics, so the mathematics experiment offers another context.

## Design decisions and analysis

The standalone HTML story uses a responsive layout with a restrained navy, blue, green and red palette. Every quantitative chart has direct labels and a nearby source. The mathematics effect plot uses a shared zero reference and approximate confidence intervals, because a small estimated effect with substantial uncertainty should not be interpreted as proof of no difference. I use separate visual forms for the physics and coding outcomes because they do not share units or comparable controls.

### Reproducibility

- [Part II working data](data/part-ii-chart-values.csv)
- [Part III mathematics treatment estimates and intervals](data/part-iii-math-effects.csv)
- [Story narrative text](data/part-iii-story-text.txt)

The mathematics calculations convert coefficients and standard errors on a 0–1 scale into percentage points by multiplying by 100. Approximate intervals are calculated as the coefficient plus or minus 1.96 times the published classroom-clustered standard error. These are secondary calculations using reported statistics, not new regressions or an analysis of individual student records. The intervals do not establish whether changes across phases are statistically different. The coding and physics charts also use published aggregates, with arithmetic transformations stated in the story.

## Reflections and limitations

The final recommendation is conditional: if students choose to use AI, prefer tutoring-style guidance over answer generation. Ordinary study without AI remains a reasonable starting point, and the proposed sequence of starting independently has not been tested by these experiments. The example chatbot prompt is illustrative rather than equivalent to a purpose-built tutor. The coding chart explicitly distinguishes completion from speed, and the physics time chart distinguishes measured tutor time from an assumed classroom benchmark. Mathematics leads the synthesis because it offers the direct comparison with ordinary study, not because its effect sizes are comparable with the other studies.

The revised synthesis foregrounds the mathematics comparison between GPT Tutor and ordinary study resources without AI: +36.1 percentage points during assisted practice, but −0.4 percentage points on the unaided exam, with an interval crossing zero. The physics comparison is against active classroom instruction, not independent study. These findings motivate choosing educational AI over answer generation when using AI, without claiming that AI tutoring is universally better than studying without AI.

The final synthesis groups evidence by the role of AI instead of simply listing negative and positive outcomes by subject. It highlights both the assisted mathematics practice benefit and uncertain independent exam effect for GPT Tutor, the 2.33× descriptive physics gain ratio, and the observed coding interaction patterns. The central message is that AI design and student engagement matter, while differences across experiments prevent a universal causal ranking.

The most important design decision was to avoid treating every type of AI assistance as the same intervention. The physics tutor was purpose-built around the course material and research-based teaching principles, unlike a general-purpose chatbot. The mathematics GPT Tutor also incorporated instructional safeguards. I therefore distinguish purpose-built tutoring from asking an ordinary chatbot to behave like a tutor: the latter is a proposed study strategy, not an intervention shown to reproduce the physics result. The studies have different control groups, learners, assessments and contexts. I use the final comparison to show the direction of each result rather than calculate a pooled effect. The project focuses on immediate skill acquisition and cannot establish long-term effects or prescribe a universal way to study.

I experimented with Shorthand in Part II but selected a separate GitHub Pages story for the final deliverable because it allows the visualizations, accessible text, sources and data files to remain together.

## References

- Shen, J. H., & Tamkin, A. (2026). *How AI impacts skill formation*. arXiv:2601.20245v3 (November 23). [Full text](https://arxiv.org/html/2601.20245v3).
- Bastani, H., et al. (2025). Generative AI without guardrails can harm learning: Evidence from high school mathematics. *Proceedings of the National Academy of Sciences*, 122, e2422633122. [DOI](https://doi.org/10.1073/pnas.2422633122) · [Table 1 and full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC12232635/).
- Kestin, G., Miller, K., Klales, A., Milbourne, T., & Ponti, G. (2025). AI tutoring outperforms in-class active learning: An RCT introducing a novel research-based design in an authentic educational setting. *Scientific Reports*, 15, 17458. [DOI](https://doi.org/10.1038/s41598-025-97652-6).

All data visualizations are original redrawings from published statistics; no copied research figures are used. The final story uses illustrative photographs under the [Pexels License](https://www.pexels.com/license/), not photographs of study participants.

- Yaroslav Shuraev. [Students studying with laptops and books in a library](https://www.pexels.com/photo/students-studying-at-the-library-6281030/). Pexels.
- Nemuel Sereti. [Programming code displayed on a laptop](https://www.pexels.com/photo/programming-code-on-laptop-screen-6424590/). Pexels.
- Max Fischer. [A hand writing geometric formulas in a notebook](https://www.pexels.com/photo/a-person-writing-on-the-notebook-5212341/). Pexels.
- Yan Krukau. [Students attending a university lecture](https://www.pexels.com/photo/lecture-at-the-university-8197534/). Pexels.

ChatGPT assisted with visualization development and reference checking.
