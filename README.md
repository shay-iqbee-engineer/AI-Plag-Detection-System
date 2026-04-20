## Overview

This project is a web application built with **ReactJS** (frontend) and **Python** (backend) that detects whether a given text is human-written or AI-generated.


## Features

- **AI vs Human Detection**: Classifies text as human-written or AI-generated.
- **Machine Learning Models**: Uses various models for accurate classification.
- **ReactJS Frontend**: Provides a user-friendly interface.
- **Python Backend**: Handles AI detection logic with robust backend processing.


## Summary:

**Modules used:** Flask, Flask-CORS, PyTorch, transformers, regex, and OrderedDict.<br>
**Algorithms used:** Perplexity (text predictability), Burstiness (variation in sentence predictability), and thresholding for labeling the text as AI or human-written.<br>
**Use case:** AI vs. human text detection, content authenticity verification.<br>

## Installation

To set up the project locally, follow these steps:

1. **Clone the repository**:

   ```bash
   git clone https://github.com/ankitsharma-tech/Generative-AI-Detection.git
   cd Generative-AI-Detection
   ```

2. **Install frontend dependencies**:

   ```bash
   cd frontend
   npm install
   ```

3. **Install backend dependencies**:

   ```bash
   cd ../server
   pip install -r requirements.txt
   ```

4. **Start the backend server**:

   ```bash
   python app.py
   ```

5. **Start the frontend server**:
   ```bash
   npm start
   ```


## Data

- The dataset used in this project consists of a collection of human-written and AI-generated texts.
- Texts are analyzed to calculate metrics like **Perplexity** and **Burstiness** to determine their likely origin (AI or human).

## Evaluation Metrics

- **Perplexity**: Measures how well the AI model predicts the next word in a text. Lower perplexity suggests human authorship, while higher perplexity suggests AI generation.
- **Burstiness**: Measures the variation in perplexity across different lines of text. Higher burstiness often indicates AI-generated text.


