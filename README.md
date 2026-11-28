# Independent-Life-PlannerIndependent Life Planner 🌱
A lightweight, local-first Streamlit planner for organizing safety essentials, personal budgeting, career-building projects and private notes. This repository is designed as a general-purpose planning tool; it does not encode anyone's personal case details.
Features
- Safety and document checklist
- Basic budget tracking in INR with CSV export
- AI/ML and freelance project tracking
- Private notes and JSON backup
- Local JSON persistence (planner_data.json)
Quick start (Windows)
1. Install Python 3.10+ from python.org and enable PATH.
2. Extract this repository ZIP to a folder.
3. Double-click run.bat (or run it from Command Prompt).
4. Streamlit opens the app in your browser.
Manual launch:
py -m pip install -r requirements.txt
py -m streamlit run app.py
Privacy
Data is stored in planner_data.json relative to the app's current working directory. Keep the folder private, use device encryption where available, and do not store passwords, banking credentials or sensitive medical details. Back up data securely. This is not a hardened security product.
Important limitations
- Not emergency services; if there is immediate danger, contact local emergency services (India: 112).
- Not a medical, legal, housing, financial or mental-health professional.
- Checklist entries and budget calculations are user-entered and not independently verified.
- No AI model, cloud account, or external API is required.
Repository layout
independent-life-planner/
├── app.py
├── requirements.txt
├── run.bat
├── README.md
└── tests/
License
MIT License (see LICENSE).
