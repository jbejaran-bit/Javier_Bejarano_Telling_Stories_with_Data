# Final Project — Part III

[Portfolio home](./) | [Part I — Proposal](final-project-part-one) | [Part II — Storyboard and user research](final-project-part-two) | **Part III**

## Final data story

**[Does AI help us learn, or just finish?](ai-learning-final.html)**

[Open the standalone story](https://jbejaran-bit.github.io/Javier_Bejarano_Telling_Stories_with_Data/ai-learning-final.html) · [GitHub repository](https://github.com/jbejaran-bit/Javier_Bejarano_Telling_Stories_with_Data)

## Project summary and main question

My story asks whether AI helps us understand new material or simply helps us finish tasks. I wanted to answer a question that is relevant to university students: if I use AI to complete an assignment today, will I be able to solve a similar problem on my own tomorrow?

I started with coding and physics in Part II. The coding experiment showed that completing more tasks with AI does not necessarily translate into better independent quiz performance. However, the physics experiment compared an AI tutor with classroom instruction, not with studying independently. To answer my question more directly, I expanded the final story to five experiments, including mathematics, psychology and economics.

My conclusion is that AI can help with completing tasks, but the evidence that it improves learning compared with studying independently is limited and mixed. How we use AI may matter, and the evidence does not support the same recommendation for every student.

## Intended audience and user research

My intended audience is university students who use AI for assignments or to prepare for exams. I wanted the story to be useful both to students who need to finish a task and to students who want to master a skill. These are two possible reading needs, not additional interview participants.

In Part II, I collected feedback from three participants, including university students who represent this audience. Their experience studying makes their feedback relevant to the question of whether the story helps students make better decisions about using AI. I also received feedback during the in-class critique. I report the participants anonymously and omit names, specific academic programs and other identifying details. Individual demographic details are not documented here. The following findings are paraphrased from the existing interview notes, not new interviews or verbatim quotes. See the [Part II research protocol and findings](final-project-part-two).

The main takeaway from the interviews was that the original story did not provide enough evidence to help students distinguish when AI helps them learn from when it mainly helps them complete a task. One participant questioned the physics comparison and suggested comparing AI tutoring with independent study. The other two questioned whether the evidence was broad enough and whether the visualizations communicated the message clearly. This made me reconsider what the story needed to answer, rather than simply making the charts look better.

## How I addressed the feedback

| Feedback or issue | What I changed and why |
| --- | --- |
| The physics crossover design was confusing. | Explained that both groups experienced both learning methods in different lessons. The comparison is between AI-tutor-only and active-classroom-only lessons, not between two groups permanently using different methods. |
| The twofold physics learning gain was unclear. | Displayed the pooled pre-test median of 2.75, classroom post-test median of 3.50 and AI-tutor post-test median of 4.50. The ratio (4.50 − 2.75) / (3.50 − 2.75) = 2.33 compares changes from the shared median, not individual student gains. |
| The meaning of the 49 minutes was unclear. | Identified it as the median duration of an AI tutor session in the same physics study. It is not time to mastery or test completion. Removed the separate classroom-time chart and used this result to introduce the question of equal study time. |
| Independent study was missing. | Added the psychology and economics experiments, which each hold study time constant within the experiment (20 and 25 minutes respectively). They address whether AI-supported study is better than studying with a textbook alone. |
| The evidence was too narrow for the title. | Expanded from two to five experiments. Mathematics also allows readers to compare a regular chatbot with an AI tutor designed to provide guidance. I distinguish outcomes and comparison groups rather than treating all five experiments as interchangeable. |
| The graphs felt repetitive and the story relied too much on text. | Used participant squares, a branching experiment diagram, an interactive practice/exam chart, horizontal bars, directly labeled numerical comparisons and decision panels. Each visualization answers a different question. |
| Colors lacked clear meaning. | Used red to highlight unfavorable results, green for favorable measured results and blue for labeled comparisons. Direct labels explain the meaning without relying on color alone. |
| The project felt like a summary of existing research. | Calculated percentage-point differences, a physics median-gain ratio and approximate mathematics confidence intervals from published results. Linked the underlying calculations and made clear that these are secondary calculations, not an original individual-level analysis. |
| The story needed a clear call to action. | Added decision panels and examples of how to request hints, explanations and feedback instead of answers, then practice independently. The advice directly addresses students' learning goals. |

## Design decisions and analysis

I chose a standalone GitHub Pages story after experimenting with Shorthand because it lets me combine responsive charts, accessible text, sources and calculation data in one place. The visual progression follows the questions a student might ask.

- **Coding:** Participant squares make it easy to compare the number of developers completing the task (26/26 with AI versus 22/26 without). A separate annotation shows the later quiz result, so task completion is not mistaken for learning.
- **Mathematics:** The study-design diagram explains the three study methods. An interactive chart lets readers switch between practice and the exam without AI. Both views compare scores against the no-AI reference, with explicitly labeled axis ranges. The exam view is selected by default because independent learning is the main question. Expandable confidence intervals explain why the small AI-tutor exam estimate is uncertain.
- **Physics:** A directly labeled bar chart shows the changes from the shared pre-test median. The accompanying text explains the crossover design and the limits of the 2.33-times comparison.
- **Independent study:** Separate psychology and economics graphics show results in their original units. I do not combine them because the tests, participants and study conditions differ.
- **Conclusion:** Decision panels bring the evidence together around the reader's goal: completing a task or learning a skill. The example prompts turn the conclusion into something students can use.

The layout uses a consistent visual hierarchy, nearby citations, short explanations, navigation links and expandable calculation details. Readers who want a quick answer can follow the charts and captions; those interested in the methods can inspect the estimates and data. This design addresses the two audience needs without claiming that the final version was tested in additional interviews.

### Reproducibility

- [Part II working data](data/part-ii-chart-values.csv)
- [Part III mathematics treatment estimates and intervals](data/part-iii-math-effects.csv)
- [Final story, including all five studies and chart values](ai-learning-final.html)

The mathematics calculations convert coefficients and standard errors on a 0–1 scale into percentage points by multiplying by 100. Approximate intervals are calculated as the coefficient plus or minus 1.96 times the published classroom-clustered standard error. These are secondary calculations using reported statistics, not new regressions or an analysis of individual student records. The intervals do not establish whether changes across phases are statistically different. The coding and physics charts also use published aggregates, with arithmetic transformations stated in the story.

## Reflections and limitations

The final synthesis answers two separate questions: does AI help complete a task, and does it improve independent performance afterward? The two-column decision card compares coding completion and mathematics practice with later unaided assessments. The mathematics tutor improved practice but did not demonstrate better exam performance than ordinary study. The physics study compared a purpose-built tutor with active classroom instruction, not independent study. The two independent-study experiments provide mixed evidence: Slade and Hyk found no statistically clear difference among three methods (p = .534), while Fischer, Rau and Rilke reported a pooled AI-access effect of +0.23 standard deviations versus textbook-only study. The studies differ in populations, tasks, assessments and control groups, so no pooled effect across studies or universal ranking is claimed.

In my presentation, I suggested that an AI tutor might help more in some subjects than in others. What interests me is what a student would be doing without it. If I’m reading an economics chapter and an example doesn’t make sense, I can stop and ask the tutor, “What would happen if the price went up instead?” That turns reading into a conversation. When I’m solving a math problem, I’m already trying a step and checking where it takes me. A hint might help me finish that problem without making the next one any easier to solve on my own.

I’d ask the same question about a lecture. A tutor gives each student a chance to ask a follow-up right when they get stuck. That might matter more in a class with few chances to ask questions. The physics students, though, were already learning actively in class. I’d want to compare the same lesson with and without individual follow-up questions to see how much that explains.

My practical recommendation is to decide what I want to achieve before opening AI. If I want to master a skill, I can ask for hints, explain my reasoning and then try a new problem without AI. Studying independently remains a reasonable option. Guidance is an evidence-informed strategy, not a proven improvement over ordinary studying. The example prompt does not replicate a purpose-built tutor. The coding interaction patterns are observational, and the physics gain ratio describes differences between published medians, not individual gains. The tutor session median was 49 minutes; no assumed classroom-duration benchmark is used in the final story. The Fischer subgroup comparisons are exploratory, with limited power and no multiple-testing adjustment. These studies do not establish long-term effects.

My final message is: **Use AI to help you think, not to think for you.** This is a practical recommendation, not a claim that AI tutoring is always better. I have documented the design revisions, but I do not claim that a new round of user testing established their effectiveness.

## References

### Reader feedback and design revisions

The [Part II interview findings](final-project-part-two#4-interview-findings) and [in-class critique notes](final-project-part-two#6-in-class-critique--november-24) document the reader feedback discussed in this write-up.

### Studies discussed in Part III

- Shen, J. H., & Tamkin, A. (2026). *How AI impacts skill formation*. arXiv:2601.20245v3 (November 23). [Full text](https://arxiv.org/html/2601.20245v3).
- Bastani, H., et al. (2025). Generative AI without guardrails can harm learning: Evidence from high school mathematics. *Proceedings of the National Academy of Sciences*, 122, e2422633122. [DOI](https://doi.org/10.1073/pnas.2422633122) · [Table 1 and full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC12232635/).
- Kestin, G., Miller, K., Klales, A., Milbourne, T., & Ponti, G. (2025). AI tutoring outperforms in-class active learning: An RCT introducing a novel research-based design in an authentic educational setting. *Scientific Reports*, 15, 17458. [DOI](https://doi.org/10.1038/s41598-025-97652-6).
- Slade, J. J., & Hyk, A. (2025). AI tutors and open-source textbooks: Bridging the gap in digital learning. [DOI](https://doi.org/10.1177/10711813251369397).
- Fischer, M., Rau, H. A., & Rilke, R. M. (2025). *AI tutoring enhances student learning without crowding out reading effort* (IZA Discussion Paper No. 18338). [Working paper](https://docs.iza.org/dp18338.pdf).

## AI acknowledgment

ChatGPT assisted with references.
