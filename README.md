# Smart Quiz Evaluation System

## 📌 Project Overview

The **Smart Quiz Evaluation System** is an automation-based project that evaluates quiz responses automatically using Google Forms, Google Sheets, and Make.com.

The system collects student answers, checks them against predefined correct answers, calculates the score and percentage, assigns a grade, and determines whether the student has passed or failed.

The main aim is to reduce manual evaluation work and provide faster, more accurate quiz results.

## 🎯 Objectives

- Automate the quiz evaluation process.
- Reduce manual correction and calculation.
- Calculate scores and percentages automatically.
- Assign grades based on student performance.
- Identify pass or fail status.
- Store evaluation results in Google Sheets.

## 🛠️ Technologies Used

| Technology | Application |
|---|---|
| Google Forms | Creating and collecting quiz responses |
| Google Sheets | Storing responses and evaluation results |
| Make.com | Automating the evaluation workflow |
| Gmail | Sending result notifications when configured |

## ⚙️ How It Works

1. Students submit their answers through Google Forms.
2. Responses are stored in Google Sheets.
3. Make.com detects new quiz submissions.
4. The submitted answers are compared with the correct answers.
5. The system calculates the total score.
6. The percentage and grade are calculated automatically.
7. The pass/fail status is determined.
8. The final evaluation results are stored in the Quiz Results worksheet.
9. Gmail can be used to send result notifications.

## 📝 Quiz Details

The quiz contains four multiple-choice questions.

1. What is Python?
2. HTML stands for:
3. Which data structure follows FIFO?
4. Which language is used for styling web pages?

**Maximum Marks:** 4

## 📊 Evaluation Method

**Percentage Formula:**

```text
Percentage = (Total Score / Maximum Score) × 100
```

### Grading System

| Percentage | Grade |
|---|---|
| 90–100% | A+ |
| 80–89% | A |
| 70–79% | B |
| 60–69% | C |
| 40–59% | D |
| Below 40% | F |

### Pass/Fail Criteria

- 40% and above: PASS
- Below 40%: FAIL

## 📋 Result Storage

The evaluation results are stored in Google Sheets with the following fields:

- Student Name
- Email
- Total Score
- Percentage
- Grade
- Result
- Submission Date

## ✨ Key Features

- Automated quiz evaluation
- Automatic answer verification
- Score and percentage calculation
- Grade assignment
- Pass/fail classification
- Centralized result storage
- Email notification support

## 🚀 Future Enhancements

- Add more quiz questions.
- Support multiple quizzes.
- Generate student performance reports.
- Develop a dashboard for viewing results.
- Add graphical performance analysis.

## 📁 Project Structure

```text
Smart-Quiz-Evaluation-System/
│
├── README.md
├── scenario-blueprint.json
├── Google-Form.png
├── Make-Workflow.png
└── Quiz-Results.png
```

*The blueprint and screenshots are optional. Include only the files you actually upload.*

## 🎓 Project Information

**Project Name:** Smart Quiz Evaluation System

**Project Type:** Workflow Automation

**Technologies:** Google Forms, Google Sheets, Make.com, Gmail

## 👩‍💻 Conclusion

The Smart Quiz Evaluation System demonstrates how no-code automation tools can simplify educational activities. By integrating Google Forms, Google Sheets, and Make.com, the project automates quiz evaluation, minimizes manual effort, and makes result management more efficient.
