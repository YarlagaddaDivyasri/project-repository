Smart Doc Checker
=================

👩‍💻 Team Project - Student Submission
--------------------------------------
This project was built as part of a learning exercise. The idea came from noticing how different documents in colleges and organizations often contradict each other and cause confusion.

🚨 Problem
-----------
Organizations, colleges, and companies have lots of documents (rules, contracts, policies, project guides).
After a while, contradictions show up:
- One doc says "submit before 10 PM", another says "submit before midnight".
- One says "2 weeks’ notice", another says "1 month".
- One circular says "75% attendance", another says "65%".

Checking these manually is boring, slow, and error-prone.

🎯 What We Built
----------------
We made a Smart Doc Checker Agent that can:
1. Upload 2–3 documents.
2. Find contradictions automatically.
3. Generate a simple report of conflicts.
4. Track how many documents are checked.
5. Monitor external updates (like a college policy page).

⚙️ Tools & Tech Used
---------------------
- Frontend: React + Tailwind CSS
- Backend: Python / Node.js (for AI processing)
- AI/NLP: For contradiction detection
- Flexprice API: Billing per doc/report
- Pathway API: External policy monitoring

🧪 How It Works (Basic Flow)
-----------------------------
1. User uploads documents.
2. AI scans them and looks for conflicting statements.
3. Conflicts are shown on the screen with explanations.
4. A report is generated and can be downloaded.
5. Usage count increases (for billing + tracking).
6. If an external page is updated, Pathway triggers re-check.

📊 Example Report
------------------
Conflict Detected:
- Doc A vs Doc B: Deadline mismatch → 10 PM vs Midnight
- HR Handbook vs Contract: Notice period mismatch → 2 weeks vs 1 month
- Circular 1 vs Circular 2: Attendance mismatch → 75% vs 65%

🚀 How to Run (Prototype)
--------------------------
git clone https://github.com/student-team/smart-doc-checker.git
cd smart-doc-checker
npm install   # frontend
pip install -r requirements.txt   # backend
npm start     # run frontend
python app.py # run backend

📌 Project Status
-----------------
- Basic upload + contradiction detection ✅
- Report generation ✅
- Usage counter ✅
- Flexprice integration (prototype) 🔄
- Pathway integration (mock example working) 🔄

🌱 Future Improvements
-----------------------
- Support for more document formats (PDF, Word).
- Multi-language document support.
- Better accuracy for contradiction detection.
- Cleaner UI with more visual reports.

👨‍👩‍👧 Team Members
---------------------
- Alice — Frontend
- Bob — Backend
- Charlie — AI/ML
- Dana — Integrations

📜 License
-----------
For educational use only.
