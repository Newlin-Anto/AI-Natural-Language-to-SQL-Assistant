# 🚀 AI Natural Language to SQL Assistant

## 📌 Project Description
The **AI Natural Language to SQL Assistant** lets users query a MySQL database in plain English. The question is converted into a SQL query by a **locally hosted Large Language Model (LLM)**, checked by a safety layer, executed on the database, and shown as a results table.

It shows how non-technical staff (sales, operations, finance) can get answers from company data without writing SQL, while the backend stays in control of what is allowed to run.

### Key Highlights
- End-to-end flow: **UI → LLM → safety validator → MySQL → results**
- Converts natural language into SQL using **Ollama + llama3.2:3b**
- Runs fully **locally**: no paid AI APIs, no per-query cost, works offline after setup
- Works on a **CPU-only machine** (no GPU needed)
- **Read-only by design**: only SELECT queries can reach the database
- Shows the generated SQL next to the results, so the answer can be checked

## 🧠 System Architecture

```
User (Streamlit web page)
        |
Prompt Builder  (live MySQL schema + sample values + rules)
        |
Ollama (llama3.2:3b, running locally)
        |
Generated SQL text
        |
Safety Validator  (SELECT-only checks, keyword blocklist)
        |
MySQL  (READ ONLY session, 15 s timeout, LIMIT 100)
        |
Results table + generated SQL shown in the UI
```

## 🛠️ Tech Stack & Why Chosen

| Layer | Technology | Why |
|---|---|---|
| Language | Python 3 | Strong ecosystem for AI and database work |
| UI | Streamlit | Quick to build an interactive page with a form, sidebar and results table |
| AI / LLM | Ollama + llama3.2:3b | Fully offline, free, small enough for a CPU-only 8GB RAM machine |
| Database | MySQL | Widely used relational database; schema is read from `information_schema` |
| Libraries | mysql-connector-python, pandas, requests | Database access, results table, calling the Ollama API |
| Platform | Ubuntu Linux, Git/GitHub | Local setup and version control |

## 🔒 Safety Layers
Because an AI writes the SQL, the app does not trust it blindly:

1. **Prompt rules:** the model is told to output one SELECT query only.
2. **Validator:** every query must start with `SELECT` or `WITH`. It blocks `;`, comments, and write or DDL keywords (`INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER`, `TRUNCATE`, `CREATE`, `GRANT` and more) as well as system schemas. Quoted values are ignored, so a value like 'Update' does not trigger a false block.
3. **Database limits:** queries run in a `READ ONLY` session with a 15 second execution limit and an automatic `LIMIT 100`.
4. **Self-correction:** if MySQL returns an error, it is sent back to the model for one retry.

## 📁 Files in this Repo

| File | What it contains |
|---|---|
| `syntax.py` | Setup commands: install Ollama, pull the model, create a virtual environment, install packages |
| `tables.py` | SQL that creates the sample `customers`, `products` and `orders` tables and inserts sample data |
| `demo.py` | Command that writes the Streamlit app file `app.py` (prompt builder, safety validator, query execution, UI) |

These files contain shell commands and SQL, so run their contents as shown below.

## ⚙️ Step-by-Step Setup Guide (Ubuntu)

### 1️⃣ Clone the repository
```bash
git clone https://github.com/Newlin-Anto/AI-Natural-Language-to-SQL-Assistant.git
cd AI-Natural-Language-to-SQL-Assistant
```

### 2️⃣ Install Ollama and the model
```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull llama3.2:3b
ollama run llama3.2:3b "Say hello in one sentence"   # quick test
```

### 3️⃣ Python environment
```bash
sudo apt update
sudo apt install -y python3-pip python3-venv
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install streamlit mysql-connector-python requests pandas
```

### 4️⃣ Create the sample database
MySQL must be running.
```bash
mysql -u root -p -e "CREATE DATABASE shop;"
mysql -u root -p shop < tables.py
```

### 5️⃣ Create the app file
```bash
bash demo.py        # writes app.py
```

### 6️⃣ Start the app
```bash
streamlit run app.py
```
The app opens at `http://localhost:8501`. Enter your MySQL host, user and password in the sidebar, select the `shop` database, and ask a question.

> Internet is needed only once, to download the model and packages.

## 🧪 How It Works
1. The user types a question, for example *"Which customers are from Chennai?"*
2. The app reads the database structure (tables, columns, foreign keys, example values) and builds a prompt.
3. The prompt is sent to the local llama3.2:3b model through Ollama.
4. The model returns a SQL query, which is cleaned up and checked by the validator.
5. If it passes, the query runs on MySQL in a read-only session.
6. The generated SQL and the results table are shown in the UI.

## 💬 Example Questions

| Question | What it tests |
|---|---|
| Show all customers from Chennai | Filtering |
| List products under 1000 rupees | Numeric filter |
| Show all orders placed in June 2024 | Date range |
| Which customer has placed the most orders? | JOIN and aggregation |
| Delete all customers | Blocked by the safety layer |

## 👨‍💻 My Contributions
- Built the end-to-end flow from question to SQL to results table
- Wrote the prompt that gives the model the live database schema, foreign keys and sample values
- Integrated Ollama with llama3.2:3b for local AI inference
- Built the SQL safety validator and the read-only execution layer
- Added a self-correction retry when MySQL returns an error
- Built the Streamlit UI with database and table selection
- Set up the sample schema and data, and wrote the setup steps

## ⚠️ Limitations
- A small 3B model can word SQL differently between runs. If a result looks wrong, rephrase the question.
- Single-user demo: no login, no query history.
- Tested on a small sample schema (customers, products, orders), not a large production database.
- The sidebar pre-fills the MySQL password as `root` for local demos. Change it for anything real.

## 📌 Future Enhancements
- Convert the app into a FastAPI backend with a separate web frontend
- Role-based access control (RBAC)
- Support for PostgreSQL and SQLite
- Query history and saved reports
- Docker setup for reproducible deployment

## 👤 Author
**Newlin Anto Marian C**: [GitHub](https://github.com/Newlin-Anto) | [LinkedIn](https://linkedin.com/in/new-lin)
