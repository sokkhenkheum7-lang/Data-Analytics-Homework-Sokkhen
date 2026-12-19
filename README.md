# Data-Analytics-Homework-Sokkhen 
# Understanding Traffic Jams and Traffic Law Awareness in Provincial Areas

A data analysis project that studies why traffic jams happen in provincial areas and how much local people understand traffic laws, in order to suggest practical ways to reduce congestion and accidents.

## Demo Link

[View Demo / Dashboard](https://your-demo-link-here)

## Table of Contents

- [Business Understanding](#business-understanding)
- [Data Understanding](#data-understanding)
- [Screenshots of Visualizations/Results](#screenshots-of-visualizationsresults)
- [Technologies](#technologies)
- [Setup](#setup)
- [Approach](#approach)
- [Status](#status)
- [Credits](#credits)

## Business Understanding

**The problem in society**

Traffic jams are a growing problem as more people own motorbikes and cars. In many provinces, a large number of road users do not fully understand traffic rules, such as traffic light signals, lane use, right of way, speed limits, helmet and seatbelt rules, and parking rules. This causes disorder on the road, longer travel times, more accidents, and wasted fuel and money.

**Objective**

To understand how well provincial road users know traffic laws, find which behaviors cause traffic jams, and recommend ways to improve traffic awareness.

**Key questions**

1. How much do people in provincial areas know about traffic laws?
2. Which rule violations happen most often and contribute most to traffic jams?
3. Are there differences by age, education level, or type of vehicle?
4. At what places and times do traffic jams happen most?
5. What awareness or education methods would work best?

**Stakeholders**

Local authorities, traffic police, schools and driving training centers, and the community.

**Success criteria**

Clear findings that show the main causes of traffic jams and the biggest gaps in traffic law knowledge, with actionable recommendations.

## Data Understanding

**Data sources (planned)**

- Survey of road users about their knowledge of traffic laws and driving habits
- Observation records of traffic jams (location, time, cause)
- Public traffic and accident reports, if available

**Main variables**

| Variable | Description |
|----------|-------------|
| `age` | Age of the respondent |
| `education_level` | Highest level of education |
| `vehicle_type` | Motorbike, car, tuk-tuk, truck, etc. |
| `has_license` | Whether the person holds a driving license |
| `law_knowledge_score` | Score from traffic law quiz questions |
| `violation_frequency` | How often the person breaks traffic rules |
| `jam_location` | Place where the traffic jam occurs |
| `jam_time` | Time of day of the traffic jam |
| `jam_cause` | Main cause (red light violation, illegal parking, wrong lane, etc.) |

**Data quality checks**

Missing answers, duplicate responses, inconsistent entries, and outliers.

## Screenshots of Visualizations/Results

![Traffic law knowledge score by age group](images/knowledge_by_age.png)

![Most common causes of traffic jams](images/jam_causes.png)

![Traffic jams by time of day](images/jam_by_time.png)

**Key findings**

- Finding 1: to be added after analysis
- Finding 2: to be added after analysis
- Finding 3: to be added after analysis

## Technologies

- Python
- pandas and NumPy
- Matplotlib and Seaborn
- Jupyter Notebook
- Google Forms (survey collection)

## Setup

```bash
git clone https://github.com/your-username/traffic-awareness-analysis.git
cd traffic-awareness-analysis
pip install -r requirements.txt
jupyter notebook
```

## Approach

This project follows the Data Analysis Lifecycle.

1. **Business understanding:** Define the traffic problem and the research questions.
2. **Data collection:** Collect survey responses and traffic observations.
3. **Data cleaning and preparation:** Remove duplicates, handle missing values, and score the quiz answers.
4. **Exploratory data analysis:** Compare knowledge and violations across age, education, and vehicle type.
5. **Analysis:** Identify the main factors linked to low traffic law knowledge and traffic jams.
6. **Visualization and communication:** Present findings with charts and give recommendations such as traffic education campaigns, school programs, clearer road signs, and stricter enforcement of the most common violations.

## Status

In progress

## Credits

- Survey respondents and local community
- Course: Course name and instructor
- Author: [Kheum Sokkhen](https://github.com/sokkhenkheum)
