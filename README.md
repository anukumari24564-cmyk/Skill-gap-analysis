# Skill Gap Analysis

## Problem
Students often don't know which skills employers actually ask for, or how far they are from the role they want. This project analyses job postings across several roles to find the most in-demand skills for each role, then compares a student's current skills against a target role to show what is missing and what to learn first.

## Dataset
- Name: Data Science Job Postings & Skills (2024) by asaniczka
- Source: https://www.kaggle.com/datasets/asaniczka/data-science-job-postings-and-skills
- Licence: ODC Attribution License (ODC-By), https://opendatacommons.org/licenses/by/1-0/index.html
- Attribution: Dataset created by asaniczka on Kaggle. This project uses the data for analysis and credits the author.
- Files used: job_postings.csv (12,217 rows, 15 columns), job_skills.csv (12,217 rows, 2 columns)
- Key columns: job_link, job_title, company, job_location, job_level, job_type (postings); job_link, job_skills (skills)
- Content: LinkedIn job postings, with skills stored as one comma-separated list per posting

## Questions I am answering

**Core analysis**
1. What are the top 10 skills for each role, and in what percentage of that role's postings does each appear?
2. Which skills are common across roles, and which are specific to one role?
3. Which skills appear in entry-level and internship postings compared to senior ones?
4. How does the overall skill mix differ between roles?
5. Which skills should a student learn first to get closer to a chosen role?

**Deeper analysis**

6. Which role is closest to a student's current skills? A match score is calculated for every role, and the gaps are ranked.
7. What is the smallest set of skills that covers most postings for a role (target: about 70 to 80%)?

**Possible extras (after core work is done)**
- Which skills commonly appear together in the same posting?
- Do certain skills go with higher pay or specific cities (if the dataset has this data)?

## Tools
- SQL (data cleaning and analysis)
- Excel (dashboard and skill match tool)

## Planned output
- SQL queries with results for each question above
- An Excel skill match tool where a student picks a target role and their current skills, and sees:
  - a match score for that role
  - missing skills ranked by demand
  - which roles fit their current skills best
- A short summary of key insights and recommendations

## Status
In progress. Current stage: dataset selection and cleaning.

Next steps:
- [ ] Select and load the dataset
- [ ] Clean the data and separate skills into individual rows
- [ ] Answer core questions 1 to 5 in SQL
- [ ] Build the Excel skill match tool (question 6)
- [ ] Attempt the minimum skill set analysis (question 7)
- [ ] Add dashboard screenshots and key insights

Results will be added to this README as each step is completed.

## Author
Anu Kumari, B.Tech (Information Technology)
