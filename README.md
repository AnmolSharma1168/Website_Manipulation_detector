# 🛡️ Web Manipulation Detection System

A Chrome extension + Spring Boot REST API that detects dark patterns on websites in real-time. Scans visible text for urgency, scarcity & social pressure tactics using 30+ regex rules, highlights manipulative elements with warnings, and logs scan results to MySQL.

---

## 🚀 Features

- **Real-time scanning** — Detects manipulative text the moment you visit a page
- **30+ detection rules** — Regex-based pattern matching across 3 categories
- **Visual highlighting** — Flags dark patterns directly on the page with red borders and tooltips
- **Confidence scoring** — Each detection gets a weighted score (0–100)
- **Scan history** — Logs every scan to MySQL with full pattern details
- **Offline fallback** — Works even when backend is down using client-side rules
- **Health monitoring** — Live backend status indicator in the extension popup

---

## 🔍 Detection Categories

| Category | Description | Example Patterns |
|----------|-------------|-----------------|
| **Urgency** 🕐 | Time-based pressure to rush decisions | *"Hurry!"*, *"Act now"*, *"Limited time"*, *"Flash sale"* |
| **Scarcity** 📦 | Fake low-stock warnings to trigger FOMO | *"Only 3 left"*, *"Almost gone"*, *"Limited stock"* |
| **Pressure** 👥 | Social proof manipulation | *"47 people watching"*, *"Selling fast"*, *"Best seller"* |

---

## 🏗️ Architecture

```
┌─────────────────────┐     POST /analyze      ┌──────────────────────┐
│   Chrome Extension   │ ──────────────────────▶ │  Spring Boot Backend │
│   (JavaScript)       │ ◀────────────────────── │  (Java REST API)     │
│                      │     {flags, score}      │                      │
│  • DOM scanning      │                         │  • 30+ regex rules   │
│  • Text extraction   │     POST /scan-log      │  • Scoring engine    │
│  • Red highlighting  │ ──────────────────────▶ │  • JPA persistence   │
│  • Local fallback    │                         │                      │
└─────────────────────┘                          └──────────┬───────────┘
                                                            │
                                                            ▼
                                                 ┌──────────────────┐
                                                 │   MySQL Database  │
                                                 │  • scan_log      │
                                                 │  • detected_pattern│
                                                 └──────────────────┘
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Java 17 · Spring Boot 3.3 · Spring Data JPA |
| Database | MySQL 8.0 |
| Extension | JavaScript · Chrome Manifest V3 |
| Testing | JUnit 5 · Spring Boot Test |
| Build | Maven 3.9+ |

---

## ⚡ Quick Start

### Prerequisites
- Java 17+
- Maven 3.9+
- MySQL 8.0+
- Google Chrome

### 1. Clone the repository
```bash
git clone https://github.com/AnmolSharma1168/Website_Manipulation_detector.git
cd Website_Manipulation_detector
```

### 2. Set up MySQL
```sql
CREATE DATABASE manipulation_detector;
```

### 3. Configure database credentials
Edit `backend/src/main/resources/application.properties`:
```properties
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD
```

### 4. Start the backend
```bash
cd backend
mvn spring-boot:run
```
The API will be available at `http://localhost:8080`

### 5. Load the Chrome Extension
1. Open Chrome → navigate to `chrome://extensions`
2. Enable **Developer mode** (top-right toggle)
3. Click **Load unpacked** → select the `extension/` folder
4. Pin the extension to your toolbar

### 6. Start scanning!
Visit any website → click the 🛡️ shield icon → click **Scan Page**

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/analyze` | Analyze text for dark patterns |
| `GET` | `/health` | Backend health check |
| `POST` | `/scan-log` | Save scan results to database |

### Example Request
```bash
curl -X POST http://localhost:8080/analyze \
  -H "Content-Type: application/json" \
  -d '{"text": "Hurry! Only 3 left in stock!"}'
```

### Example Response
```json
{
  "flags": ["urgency", "scarcity"],
  "confidence": 1.0,
  "score": 100,
  "clean": false
}
```

---

## 📁 Project Structure

```
Website_Manipulation_detector/
├── backend/
│   ├── pom.xml
│   └── src/main/java/com/detector/
│       ├── ManipulationDetectorApplication.java
│       ├── controller/
│       │   ├── AnalyzeController.java
│       │   └── ScanLogController.java
│       ├── model/
│       │   ├── AnalyzeRequest.java
│       │   ├── AnalyzeResponse.java
│       │   ├── DetectedPattern.java
│       │   ├── ScanLog.java
│       │   └── ScanLogRequest.java
│       ├── repository/
│       │   ├── DetectedPatternRepository.java
│       │   └── ScanLogRepository.java
│       └── service/
│           ├── DetectionService.java
│           └── ScanLogService.java
├── extension/
│   ├── manifest.json
│   ├── popup.html
│   ├── popup.js
│   ├── content.js
│   ├── background.js
│   └── styles.css
└── demo-test-page.html
```

---

## 🧪 Running Tests

```bash
cd backend
mvn test
```

---

## 📊 Database Schema

**`scan_log`** — Stores each scan event
| Column | Type | Description |
|--------|------|-------------|
| id | BIGINT | Primary key |
| url | VARCHAR(2048) | Scanned page URL |
| domain | VARCHAR(255) | Domain name |
| page_title | VARCHAR(512) | Page title |
| scanned_at | DATETIME | Timestamp |
| total_patterns_found | INT | Count of patterns detected |
| page_score | INT | Overall manipulation score |

**`detected_pattern`** — Individual patterns found per scan
| Column | Type | Description |
|--------|------|-------------|
| id | BIGINT | Primary key |
| scan_id | BIGINT | FK → scan_log |
| pattern_text | VARCHAR(1000) | The manipulative text |
| category | VARCHAR(50) | urgency / scarcity / pressure |
| score | INT | Pattern score |
| confidence | DOUBLE | Confidence level (0.0–1.0) |

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
