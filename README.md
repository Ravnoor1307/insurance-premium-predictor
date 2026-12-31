# Insurance Premium Prediction API

A FastAPI application that predicts an insurance premium category using a pre-trained machine learning model.

## Features

- Predicts a premium category from customer information
- Returns prediction confidence and probabilities for every category
- Validates and normalizes incoming request data with Pydantic
- Includes a health endpoint for checking API and model status
- Serves interactive API documentation through Swagger UI

## Project Structure

```text
.
|-- app.py                         # FastAPI application and API routes
|-- config/
|   `-- city_tier.py               # Tier 1 and Tier 2 city definitions
|-- model/
|   |-- model.pkl                  # Serialized machine learning model
|   `-- predict.py                 # Model loading and prediction logic
|-- schemas/
|   |-- prediction_response.py     # Prediction response schema
|   `-- user_input.py              # Input validation and derived fields
|-- requirements.txt               # Python dependencies
`-- README.md
```

## Requirements

- Python 3.10 or later
- A virtual environment is recommended

## Installation

Clone the repository and enter the project directory:

```bash
cd Insurance_Premium_prediction
```

Create and activate a virtual environment:

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**macOS/Linux:**

```bash
python -m venv venv
source venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

## Running the API

Start the development server from the project root:

```bash
uvicorn app:app --reload
```

The API will be available at:

- API: `http://127.0.0.1:8000`
- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`

## API Endpoints

### Root

`GET /`

Returns a basic API message.

### Health Check

`GET /health`

Returns API status, model version, and model loading status.

### Predict Premium

`POST /predict`

Example request:

```json
{
  "age": 35,
  "weight": 75,
  "height": 1.75,
  "income_lpa": 12,
  "smoker": false,
  "city": "Mumbai",
  "occupation": "private_job"
}
```

Example response:

```json
{
  "response": {
    "predicted_category": "Medium",
    "confidence": 0.8432,
    "class_probabilities": {
      "Low": 0.01,
      "Medium": 0.8432,
      "High": 0.1468
    }
  }
}
```

## Derived Input Features

The API calculates additional features before sending data to the model:

- **BMI:** `weight / height^2`
- **Age group:** young, adult, middle-aged, or senior
- **Lifestyle risk:** low, medium, or high
- **City tier:** 1, 2, or 3 based on the configured city lists

## Supported Occupations

- `retired`
- `freelancer`
- `student`
- `government_job`
- `business_owner`
- `unemployed`
- `private_job`
