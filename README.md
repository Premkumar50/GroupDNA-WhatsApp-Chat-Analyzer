# GroupDNA – WhatsApp Chat Analyzer

A Python-based data analysis project that analyzes WhatsApp group chat data to understand communication patterns, member activity, engagement levels, and personality archetypes.

This project transforms raw WhatsApp chat text into structured data and generates meaningful insights through Exploratory Data Analysis (EDA), statistical calculations, NumPy-based activity analysis, and rule-based personality classification.

 ## Final GroupDNA Report
<img width="1887" height="917" alt="Final GroupDNA Report" src="https://github.com/user-attachments/assets/8f02b81d-0d82-41ec-8a47-d7e847e2458c" />


## Project Overview

GroupDNA analyzes a group chat to answer questions such as:

- Who is the most active group member?
- What are the most active days and hours?
- Who sends the longest messages?
- Who is most active during the night?
- Who starts conversations most frequently?
- Who sends consecutive messages?
- How does group activity change over time?
- What personality archetype best describes each member?

## Tools and Technologies

- Python
- NumPy
- Python datetime
- Google Colab
- Google Drive
- Jupyter Notebook

## Dataset Information

The project uses a WhatsApp-style group chat text dataset.

| Attribute | Details |
|---|---|
| Dataset File | hostel_bois.txt |
| Total Messages | 3,174 |
| Total Members | 6 |
| Analysis Period | 01 April 2024 – 30 May 2024 |
| Total Days | 60 |
| Data Format | TXT |

## Project Workflow

1. Load the raw WhatsApp chat file.
2. Parse timestamps, sender names, and messages.
3. Separate system messages and identify unparsed lines.
4. Identify media and deleted messages.
5. Perform Exploratory Data Analysis (EDA).
6. Generate a NumPy-based activity heatmap.
7. Calculate member-level communication metrics.
8. Generate personality archetype scores.
9. Assign unique personality archetypes.
10. Generate the final GroupDNA report.

## Data Cleaning and Preprocessing

- Timestamp conversion into Python datetime objects.
- Extraction of sender names and message content.
- Handling of different date and time formats.
- Identification of system-generated messages.
- Detection of media and deleted messages.
- Identification of unparsed lines.
- Separation of text messages for text-based analysis.

## Exploratory Data Analysis

The notebook covers the following analytical questions:

1. What is the total number of messages in the group?
2. How many unique members are in the group?
3. Who sent the highest number of messages?
4. What is the percentage contribution of each member?
5. Which date was the most active?
6. At which hour is the group most active?
7. Which day of the week is most active?
8. What is the average message length of each member?
9. Who sends the most media messages?
10. Who deleted the most messages?
11. What are the most frequently used words?
12. Who starts conversations most frequently?
13. Who is the most active member at night?
14. Who is the most active member in the morning?
15. What is the average response gap of each member?
16. Who has the longest inactivity period?
17. How does group activity change over time?
18. What communication patterns characterize each member?

## Activity Heatmap

A 7 × 24 NumPy array is used to analyze message activity across:

- Seven days of the week.
- Twenty-four hours of the day.

The total heatmap count is validated against the total number of parsed messages.

## Personality Archetype Detection

The project uses rule-based scoring to evaluate eight possible communication archetypes.

| Archetype | Detection Metric |
|---|---|
| The Spammer | Average consecutive message burst |
| The Group Mom | Caring keyword frequency |
| The Night Owl | Late-night message ratio |
| The Storyteller | Average words per message |
| The Drama Queen | Uppercase messages and exclamation marks |
| The Ghost | Percentage of inactive days |
| The Comedian | Laughter keyword frequency |
| The Question Master | Percentage of messages ending with a question mark |

Each member receives scores for the available archetypes. A greedy assignment algorithm assigns one unique archetype to each member based on the available scores.

These archetypes are descriptive, rule-based communication labels, not psychological assessments.

## Key Findings

- Total messages analyzed: 3,174
- Total group members: 6
- Most active member: Rahul
- Highest message contribution: 30.03%
- Most active date: 04 May 2024
- Most active hour: 18:00
- Most active weekday: Wednesday
- Total media messages: 32
- Total deleted messages: 15

## Final Personality Archetypes

| Member | Assigned Archetype |
|---|---|
| Rahul | The Spammer |
| Priya | The Question Master |
| Neha | The Drama Queen |
| Aman | The Night Owl |
| Karan | The Storyteller |
| Vikas | The Ghost |

## Project Structure

```text
GroupDNA-WhatsApp-Chat-Analyzer/
├── README.md
├── WhatsApp Chat Analysis .ipynb
└── hostel_bois.txt
```

## How to Run the Project

### Option 1: Google Colab

1. Download or open the notebook in Google Colab.
2. Upload the dataset to Google Drive.
3. Mount Google Drive.
4. Update the dataset file path.
5. Run all notebook cells in sequence.

Example file path:

```python
file_path = "/content/drive/MyDrive/Colab Notebooks/GroupDNA/hostel_bois.txt"
```

### Option 2: Local Jupyter Notebook

Install the required packages:

```bash
pip install numpy notebook
```

Open the notebook and update the dataset path to your local file location. Skip the Google Colab-specific Drive mounting cells.

## Project Deliverables

- Raw WhatsApp-style chat dataset
- Data parsing and preprocessing
- Exploratory Data Analysis
- Member-level communication profiles
- NumPy activity heatmap
- Rule-based personality archetype detection
- Final formatted GroupDNA report

## Future Improvements

- Interactive dashboard
- Sentiment analysis
- Emoji usage analysis
- Improved text preprocessing
- Automated report export
- Multi-group chat comparison

## Acknowledgement

This project was developed as a minor project under the GroupDNA WhatsApp Chat Analyzer assignment.

---

**Project Type:** Data Analysis | Exploratory Data Analysis | Python | NumPy
