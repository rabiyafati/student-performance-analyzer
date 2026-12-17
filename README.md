# Student Performance Analyzer

A Python notebook that turns student marks into averages, performance levels and charts.

![Student averages and subject averages](Screenshot%202026-10-26%20004641.png)

## What it does

- Calculates each student's average across Maths, Science and English
- Gives each student a performance level
- Finds the top student, the strongest subject and the subject needing most attention
- Draws bar charts of student and subject averages
- Accepts your own marks as a CSV file, and checks for missing columns, missing marks and marks outside 0 to 100

| Average | Level |
|---|---|
| 85 and above | Excellent |
| 70 to 84.99 | Good |
| 50 to 69.99 | Average |
| Below 50 | Needs Improvement |

## Try it

1. [Open the notebook in Google Colab](https://colab.research.google.com/github/rabiyafati/student-performance-analyzer/blob/main/student_performance_analyzer.ipynb).
2. Run the cells in order.
3. When asked for a file, upload [`sample_marks.csv`](sample_marks.csv) or your own CSV with the columns `Student`, `Maths`, `Science` and `English`.

The upload step works only in Google Colab.

## Built with

Python, pandas and Matplotlib

## Next steps

- Support any list of subjects
- Test it on a larger, real dataset
- Save the results as a report

All names and marks in this project are made up.
