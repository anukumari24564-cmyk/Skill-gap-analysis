# Multi-Role Skill Gap Analysis

## Problem
Students often don't know which skills employers ask for, or how far they are from the role they want. This project analyses job postings across several data roles to find the most in-demand skills for each, then compares a student's skills against a target role to show what is missing and what to learn first.

## Dataset
- Name: Data Science Job Postings & Skills (2024) by asaniczka
- Source: https://www.kaggle.com/datasets/asaniczka/data-science-job-postings-and-skills
- Licence: ODC Attribution License (ODC-By), https://opendatacommons.org/licenses/by/1-0/index.html
- Attribution: Dataset created by asaniczka on Kaggle. This project uses the data for analysis and credits the author.
- Files used: job_postings.csv (12,217 rows, 15 columns), job_skills.csv (12,217 rows, 2 columns)
- Content: LinkedIn job postings, with skills stored as one comma-separated list per posting

## Scope and method
- Removed 5 postings with no skills listed, leaving 12,212 postings
- Grouped job titles into six roles: Data Analyst, Data Scientist, Data Engineer, ML Engineer, Data Architect, Database Administrator
- 6,116 postings matched one of these roles. The other 6,096 (unrelated or unmapped titles) were excluded
- Split each posting's skills list into one row per skill (about 315,000 skill rows)
- Merged spelling variants (for example "powerbi" and "power bi") and removed non-skills such as degree requirements
- Percentages are the share of a role's postings that mention a skill

## Questions I am answering
1. What are the top 10 skills for each role, and in what percentage of that role's postings does each appear?
2. Which skills are common across roles, and which are specific to one role?
3. Which skills appear in Associate versus Mid senior postings? (The dataset has only these two levels, and Associate is about 11% of postings, so this comparison uses a smaller sample.)
4. How does the skill mix differ between roles?
5. Which skills should a student learn first to get closer to a chosen role?
6. Which role is closest to a student's current skills?
7. (Optional) What is the smallest set of skills that covers most postings for a role?

## Tools
- SQL (SQLite) for cleaning and analysis
- Excel for the dashboard and skill match tool

## Planned output
- SQL queries with results for each question
- An Excel skill match tool where a student picks a target role and their skills, and sees a match score, missing skills ranked by demand, and the closest-fit roles
- A short summary of key insights

## Status
In progress.
- [x] Dataset loaded and checked (no duplicates, all postings matched to skills)
- [x] Job titles grouped into roles
- [x] Skills split into one row per skill
- [x] Question 1: first results (re-running after merging spelling variants)
- [ ] Questions 2 to 4
- [ ] Excel skill match tool (questions 5 and 6)
- [ ] Dashboard screenshots and key insights

## Author
Anu Kumari, B.Tech (Information Technology)

