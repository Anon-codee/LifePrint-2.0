# LifePrint 2.0 – AI-Powered Personal Health Digital Twin

LifePrint 2.0 is an AI-powered personal health monitoring platform that uses personalized health baselines, machine learning, and longitudinal health data analysis to help users understand their health patterns.

## Execution Process

### Prerequisites
- Python 3.10+
- Node.js and npm
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/Anon-codee/LifePrint-2.0.git
cd LifePrint-2.0
```

### Step 2: Start the Backend

Open a terminal in the project root directory.

Create a Python virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment:

**Windows:**
```powershell
.\venv\Scripts\activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Start the backend server:

```bash
uvicorn main:app --reload
```

Backend runs at: `http://127.0.0.1:8000`

### Step 3: Start the Frontend

Open a second terminal.

Navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the frontend development server:

```bash
npm run dev
```

Open the local URL displayed in the terminal to access the application.

## Important Links

| Resource | Link |
|---|---|
| GitHub Repository | [LifePrint 2.0](https://github.com/Anon-codee/LifePrint-2.0) |
| Frontend – Live Demo | [Open LifePrint](https://lifeprint1.onrender.com/) |
| Backend – Live Server | [Open Backend](https://lifeprint1.onrender.com) |

## Disclaimer

LifePrint 2.0 is an educational and research prototype that currently uses synthetic health data. Its predictions are experimental estimates and have not been clinically validated. They should not be considered medical diagnoses or a substitute for professional medical advice.
