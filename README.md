<div align="center">
  
# ⚾ **SQL & Machine Learning Foundation Lab** ⚾

### *Reading Data from SQLite Databases with Python & Pandas*

[![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/)

<br>

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=22&duration=3000&pause=1000&color=3776AB&center=true&vCenter=true&width=600&lines=Welcome+to+the+SQL+Data+Lab!;Learn+SQL+with+Python+%26+Pandas;Explore+the+Baseball+Database;Master+Data+Reading+Techniques" alt="Typing SVG" />

</div>

---

## 📋 **Table of Contents**

- [📖 Project Overview](#-project-overview)
- [📂 Project Structure](#-project-structure)
- [🗄️ Dataset: `baseball.db`](#️-dataset-baseballdb)
- [📓 Notebook: `01b_LAB_Reading_Data.ipynb`](#-notebook-01b_lab_reading_dataipynb)
- [🚀 Getting Started](#-getting-started)
- [📊 Lab Exercises](#-lab-exercises)
- [🏆 Results](#-results)
- [📜 License](#-license)

---

## 📖 **Project Overview**

<div align="center">
  
| Feature | Description |
|:--------|:------------|
| 🎯 **Objective** | Learn how to read and query SQLite databases using Python and Pandas |
| 🧠 **Topic** | Machine Learning Foundation — Section 1, Part b: Reading Data |
| 🛠️ **Tools** | `Python`, `Pandas`, `SQLite3`, `Jupyter Notebook` |
| 🏏 **Data** | Historical baseball All-Star game data |
| 📚 **Level** | Beginner to Intermediate |

</div>

<br>

<p align="center">
  <img src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExYzVlNjg3YzQ3YzQ5YjQ5YzQ5YjQ5YzQ5YjQ5YzQ5YjQ5YzQ5YjQ5fHM%3D&giphy.gif" width="0" height="0" />
</p>

<details>
<summary>🎯 <strong>Click to expand: What you'll learn</strong></summary>
<br>

- ✅ Connect to SQLite databases using `sqlite3` in Python
- ✅ Execute SQL queries with `pandas.read_sql()`
- ✅ Read and explore database tables
- ✅ Query the `sqlite_master` table to discover database schema
- ✅ Perform aggregations and joins to analyze baseball player data
- ✅ Identify top-performing players using SQL `GROUP BY`, `ORDER BY`, and `LIMIT`

</details>

---

## 📂 **Project Structure**

```mermaid
graph TD
    A[📁 SQL-project02-jupytor] --> B[📓 01b_LAB_Reading_Data.ipynb]
    A --> C[📁 data/]
    C --> D[🗄️ baseball.db]
    A --> E[📖 README.md]
    
    style A fill:#2d3748,color:#fff,stroke:#4a5568,stroke-width:2px
    style B fill:#f6ad55,color:#1a202c,stroke:#ed8936,stroke-width:2px
    style C fill:#48bb78,color:#1a202c,stroke:#38a169,stroke-width:2px
    style D fill:#4299e1,color:#fff,stroke:#3182ce,stroke-width:2px
    style E fill:#9f7aea,color:#fff,stroke:#805ad5,stroke-width:2px
```

```
📦 SQL-project02-jupytor
├── 📓 01b_LAB_Reading_Data.ipynb   # Jupyter Notebook with lab exercises
├── 📁 data/
│   └── 🗄️ baseball.db              # SQLite database (baseball stats)
└── 📖 README.md                     # Project documentation (you are here)
```

---

## 🗄️ **Dataset: `baseball.db`**

<div align="center">
  
### 🏟️ *Historical Baseball All-Star Game Data*

</div>

The **`baseball.db`** file is a **SQLite database** located in the [`data/`](./data/) directory. It contains historical records of Major League Baseball All-Star games.

### 📊 **Database Schema**

| Table Name | Description |
|:-----------|:------------|
| `allstarfull` | Complete All-Star game player appearances |
| *(other tables)* | Additional baseball statistics tables |

### 📋 **`allstarfull` Table Columns**

| Column | Type | Description |
|:-------|:-----|:------------|
| `playerID` | TEXT | Unique identifier for each player |
| `yearID` | INTEGER | Year of the All-Star game |
| `GP` | INTEGER | Games played |
| `startingPos` | INTEGER | Starting position on the field |

> 💡 **Note:** The database also contains other tables that can be explored using the `sqlite_master` query technique demonstrated in the notebook.

---

## 📓 **Notebook: `01b_LAB_Reading_Data.ipynb`**

<div align="center">
  
### 🧪 *Interactive Lab with Step-by-Step Exercises*

</div>

The main notebook [`01b_LAB_Reading_Data.ipynb`](./01b_LAB_Reading_Data.ipynb) is a **Jupyter Notebook** that guides you through reading and querying the baseball database.

### 📑 **Notebook Contents**

| Section | Description |
|:--------|:------------|
| **1. Imports** | Importing `sqlite3`, `pandas`, and `pandas.io.sql` |
| **2. Lab Exercise** | Step-by-step instructions for reading database files |
| **3. Solution** | Complete code with SQL queries and Pandas integration |
| **4. Bonus Analysis** | Finding the top 3 all-time best baseball players |

### 🔑 **Key Code Snippet**

```python
import sqlite3 as sq3
import pandas.io.sql as pds
import pandas as pd

# Connect to the database
path = 'data/baseball.db'
con = sq3.Connection(path)

# Query all All-Star data
query = """
SELECT *
    FROM allstarfull
    ;
"""
allstar_observations = pd.read_sql(query, con)

# Explore database tables
all_tables = pd.read_sql('SELECT * FROM sqlite_master', con)
```

---

## 🚀 **Getting Started**

### ✅ **Prerequisites**

- Python 3.7+
- Jupyter Notebook or JupyterLab
- Required Python packages:

```bash
pip install pandas sqlite3
```

> ⚠️ `sqlite3` is included in Python's standard library — no additional installation needed!

### ▶️ **Running the Notebook**

```bash
# Clone the repository
git clone https://github.com/your-username/SQL-project02-jupytor.git
cd SQL-project02-jupytor

# Launch Jupyter Notebook
jupyter notebook 01b_LAB_Reading_Data.ipynb
```

Or open it directly in **VS Code**:

```bash
code 01b_LAB_Reading_Data.ipynb
```

---

## 📊 **Lab Exercises**

<div align="center">

| # | Exercise | Status |
|:-:|:---------|:------:|
| 1️⃣ | Create a connection to `baseball.db` | ✅ Complete |
| 2️⃣ | Read all data from the `allstarfull` table | ✅ Complete |
| 3️⃣ | Explore database schema via `sqlite_master` | ✅ Complete |
| 4️⃣ | Find the top 3 all-time best baseball players | ✅ Complete |

</div>

### 🏆 **Top 3 All-Time Best Baseball Players**

The lab includes a bonus analysis to find the top 3 players based on:
- **Most All-Star games played** (`GP`)
- **Best average starting position** (`startingPos`)

```sql
SELECT playerID, 
       SUM(GP) AS num_games_played, 
       AVG(startingPos) AS avg_starting_position
FROM allstarfull
GROUP BY playerID
ORDER BY num_games_played DESC, 
         avg_starting_position ASC
LIMIT 3;
```

---

## 🏆 **Results**

<div align="center">

### ⭐ *Top 3 All-Star Players*

| Rank | Player ID | Games Played | Avg Position |
|:----:|:----------|:------------:|:------------:|
| 🥇 | **Hank Aaron** | `24` | `7.29` |
| 🥈 | **Stan Musial** | `20` | `7.10` |
| 🥉 | **Willie Mays** | `20` | `7.15` |

</div>

---

## 📜 **License**

<div align="center">

```
Machine Learning Foundation (C) 2020 IBM Corporation
```

*This project is part of the IBM Machine Learning Foundation curriculum.*

<br>

---

### ⭐ **If you found this project helpful, consider giving it a star!** ⭐

<br>

[![GitHub stars](https://img.shields.io/github/stars/your-username/SQL-project02-jupytor?style=social)](https://github.com/your-username/SQL-project02-jupytor)
[![GitHub forks](https://img.shields.io/github/forks/your-username/SQL-project02-jupytor?style=social)](https://github.com/your-username/SQL-project02-jupytor)

<br>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer&text=Happy%20Coding!%20🚀&fontSize=30&fontAlignY=70" />
</p>

</div>