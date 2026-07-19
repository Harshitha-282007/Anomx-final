# Week 9–10: Streaming Systems, APIs, and Final Integration

Welcome to the final two weeks of the AnomX Mentorship Program!

Over the past eight weeks you have built a complete anomaly detection system from scratch. You have synthesised data, engineered features, trained an Isolation Forest and an LSTM Autoencoder, and learned how those models score individual events.

There is one important question left to answer: **how does a trained model actually reach production?**

In real-world fraud and anomaly detection systems, events do not arrive as a static CSV file. They arrive continuously — logins, trades, and withdrawals streaming in from thousands of users every second. The model must process each event in real time and raise an alert within milliseconds.

That is exactly what Weeks 9–10 are about. You will learn how to:

1. Stream events through a message broker (Redpanda/Kafka)
2. Consume those events in a Python pipeline that scores them with your trained model
3. Expose that pipeline through a REST API built with FastAPI
4. Package everything cleanly so it can run anywhere

By the end of these two weeks the pieces built in weeks 3–8 will connect into a working, end-to-end anomaly detection service.

---

## Learning Objectives

### Week 9 — Streaming Systems

By the end of Week 9, you should be able to:

* Explain what event streaming is and why it is used in fraud detection systems
* Understand the core Kafka/Redpanda concepts: topics, partitions, brokers, offsets, producers, and consumers
* Run a local Redpanda broker using Docker
* Write a Python producer that streams events from a CSV file into a topic
* Write a Python consumer that reads those events and passes them through the scoring pipeline from Week 7–8

### Week 10 — APIs and Final Integration

By the end of Week 10, you should be able to:

* Build a REST API with FastAPI that wraps your trained model
* Define clean request and response shapes using Pydantic
* Understand how to load a trained model once at startup and serve many requests efficiently
* Turn a raw anomaly score into a human-readable alert with feature contribution explanations
* Describe and demonstrate the full end-to-end pipeline: stream → consumer → model → API → alert

---

## Prerequisites

Before starting this module, you should already be comfortable with the following from Weeks 7–8:

* Python, Pandas, NumPy
* Scikit-learn (Isolation Forest, StandardScaler, joblib model saving)
* PyTorch basics (loading a model, running inference with `torch.no_grad()`)
* The `ForexGuardScorer` class in `week7-8/scorer.py` — this is the scoring logic we will plug into our API
* What reconstruction error means for the LSTM Autoencoder

You do **not** need any prior experience with Kafka, Redpanda, FastAPI, Docker, or REST APIs. All of these are introduced from scratch.

---

## Folder Structure and Suggested Learning Order

Work through the files in the order listed below. Read the markdown concept files before looking at the Python files.

### Step 1 — Set Up the Environment First

Before reading any concept file, get Docker and Redpanda running. This can take a bit of time depending on your machine.

| File | What It Is |
| ---- | ---------- |
| `Docker_Setup.md` | How to install Docker, run Redpanda, and verify it is working |
| `docker-compose.yml` | The actual Compose file that starts a single-node Redpanda broker |
| `requirements.txt` | New Python packages needed for Weeks 9–10 |

### Step 2 — Understand Streaming (Week 9 Concepts)

| File | What It Is |
| ---- | ---------- |
| `Kafka_Redpanda_Intro.md` | What event streaming is and the core Kafka/Redpanda concepts |
| `Producer_Consumer_Architecture.md` | The producer/consumer pattern mapped to our system |
| `Simulating_Event_Streams.md` | How we replay a CSV as a live stream for testing |

### Step 3 — Build the Stream Pipeline (Week 9 Code)

| File | What It Is |
| ---- | ---------- |
| `stream_config.py` | Shared constants: topic names, broker address, serialization |
| `producer.py` | Reads rows from `features.csv` and publishes each as an event |
| `consumer.py` | Subscribes to the topic, scores each event, prints alerts |

### Step 4 — Understand APIs (Week 10 Concepts)

| File | What It Is |
| ---- | ---------- |
| `FastAPI_Basics.md` | Routes, Pydantic models, async, and how FastAPI works |
| `Serving_ML_Models.md` | How to load a trained model into an API and run inference |
| `Explainable_Alerts.md` | Turning a score into a human-readable alert with feature contributions |
| `Final_Integration_and_Demo.md` | The full end-to-end picture and what a good demo looks like |

### Step 5 — Build the API (Week 10 Code)

| File | What It Is |
| ---- | ---------- |
| `schemas.py` | Pydantic models for the `/score` request and response |
| `main.py` | FastAPI application with the `/score` endpoint |
| `test_client.py` | Script to call the running API and print results |

---

## Questions to Think About

While working through the material, keep these questions in mind:

1. Why do fraud detection systems use a message broker rather than reading from a database?
2. What happens if the consumer crashes mid-way through a stream? How does Kafka/Redpanda help?
3. Why is it important to load the model once at startup rather than on every request?
4. What makes a good anomaly alert? What information does an analyst need to act on it?
5. If you wanted to scale to 10,000 events per second, which part of this system would you change first?

---

## Deliverable

By the end of Week 10, you should be able to demonstrate:

* A running Redpanda broker (via Docker)
* A producer streaming events from the dataset
* A consumer or API endpoint returning anomaly scores and explanations
* A short walkthrough explaining how the pieces connect

The goal is not to have perfect code. The goal is to understand the architecture well enough to explain it and extend it.

Happy Learning!
