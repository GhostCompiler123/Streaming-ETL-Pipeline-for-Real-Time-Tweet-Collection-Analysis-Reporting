# 📡 Streaming ETL Pipeline for Real-Time Tweet Collection, Analysis & Reporting

![Pipeline Diagram](https://github.com/GhostCompiler123/tweeter-etl-pipeline/blob/main/tweet_collector.png?raw=true)

This project demonstrates a **real-time streaming ETL pipeline** that collects tweets, performs sentiment analysis, stores results in a data warehouse, and reports insights automatically via Slack.

---

## 🧰 Tech Stack

* **Python 3.8**
* **MongoDB**
* **PostgreSQL**
* **Docker & Docker Compose**
* **Twitter API (Tweepy)**
* **Slack API (Slack Bot)**

---

## 📌 Project Description

This is a **real-time ETL concept project** that:

* Collects live tweets from the Twitter API
* Filters tweets mentioning or authored by **six selected world leaders**
* Performs **sentiment analysis**
* Stores enriched data in a data warehouse
* Automatically posts the **best and worst sentiment-scoring tweets per hour** to a Slack channel

The pipeline showcases modern data engineering principles such as **stream processing, data lakes, data warehouses, containerization, and automated reporting**.

---


## 🏗 Pipeline Architecture

The pipeline consists of **five core components**, each running in its own Docker container.

---

### 🐦 Tweet Collector

* Python service using **Tweepy**
* Listens to Twitter’s real-time streaming API
* Filters tweets mentioning selected world leaders
* Extracts original tweet text (handles retweets)
* Writes raw tweets to **MongoDB**

---

### 🗄 MongoDB (Data Lake)

* Acts as the **raw data storage layer**
* Stores unprocessed tweets
* **Tweet Collector → writes**
* **ETL Job → reads**

---

### 🏛 PostgreSQL (Data Warehouse)

* Stores **processed, sentiment-scored, timestamped tweets**
* Optimized for analytics and reporting
* **ETL Job → writes**
* **Slackbot → reads**

---

### 🔄 ETL Job

* Reads raw tweets from MongoDB
* Performs **sentiment analysis**
* Adds timestamps and metadata
* Loads transformed data into PostgreSQL

---

### 🤖 Slackbot

* Queries PostgreSQL every hour
* Retrieves:

  * Highest sentiment tweet
  * Lowest sentiment tweet
* Posts results automatically to a Slack channel

---

## 🚢 Deployment

* Each component runs in its **own Docker container**
* Containers are orchestrated using **Docker Compose**
* Enables easy setup, isolation, and scalability on a local machine

---


## ⚠️ Limitations & Possible Improvements

* **Tweet Volume Limitation:**
  Only 100 tweets are processed every 5 minutes due to project constraints. The free Twitter API supports higher limits, but this rate was intentionally capped.

* **Scheduling & Orchestration:**
  Timing is currently handled using `sleep` statements. This could be significantly improved using:

  * Apache Airflow
  * Apache Kafka
  * Kubernetes
  * Google Cloud Pub/Sub

* **Logging & Error Handling:**
  Logging and exception handling are minimal and should be expanded for production readiness.

---
