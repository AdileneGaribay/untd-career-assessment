## Project Purpose
This dashboard supports a second-round interview for the Career Technology 
& Assessment Specialist role at UNT Dallas CELCS. It demonstrates 
data-informed decision making, dashboard development, and career readiness 
assessment aligned with NACE competency frameworks.

## Boundaries
- Never modify data/raw/* or data/simulated/* directly
- Stay inside this repository
- Do not use real student data — simulation only
- Always maintain FERPA compliance in data handling

## Conventions
- snake_case for all filenames and variable names
- Tables → output/tables/
- Figures → output/figures/
- Make atomic git commits as you go
- Never modify raw data files

## Data Strategy
- Simulate student-level data using NACE 8 career readiness competencies
- Base demographics on publicly available IPEDS data for UNT Dallas
- Include equity variables: first-generation status, Pell eligibility, 
  race/ethnicity, major, cohort year
- Weight simulation using published career readiness research

## Dashboard Panels (Target)
1. Career Readiness Competency Scores (NACE 8 competencies)
2. Experiential Learning Participation rates
3. Equity Breakdown by student demographics
4. Program Effectiveness (pre/post scores)
5. Employment & Placement Outcomes