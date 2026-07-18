# AI Internship - Task 3: Model Deployment

## Project Overview

This project deploys a Machine Learning classification model using Flask and Docker.

## Technologies Used

- Python
- Flask
- Scikit-learn
- Joblib
- Docker

## Run Locally

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the API:

```bash
python app.py
```

The API will run at:

```
http://localhost:5000
```

Prediction endpoint:

```
POST /predict
```

Sample request:

```json
{
  "features": [ ... ]
}
```