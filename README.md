# Daily Reflection Decision Tree

A Flask-based deterministic decision tree application for daily reflection.

##  Features
- Rule-based decision system (no ML)
- Tracks:
  - Agency (internal/external)
  - Contribution (giving/receiving)
- Generates summary insight
- Clean UI using Flask

##  Tech Stack
- Python
- Flask

##  Run Locally

pip install -r requirements.txt  
python app.py  

Then open:
http://127.0.0.1:5000/

##  Design Approach
- Modular logic (main_logic.py)
- State handled via Flask sessions
- Deterministic decision flow
- Guardrails via controlled inputs

##  Future Improvements
- Streamlit UI
- Database storage
- API-based architecture

##  Author
Karan Rajput
