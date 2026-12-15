# Student early-warning analysis

Can a school spot students who are likely to fail the year using only their **first-term grade**, early enough to help them?

I teach mathematics and already plan each student's next steps from their topic results. This project tests the same idea at a larger scale, on public data, so it can be measured: how many failing students would a simple early-warning rule catch, and how many false alarms would it raise?

*Built with LLM assistance (Claude). I ran, checked and can explain every step.*

## Data

[UCI Student Performance dataset](https://archive.ics.uci.edu/dataset/320/student+performance) (P. Cortez and A. Silva, 2008), licence CC BY 4.0. These are real, anonymised records from two secondary schools in Portugal (2005-06).

- `data/student-mat.csv`: 395 students in the mathematics course (main analysis)
- `data/student-por.csv`: 649 students in the Portuguese course (re-check)
- `data/student.txt`: the column descriptions

Grades are out of 20, and a final grade below 10 counts as a fail.

## Data-quality finding

38 maths students have a final grade of **0**. Every one of them also has **0 absences recorded**, although they had real term-1 grades (average 7.5). The most likely explanation is that they did not sit the final exam and their absences were not recorded. I counted them as **failed** for the early-warning rule, because a school would want to catch them too. I **excluded** them from the grade and absence comparisons, because their zeros are not real measurements.

## Results (maths, 395 students)

- **130 students (32.9%) failed the year.**
- **Flag rule "term-1 grade below 10":** it caught **104 of 130 failing students (80%)**, with **38 false alarms**. 73% of the flagged students really did fail.
- **A cut-off of 11** catches 96% of failing students, but it flags 193 students (almost half the class).
- **Waiting for term 2** gives a more accurate rule (94% caught, 24 false alarms), but a term of teaching time is lost.
- **Who the rule missed (26 students):** 25 of them scored exactly 10 or 11 in term 1, just above the line. 15 then failed by one mark, and 7 did not sit the exam. 22 of the 26 were already below 10 in term 2, so a second check in term 2 would catch most of them.
- **Who the false alarms were (38 students):** 35 of them finished on 10 or 11, so they only just passed. Extra support for them is not wasted.
- **Past failures and absences go with failing:** students with one past failure failed 52% of the time, against 25% for those with none. This is association, not cause.
- **Portuguese course re-check:** the same rule caught 88% of failing students, but only 56% of its flags were correct, because far fewer students fail Portuguese (15%).

![Cut-off trade-off](images/cutoff_tradeoff.png)

![Term-1 vs final grade](images/term1_vs_final.png)

![Fail rate by past failures](images/fail_rate_by_past_failures.png)

## What a school could do

Use "term-1 grade below 10" as a first screen, then have teachers review each flagged student. Choose the cut-off according to how many students the school can actually support. Track each year how many flags were right, and adjust the cut-off.

## Limitations

- The data comes from Portuguese schools in 2005-06, not Indian schools today.
- The sample is small (395 maths students). Some groups, such as students with 2 or more past failures, have fewer than 20 students each.
- The results show association, not cause.
- The treatment of the 0-grade students is my interpretation of the data. The dataset's authors do not confirm it.
- Most students appear in both files (382, according to the dataset notes), so the Portuguese re-check tests a different subject, not a different group of students.

## How to run

```
pip install -r requirements.txt
jupyter notebook student_early_warning.ipynb
```

Tools: Python (Pandas, Matplotlib), Jupyter.
