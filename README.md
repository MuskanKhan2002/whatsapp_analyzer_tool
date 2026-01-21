WhatsApp Chat Analyzer
A full-stack analytical tool designed to parse WhatsApp group chat exports and visualize user engagement patterns. This project was built as a 3-hour technical assessment to demonstrate proficiency in Python (FastAPI/Pandas) and React.


🚀 Features
The application fulfills the following core requirements:
1. File Parsing: Automatically extracts date, time, and user information from standard WhatsApp .txt exports.
2. Day-wise Analytics: Generates a graph for the last 7 days of chat history.
3. Active vs. New Users: Visualizes "Active Users" (who sent messages) and "New Users" (who joined/were added) using a dual-bar chart.
4. Loyalty Tracking: Identifies "Loyal Users" who were active for at least 4 out of the last 7 days.
5. Modern Tech Stack: Utilizes React for the UI and FastAPI with Pandas for high-performance backend data processing.

🛠️ Technical Architecture
1. Frontend: React.js with Chart.js for data visualization.
2. Backend: FastAPI (Python) for handling file uploads and API routing.
3. Data Science: Pandas for time-series analysis and user activity filtering.
4. Styling: Custom CSS (no external frameworks used).

📥 Installation & Setup
->Prerequisites
   Python 3.8+
   Node.js & npm

->Backend Setup
1. Navigate to the /backend directory.
2. Create a virtual environment: python -m venv venv.
3. Activate the environment:
     Windows: venv\Scripts\activate
     Mac/Linux: source venv/bin/activate
4. Install dependencies: pip install -r requirements.txt.
5. Start the server: uvicorn main:app --reload.

-> Frontend Setup
1. Navigate to the /frontend directory.
2. dependencies: npm install.
3. Start the application: npm start.
