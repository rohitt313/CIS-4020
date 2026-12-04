# Personal Contribution Statements

## Wesley Renaud

My primary contributions included developing Sections 1–4 of the notebook and report, covering problem framing, data acquisition and understanding, data cleaning and preparation, and exploratory data analysis. I also took primary responsibility for preparing the project presentation.

I reviewed and contributed to the refinement of the remaining sections, including feature engineering, modelling, evaluation, and reflection. I helped develop the interactive demonstration, verify the consistency of results across the notebook, report, and presentation, and finalize the repository documentation and reproducibility instructions.

## Sudipta Saha

My main contributions were Section 5 (feature engineering), Section 6.4, and the first full version of Section 7 (evaluation) in the notebook. I created new fields from students' course results and prepared the data for modelling. I also set up three feature sets: what is known at enrolment, after the first semester, and after the second semester. In Section 6.4 I compared how well our models predict the outcome at each of these points, to see how early at-risk students can be identified.

In Section 7 I evaluated the models, looking at where they make mistakes, which students they miss, and how well they work for different groups of students. I also checked that our results were consistent across different computers, and I reviewed my teammates' changes to these sections.

## Rohit Dalal

My major contributions were Section 6 (Modelling), specifically the baseline model (Section 6.1) and the random forest model (Section 6.3), and Section 8 (Reflection). For the baseline, I used a DummyClassifier with the most-frequent-class strategy on the stage-A (enrolment-only) features, to give the other models a reference point to beat. For the random forest model, I tuned the number of trees and the maximum depth using the same 5-fold cross-validation procedure already used for logistic regression, and compared its results against the baseline and logistic regression on the same feature set.

In Section 8, I wrote the project's reflection, summarizing what the results showed about how early student outcomes can be predicted, where the models fell short, and what we would do differently with more time, then went back and corrected the Markdown formatting in that section after review.
