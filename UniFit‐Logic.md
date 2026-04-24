# 🤖 Core Engines: UniFit & UniChance

Our intelligence layer consists of two primary services that analyze data in real-time.

## 🧠 UniFit: Multi-Dimensional Matching
We evaluate student profiles across three pillars:
1.  **Academic Match**: GPA, SAT/ACT, and language proficiency (IELTS, TOEFL, TestDaF, JLPT).
2.  **Cultural Vibe**: ML-based alignment between student interests and university DNA.
3.  **Financial Fit**: Total cost of ownership (TCO) including tuition, living, and grants.

## 📊 Admission Thresholds (UI Badges)
Our `ai_scoring.py` triggers specific badges when these mathematical thresholds are met:
- **Your Vibe**: Mismatch < 14%.
- **Top Match**: Academic mismatch < 22%.
- **Likely Grant**: Scholarship probability > 65%.
- **Paid Admission**: Standard admission probability > 45%.

## 🔍 Semantic Search
Using `multilingual-e5` embeddings, we map natural language interests to program modules, ensuring students find programs they didn't even know existed.
