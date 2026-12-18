# Calculate Turnover Percentage

Employee turnover percentage shows how many people left an organization during a period, relative to the average size of the workforce. Human resources teams, founders, and department managers watch this number because every departure triggers recruiting costs, onboarding time, lost productivity, and sometimes the loss of hard-to-replace knowledge. A single percentage makes it possible to compare a small team with a large department, or this year with last year, on equal terms. This repository contains a small calculator built with plain HTML, CSS, and JavaScript that you can open in any browser. For a quick online version using the same method, try this [turnover percentage calculator](https://percentagedecreasecalculator.com/turnover-percentage-calculator/) and check it against the worked examples below.

## What is turnover percentage?

Turnover percentage, also called the turnover rate, is the share of employees who left during a defined period. If 18 people left a company whose average headcount was 120, the turnover rate is 15 percent. The period is usually a year, but quarterly or monthly figures are also common, provided the period is stated whenever the number is reported. Turnover can be voluntary, when employees resign or retire, or involuntary, when the employer ends the relationship. Some organizations report both categories separately because they point to different causes and different remedies. High voluntary turnover may signal pay, workload, or management problems, while high involuntary turnover may reflect restructuring or hiring quality. The percentage itself does not explain why people left, but it tells you where to look and whether the problem is growing or shrinking over time.

## Formula

The standard formula is:

**Turnover percentage = (employees who left / average number of employees) x 100**

The average number of employees is usually the headcount at the start of the period plus the headcount at the end, divided by two. Using an average matters when a company is growing or shrinking quickly, because a single headcount snapshot would distort the rate. For example, if 18 employees left and the average workforce was 120, then 18 / 120 = 0.15, and 0.15 x 100 = 15 percent. If the company began the year with 110 employees and ended with 130, the average is (110 + 130) / 2 = 120, which is exactly the denominator used above. Some firms use full-time equivalents instead of headcount when many staff work part time; either basis works as long as it is applied consistently across periods and teams.

## Examples

Example one: 18 employees left during the year and the average headcount was 120, so turnover is 18 / 120 x 100 = 15 percent. Example two: a cafe with an average of 20 staff lost 6 people in a year, giving 6 / 20 x 100 = 30 percent turnover, which is common in hospitality but still worth investigating. Example three: a software firm grew from 200 to 260 employees, an average of 230, and 23 people left, so turnover is 23 / 230 x 100 = 10 percent. Example four: a department with an average of 45 employees had 3 departures in a quarter, which is 3 / 45 x 100 = 6.67 percent for that quarter; multiplying a quarterly figure by four gives only a rough annualized estimate, because departures are rarely spread evenly across the year. Always label the period next to the percentage.

## How to use

Open `index.html` in a modern browser; there is no build step, server, or dependency to install. Enter the number of employees who left during the period in the first field and the average number of employees in the second field, then press the calculate button. The result appears below the form, rounded to two decimal places. Test it with the main example first: 18 leavers and an average of 120 employees should return 15 percent. If you only know the starting and ending headcounts, average them before entering the second value. The calculator checks that the average is above zero and that the numbers are not negative, and it prompts you to correct the inputs instead of displaying a meaningless result. Because the code is short, you can adapt it for a single department, a location, or a job family simply by changing the labels.

## Common mistakes

The most frequent mistake is dividing by the ending headcount instead of the average headcount, which understates turnover in a growing company and overstates it in a shrinking one. A second mistake is counting internal transfers as departures; a person who moves departments has not left the organization. A third is mixing periods, for example comparing one quarter's turnover with another team's full-year figure. A fourth is including contractors or temporary agency staff in one part of the calculation but not the other. Finally, avoid treating a low rate as automatically good: very low turnover can sometimes mean stalled progression or outdated skills, while some turnover brings fresh experience. The percentage is a starting point for questions, not a verdict by itself, and it should be read alongside exit-interview themes and hiring data.

## FAQs

**What is a good turnover percentage?** It varies widely by industry. Many office-based employers see roughly 10 to 15 percent a year, while retail and hospitality often run much higher. Benchmark against similar employers rather than a single universal target.

**How do I calculate average employees?** Add the headcount at the start of the period to the headcount at the end, then divide by two. For monthly reporting, average the twelve month-end headcounts.

**Should retirements count as turnover?** Yes, they are departures, but many firms also report a separate figure excluding retirements so that planned exits do not hide resignations.

**Can turnover exceed 100 percent?** Yes. If more people leave during the period than the average headcount, because roles turn over repeatedly, the rate can pass 100 percent.

## About this project

This project is intentionally simple: labelled inputs, readable CSS, and a few lines of JavaScript that validate the numbers and apply the formula transparently. Fork it for your own HR dashboard, add voluntary and involuntary breakdowns, or extend it to show retention percentage, which is simply 100 minus the turnover percentage for the same period.
