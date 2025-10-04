Prompt Engineering – Week 7
1. Misclassified Messages Table & JSON Array

Prompt:

List 3 misclassified messages in table form and JSON array of their IDs.


Example Output (Markdown Table):

ID	Text	True Label	Predicted Label	Predicted Confidence	Note
a1	I'm so happy	positive	negative	0.95	sarcasm
a7	Not sure if this is correct	neutral	negative	0.92	ambiguous
a13	Great job on the presentation	positive	neutral	0.91	typo

Example Output (JSON Array):

["a1", "a7", "a13"]

2. Call Model via API and Return JSON Predictions

Prompt:

Describe how to call the model via API and return JSON predictions.


Python Example:

import requests

API_URL = "https://api-inference.huggingface.co/models/distilbert-base-uncased-finetuned-sst-2-english"
headers = {"Authorization": "Bearer YOUR_HF_API_TOKEN"}

def query(payload):
    response = requests.post(API_URL, headers=headers, json=payload)
    return response.json()

data = query({"inputs": "This movie was fantastic!"})
print(data)

3. README with Markdown Table & JSON Snippet

Prompt:

Write a concise README with results table in Markdown and equivalent JSON snippet.


AG News Classification Results – Week 7

Markdown Table:

           Model	Accuracy	F1	ROC-AUC
MultinomialNB_counts	    0 87	0.87	  0.95
MultinomialNB_tfidf	    0.88	0.88	 0.96
LogisticRegression_counts   0.91	0.91	 0.97
LogisticRegression_tfidf   0.92	        0.92	0.98  

JSON Snippet:

[
  {"model": "MultinomialNB_counts", "accuracy": 0.87, "f1": 0.87, "roc_auc": 0.95},
  {"model": "MultinomialNB_tfidf", "accuracy": 0.88, "f1": 0.88, "roc_auc": 0.96},
  {"model": "LogisticRegression_counts", "accuracy": 0.91, "f1": 0.91, "roc_auc": 0.97},
  {"model": "LogisticRegression_tfidf", "accuracy": 0.92, "f1": 0.92, "roc_auc": 0.98}
]


Confusion Matrix:



Notes:

Misclassified messages table helps identify high-confidence errors for model improvement.

API snippet shows how to call a Hugging Face model and retrieve JSON predictions.

README table and JSON snippet are ready for GitHub or documentation.

Hashtags & Links:
#python #ML #JSON
🔗 Project & Repo Link: https://lnkd.in/eTyUNPcU