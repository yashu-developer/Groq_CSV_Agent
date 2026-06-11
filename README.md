# 📊 Groq Data Assistant AI

An AI-powered Data Analysis Assistant built with **Streamlit**, **Groq**, **LangChain**, and **Pandas** that allows users to:

* Upload CSV files
* Ask questions about their data using natural language
* Generate AI-powered visualizations
* Perform instant data analysis without writing code

---

## 🚀 Features
<img width="1888" height="812" alt="image" src="https://github.com/user-attachments/assets/82b02ddb-18d6-40ad-a435-741cb7dcb661" />


### 💬 Chat with Your Data

Ask questions such as:

* What is the average sales value?
* Which category has the highest revenue?
* Show summary statistics.
* How many missing values exist?

The AI agent analyzes your dataframe and provides intelligent answers.

### 📊 AI-Powered Visualizations

Generate charts using natural language prompts:

* Bar Charts
* Line Charts
* Scatter Plots
* Histograms
* Box Plots
* Correlation Heatmaps

Example prompts:

```text
Show a bar chart of the top 10 products by sales

Create a histogram of age distribution

Generate a correlation heatmap
```

### ⚡ Powered by Groq LLM

Uses:

* Llama 3.3 70B Versatile
* Groq Inference Engine
* LangChain Agents

for ultra-fast responses.

---

## 🛠️ Tech Stack

* Python
* Streamlit
* Pandas
* Matplotlib
* Seaborn
* LangChain
* LangChain Experimental
* Groq API

---

## 📂 Project Structure

```bash
Groq-Data-Assistant-AI/
│
├── app.py
├── requirements.txt
├── README.md
└── sample_data.csv
```

---

## 📦 Installation

### Clone Repository

```bash
git clone https://github.com/your-username/Groq-Data-Assistant-AI.git

cd Groq-Data-Assistant-AI
```

### Create Virtual Environment

```bash
python -m venv venv
```

#### Windows

```bash
venv\Scripts\activate
```

#### Linux / Mac

```bash
source venv/bin/activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Requirements.txt

```txt
streamlit
pandas
matplotlib
seaborn
langchain
langchain-groq
langchain-experimental
tabulate
```

---

## 🔑 Get Your Groq API Key

1. Create an account on Groq
2. Generate an API Key
3. Enter the key in the application sidebar

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

The application will launch at:

```text
http://localhost:8501
```

---

## 💻 How It Works

### Step 1

Enter your Groq API Key.

### Step 2

Upload a CSV file.

### Step 3

Choose one of the two tabs:

#### 💬 Chat with Data

Ask questions about the uploaded dataset.

#### 📊 AI Visualizations

Describe the chart you want to generate.

Example:

```text
Show a scatter plot between Sales and Profit
```

The AI automatically creates and displays the visualization.

---

## 📸 Application Preview

### Data Analysis Tab

```text
📄 Data Preview
💬 Ask a question about this data
🤖 AI-generated insights
```

### Visualization Tab

```text
📊 Chat to Generate Charts
📈 AI Visualization Generator
```

---

## 🔥 Example Questions

```text
What is the average salary?

Which product generated the highest revenue?

How many rows and columns are in the dataset?

Find missing values in the dataset.

Show top 5 customers by sales.
```

---

## 🎯 Future Enhancements

* Multiple file uploads
* Excel (.xlsx) support
* Download generated charts
* Dashboard generation
* PDF report export
* Conversational memory
* SQL database connectivity

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a Pull Request

---

## 📜 License

Licensed under the MIT License.

---

## 👨‍💻 Author

**Yashswini Thakre**

Built with ❤️ using Streamlit, LangChain, and Groq AI.
