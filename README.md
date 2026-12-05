# CAPTCHA-Less Student Login Portal Using Machine Learning

## About the Project

This project is a student login portal that uses machine learning to detect bots without using traditional CAPTCHA.

Instead of asking users to solve image or text puzzles, the system analyzes their behavior while interacting with the login page. It collects information such as mouse movements, clicks, typing speed, scrolling activity, and time spent on the page.

The collected data is processed by three machine learning and deep learning models: Random Forest, LSTM, and CNN. Their predictions are combined to calculate a final score, which is used to decide whether a login attempt should be allowed, restricted, or blocked.

## Technologies Used

- HTML, CSS, JavaScript
- Python and Flask
- Scikit-learn
- TensorFlow / Keras
- Pandas and NumPy
- Joblib and H5

## Machine Learning Models

The project uses three different models to analyze user behavior.

### 1. Random Forest

Random Forest analyzes numerical behavioral data such as mouse movements, clicks, typing speed, scroll depth, and time spent on the page.

It also uses text features extracted through `CountVectorizer` with 2-gram and 3-gram techniques.

The classifier uses 100 decision trees to generate a prediction.

### 2. LSTM (Long Short-Term Memory)

LSTM is used to analyze typing patterns over time. It processes a sequence of typing intervals to identify differences between human and automated typing behavior.

Model configuration:
- 64 LSTM units
- Adam optimizer
- Binary cross-entropy loss
- Sigmoid activation

### 3. CNN (Convolutional Neural Network)

A 1D CNN is used to analyze numerical behavioral features.

It consists of a Conv1D layer with 16 filters, followed by ReLU activation, Flatten, Dense, and Sigmoid output layers.

## How It Works

1. A student opens the login page and enters their email and password.
2. JavaScript collects behavioral information such as mouse movements, clicks, typing intervals, and scrolling activity.
3. The collected information is sent to the Flask backend through the `/predict` endpoint.
4. The backend processes the data using the three trained models.
5. Each model generates a prediction.
6. The predictions are combined using a weighted scoring method.

The final score is calculated as:

`Final Score = (0.5 × Random Forest) + (0.3 × LSTM) + (0.2 × CNN)`

The system uses the following thresholds:

| Score | Decision |
|---|---|
| 0.90 or above | Block |
| 0.80 – 0.89 | Restrict |
| Below 0.80 | Allow |

Additional behavioral rules are also used to adjust the final score.

## Project Structure

The main frontend files include:

| File | Purpose |
|---|---|
| `index.htm` | Student login page |
| `signup.htm` | Student registration page |
| `dashboard.htm` | Dashboard after login |
| `auth.js` | Login logic and behavioral tracking |
| `style.css` | Frontend styling |

The Flask backend handles incoming requests, loads the trained models, and processes predictions.

## Running the Project Locally

**1. Clone the repository**

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd <PROJECT_FOLDER>
```

**2. Create a virtual environment**

```bash
python -m venv venv
```

Activate it:

Windows:
```bash
venv\Scripts\activate
```

Linux / macOS:
```bash
source venv/bin/activate
```

**3. Install the required libraries**

```bash
pip install flask numpy pandas scikit-learn tensorflow joblib
```

Or, if the repository contains a requirements file:

```bash
pip install -r requirements.txt
```

**4. Start the Flask server**

```bash
python app.py
```

**5. Open the application**

Visit `http://127.0.0.1:5000/` in your browser.

Make sure the trained model files are available in their expected locations before running predictions.

## Current Limitations

There are a few issues in the current implementation that need improvement:

- Passwords are stored in browser `localStorage`, which is not secure.
- The frontend currently sends hardcoded behavioral data instead of consistently using the actual collected activity.
- The LSTM model has a mismatch between its training features and prediction input.
- Some login logic is duplicated in the frontend.
- Random score adjustments can affect prediction consistency.
- The models use synthetic/demo datasets rather than validated real-world behavioral data.
- Some human-behavior detection rules are hardcoded.

Because of these limitations, the project is currently a demonstration of machine-learning-based bot detection and should not be used as a production authentication system.

## Future Improvements

- Implement secure password hashing and server-side authentication.
- Use actual browser activity for model predictions.
- Fix the feature mismatch between model training and prediction.
- Train and test models using real-world datasets.
- Improve detection accuracy and reduce false positives.
- Add proper model evaluation using precision, recall, and F1-score.
- Improve backend security and deploy the application.

## Project Purpose

The main purpose of this project is to explore how machine learning and behavioral analysis can be used to identify automated login attempts without depending on traditional CAPTCHA systems.
