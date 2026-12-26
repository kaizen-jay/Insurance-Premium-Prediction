# Insurance Premium Prediction API

A FastAPI service that takes a few details about a person and predicts which insurance premium category they fall into: **Low**, **Medium** or **High**. It returns the model's confidence and the probability for each category too.

It predicts a category, not a premium amount in rupees.

## How it works

You send ordinary details such as age, height and weight. Before they reach the model, the API turns them into the features it was trained on.

| You send | The model sees |
| --- | --- |
| `weight`, `height` | `bmi` |
| `age` | `age_group` |
| `smoker`, `bmi` | `lifestyle_risk` |
| `city` | `city_tier` |
| `income_lpa`, `occupation` | used as they are |

The rules behind the derived features:

- **Age group:** under 25 is `young`, 25 to 44 is `adult`, 45 to 59 is `middle_aged`, 60 and above is `senior`.
- **Lifestyle risk:** `high` for a smoker with BMI over 30, `medium` for any other smoker or anyone with BMI over 27, `low` otherwise.
- **City tier:** 1, 2 or 3, based on city lists in the code.

The model is a scikit-learn pipeline that one-hot encodes the text features and passes everything to a random forest classifier.

## Running it locally

You'll need Python 3.13.

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install fastapi==0.116.1 uvicorn==0.35.0 pydantic==2.11.7 scikit-learn==1.6.1 pandas
uvicorn main:app --reload
```

Run the last command from the project root, because the model is loaded from a relative path. Then open http://127.0.0.1:8000/docs to try the API in your browser.

Keep scikit-learn at 1.6.1. The saved model was built with that version.

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/` | Welcome message |
| GET | `/health` | Status and model version |
| POST | `/predict` | Premium category prediction |

### Example

```bash
curl -X POST http://127.0.0.1:8000/predict \
  -H "Content-Type: application/json" \
  -d '{
    "age": 30,
    "weight": 70,
    "height": 1.75,
    "income_lpa": 10,
    "smoker": false,
    "city": "Mumbai",
    "occupation": "private_job"
  }'
```

```json
{
  "predicted_category": {
    "predicted_category": "Medium",
    "confidence": 0.59,
    "class_probabilities": {
      "High": 0.08,
      "Low": 0.33,
      "Medium": 0.59
    }
  }
}
```

### Input fields

| Field | Type | Rules |
| --- | --- | --- |
| `age` | integer | 1 to 119 |
| `weight` | number | kilograms, above 0 |
| `height` | number | **metres**, above 0 and below 2.5 |
| `income_lpa` | number | annual income in lakhs, above 0 |
| `smoker` | boolean | `true` or `false` |
| `city` | string | extra spaces and letter case are cleaned up |
| `occupation` | string | `retired`, `freelancer`, `student`, `government_job`, `business_owner`, `unemployed` or `private_job` |

## Project structure

```
.
├── main.py              # FastAPI app and routes
├── schema/
│   └── user_input.py    # Input validation and derived features
├── model/
│   ├── predict.py       # Model loading and prediction
│   └── model.pkl        # Trained pipeline
├── config/
│   └── city_tier.py     # City lists
└── requirements.txt
```

## Known issues

- Tier 1 cities are currently treated as tier 3.
- `/health` reports `model_loaded: false` even when the model is loaded.
- The prediction is nested under a repeated `predicted_category` key.
- `requirements.txt` contains local macOS paths, so `pip install -r requirements.txt` won't work on another machine.
