# Hi, I'm Muhammad Eesa Orakzai

**BS Artificial Intelligence student at COMSATS University Islamabad**, building machine
learning systems end to end: from
research questions and model training to APIs, dashboards and deployment pipelines.

My main interests are **NLP**, **computer vision** and **MLOps**. I especially care about
whether models hold up outside the lab: on data they've never seen and for the people
who use them.

## Featured projects

| Project | What it is | Stack |
|---|---|---|
| [**Robust & Fair AI-Text Detection**](https://github.com/Eesa-11/robust-fair-ai-text-detection) | Research study of whether AI-text detectors generalise to unseen generator families and treat non-native (L2) writers fairly. Compares TF-IDF, stylometry, GPT-2 perplexity and RoBERTa, and tests Group DRO as a fix. Found that TF-IDF flags 11% of L2 essays at a 1% native false-positive rate, while RoBERTa flags fewer L2 essays than native ones and loses under 1 pp on unseen generators. | PyTorch, Transformers, scikit-learn |
| [**Self-Healing MLOps Pipeline**](https://github.com/Eesa-11/self-healing-mlops) | Production ML service that rolls itself back: Prometheus detects model-confidence drift, Alertmanager triggers Jenkins, and a blue-green Kubernetes deployment switches traffic to a stable model with no human in the loop. | Kubernetes, Jenkins, Prometheus, Grafana, Docker |
| [**Behavioral Cloning Self-Driving Car**](https://github.com/Eesa-11/behavioral-cloning-self-driving-car) | End-to-end CNN that learns to steer from camera frames by imitating human driving, served live to the Udacity simulator over Socket.IO. | Keras, OpenCV, Socket.IO |
| [**AI Email Assistant**](https://github.com/Eesa-11/safex-ai-email-assistant) | Customer-email triage: entity extraction, hybrid rules + ML intent classification across 13 intents, template-guarded LLM rewriting, and priority-based human-review routing. | scikit-learn, FastAPI, LLM |
| [**FAQ Chatbot**](https://github.com/Eesa-11/safex-faq-chatbot) | Website FAQ assistant using local TF-IDF retrieval with optional LLM answer composition. Works offline, with a drop-in web widget. | Flask, scikit-learn, Groq |
| [**Crypto Price Predictor**](https://github.com/Eesa-11/crypto-price-predictor) | Interactive forecasting app with out-of-sample evaluation, residual analysis and 6-month forecasts. | Prophet, Streamlit, Plotly |
| [**Bazaar Hub**](https://github.com/Eesa-11/bazaar-hub) | Full-stack marketplace with live auctions, real-time chat, order tracking and Redis-backed notifications. | React, Node.js, PostgreSQL, Redis, Socket.IO |

## Tech stack

**ML & data:** Python · PyTorch · TensorFlow/Keras · Hugging Face Transformers · scikit-learn · OpenCV · pandas · NumPy · Prophet

**MLOps & DevOps:** Docker · Kubernetes · Jenkins · Prometheus · Grafana · Selenium · pytest

**Backend & web:** FastAPI · Flask · Node.js · Express · React · PostgreSQL · Redis · Streamlit

**Also:** C++ · Java · Dart/Flutter · Git
