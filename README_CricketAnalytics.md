# 🏏 Cricket Analytics Hub – Player Search and Autocomplete

## 📌 Overview
**Cricket Analytics Hub** is a web-based platform designed for **player search, statistics visualization, and comparative analysis** across all three cricket formats – **ODI, T20, and Test**.  
The platform offers **dynamic data visualizations**, **interactive charts**, and **player-to-player comparisons** for both batting and bowling metrics.

Built with:
- **Flask** for backend routing and API integration
- **MySQL** for efficient, normalized data storage
- **Bootstrap, AJAX, and Chart.js** for an interactive, responsive frontend

The platform caters to cricket fans, journalists, analysts, and coaches who want to explore cricket statistics in a simple yet powerful interface.

---

## ✨ Features
- **Player Search & Autocomplete** – Quickly find players with instant search suggestions.
- **Dynamic Player Comparison** – Compare batting and bowling stats across ODI, T20, and Test formats.
- **Interactive Charts** – View runs, wickets, strike rates, economy rates, centuries, and more with **Chart.js**.
- **Toggle Between Batting & Bowling** – Switch views without page reloads.
- **Admin Management** – Manage user accounts with role-based access control.
- **Clustering-Based Similarity Search** – Find players with similar performance profiles using K-means clustering.

---

## 🛠 Tech Stack
### **Frontend**
- HTML5, CSS3, Bootstrap 5
- JavaScript, AJAX, Chart.js

### **Backend**
- Python (Flask Framework)
- MySQL Database

### **Architecture**
- **MVC (Model-View-Controller)** structure for scalability and maintainability.

---

## 📊 Data & Processing
- **Data Sources** – Public APIs, cricket statistics databases
- **Preprocessing** – Missing value handling, normalization, and unique player IDs
- **Database Design** – Normalized tables: `Players`, `BattingStats`, `BowlingStats`
- **Optimization** – Indexed queries for faster data retrieval

---

## 🚀 Installation & Setup

### **Prerequisites**
- Python 3.x
- MySQL Server
- pip (Python package manager)

### **Steps**
1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/cricket-analytics-hub.git
   cd cricket-analytics-hub
   ```

2. **Create & activate virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate   # Mac/Linux
   venv\Scripts\activate      # Windows
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Setup MySQL Database**
   - Create the database:
     ```sql
     CREATE DATABASE cricket_analytics;
     ```
   - Import schema from `database.sql`

5. **Configure database credentials**
   - Update `config.py` with your MySQL username/password.

6. **Run the application**
   ```bash
   flask run
   ```
   - Open: `http://127.0.0.1:5000`

---

## 📈 Example Visualizations
- **Batting Comparison:** Runs, Strike Rate, Hundreds/Fifties
- **Bowling Comparison:** Wickets, Economy Rate, 3/4/5-wicket hauls
- **Clustering:** Similar players grouped based on statistical similarity

---

## 🧪 Testing
- **Cross-browser Testing** – Verified on Chrome, Firefox, Edge
- **Responsiveness** – Tested on desktop and mobile
- **Performance** – Optimized SQL queries and minimized frontend load times

---

## 👥 Authors
- Gayathri Ramasamy  
- Gurupriya M  
- Nallamalli Murari  
- K Nithin  
- Dorai Sai Charan  
- **Vijay Gosu**  

---

## 📜 License
This project is licensed under the **MIT License**.

---

## 📚 References
Refer to the [Project Report](DBMS_CricketStatsAnalysis.pdf) for full methodology, related work, results, and analysis.
