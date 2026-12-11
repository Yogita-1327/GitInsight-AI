# GitInsight-AI
### Intelligent Pull Request Analysis and Review-Friction Prediction

GitInsight-AI is a machine learning-powered application designed to analyze GitHub Pull Requests (PRs) and predict potential review friction. It uses information such as code changes, commit activity, review interactions, and linked issues to identify factors that may contribute to difficulties during the code review process.

The system combines machine learning, GitHub data extraction, and explainable insights to help developers understand potential review challenges and improve their Pull Request quality.

## 🎯 Objectives

- Predict potential review friction in GitHub Pull Requests.
- Analyze structural and activity-related Pull Request features.
- Identify factors that contribute to review difficulties.
- Provide interpretable predictions and risk assessments.
- Generate recommendations to improve code review efficiency.

## ✨ Key Features

- **Pull Request Analysis:** Analyze individual Pull Requests using GitHub repository information.
- **Review-Friction Prediction:** Estimate the likelihood of review friction using machine learning.
- **Risk Assessment:** Generate prediction scores and risk categories.
- **Feature Intelligence:** Identify important features influencing the prediction.
- **Explainability:** Provide insights into the factors contributing to the predicted outcome.
- **Recommendations:** Generate suggestions based on the analysis.
- **Interactive Dashboard:** Present analysis results through a user-friendly interface.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Machine Learning | TabPFN |
| Data Collection | GitHub API, PyGithub |
| Backend | FastAPI |
| Frontend | React.js, Vite |
| Data Processing | Pandas, NumPy |
| Model Evaluation | Scikit-learn |

## 🏗️ System Workflow

1. The user enters a GitHub repository name and Pull Request number.
2. The system retrieves Pull Request information through the GitHub API.
3. Relevant information such as commits, changed files, reviews, timelines, and linked issues is extracted.
4. The extracted data is processed and converted into numerical features.
5. The trained TabPFN model analyzes the features and generates a prediction.
6. The application displays the prediction, risk insights, and recommendations through the dashboard.

## 📂 Project Structure

```text
GitInsight-AI/
│
├── data/
│   └── raw/
│
├── notebooks/
│
├── src/
│   ├── ingestion/
│   ├── api/
│   └── ...
│
├── requirements.txt
├── README.md
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Yogita-1327/GitInsight-AI.git
cd GitInsight-AI
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Configure the required GitHub API credentials and TabPFN access credentials, if required, in your environment.

### 5. Run the Backend

```bash
python -m uvicorn src.api.main:app --reload
```

Backend API documentation:

http://127.0.0.1:8000/docs

### 6. Run the Frontend

Navigate to the frontend project directory:

```bash
cd path-to-frontend
```

Install the required dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL displayed in the terminal to access the application.

## 📊 Model Evaluation

The model is evaluated using the following performance metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- PR-AUC

The project also incorporates stratified cross-validation and threshold-based evaluation to examine model performance and prediction behavior.

## 🔮 Future Enhancements

- Expand the dataset using additional GitHub repositories and Pull Requests.
- Improve the detection of positive review-friction cases.
- Perform temporal and cross-repository validation.
- Enhance model explainability and feature analysis.
- Improve the quality of automated recommendations.
- Explore additional machine learning and code intelligence techniques.
- Deploy the application for public access.

## 👩‍💻 Author

**Yogita I J**

Computer Science and Engineering  
Artificial Intelligence and Machine Learning

GitHub: [Yogita-1327](https://github.com/Yogita-1327)

---

**GitInsight-AI — Making Pull Request reviews more intelligent, transparent, and efficient.**
