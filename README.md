# 🎯 AI Interview Question Generator

An AI-powered Interview Question Generator built using **n8n**, **OpenRouter API**, and **LLMs**. This automation generates personalized interview questions, sample answers, and preparation tips based on the user's target role and skills.

---

## 🚀 Features

* Generate role-specific interview questions
* Technical questions with sample answers
* Behavioral interview questions
* Scenario-based interview questions
* Interview preparation tips
* Supports multiple domains:

  * Data Analyst
  * AI/ML Engineer
  * Software Engineer
  * Java Developer
  * Full Stack Developer
  * Cyber Security Analyst
  * Cloud Engineer
  * And more...

---

## 🛠️ Tech Stack

* **n8n** – Workflow Automation
* **OpenRouter API** – AI Model Gateway
* **GPT-4o Mini / Nemotron 3 Ultra** – Large Language Models
* **Webhook Trigger** – User Input Handling

---

## 📋 Workflow Architecture

```text
User Input
     │
     ▼
When Chat Message Received
     │
     ▼
HTTP Request (OpenRouter API)
     │
     ▼
AI Model Processing
     │
     ▼
Edit Fields
(Extract AI Response)
     │
     ▼
Respond to Webhook
     │
     ▼
Formatted Interview Questions
```

---

## 📂 Workflow Nodes

### 1. When Chat Message Received

Receives user input such as:

```text
I am applying for a Data Analyst role.
Skills: SQL, Power BI, Excel, Python.
Generate interview questions with sample answers.
```

### 2. HTTP Request Node

Sends the request to OpenRouter API.

Example Model:

```json
{
  "model": "openai/gpt-4o-mini"
}
```

or

```json
{
  "model": "nvidia/nemotron-3-ultra-550b-a55b:free"
}
```

### 3. Edit Fields Node

Extracts only the AI response:

```javascript
{{$json.choices[0].message.content}}
```

Stores it as:

```json
{
  "response": "Generated Interview Questions..."
}
```

### 4. Respond to Webhook Node

Returns:

```javascript
{{$json.response}}
```

to the user.

---

## 🔧 Setup Instructions

### Step 1: Clone Repository

```bash
git clone https://github.com/yourusername/ai-interview-question-generator.git
```

### Step 2: Import Workflow

Import the provided n8n workflow JSON file.

### Step 3: Get OpenRouter API Key

Create an account at:

https://openrouter.ai

Generate an API key.

### Step 4: Configure HTTP Request Node

Headers:

```text
Authorization: Bearer YOUR_API_KEY
Content-Type: application/json
```

Endpoint:

```text
https://openrouter.ai/api/v1/chat/completions
```

### Step 5: Activate Workflow

Publish the workflow and start testing.

---

## 🧪 Sample Prompts

### Data Analyst

```text
I am applying for a Data Analyst role.
Skills: SQL, Power BI, Excel, Python.
Generate technical, behavioral, and scenario-based interview questions with sample answers.
```

### AI/ML Intern

```text
I am applying for an AI/ML Intern role.
Skills: Python, Machine Learning, Deep Learning, TensorFlow, Pandas, NumPy, SQL.
Generate interview questions with sample answers.
```

### DSA Preparation

```text
I am preparing for Software Engineer interviews.
Skills: Java, Data Structures and Algorithms, Trees, Graphs, Dynamic Programming.
Generate DSA interview questions with detailed solutions and complexity analysis.
```

---

## 📈 Future Improvements

* Resume-based interview generation
* ATS Resume Analysis
* Mock Interview Mode
* Voice-based Interview Practice
* Interview Scoring System
* Multi-language Support
* PDF Export

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome.

Feel free to fork the project and submit a pull request.

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

Pardhu Chinnam

Built with ❤️ using n8n and AI.
