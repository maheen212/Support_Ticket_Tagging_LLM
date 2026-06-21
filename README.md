# Auto Tagging Support Tickets Using Large Language Models (LLMs)

## Project Overview

This project was completed as part of the AI/ML Engineering Advanced Internship at DevelopersHub Corporation. The objective of the project is to automatically classify customer support tickets into predefined categories using Large Language Models (LLMs) and prompt engineering techniques.

Automated ticket classification helps organizations streamline customer support operations, reduce manual effort, and improve response times.

## Task Objective

The primary objective of this project is to develop an intelligent ticket-tagging system capable of automatically assigning categories to customer support tickets using LLM-based classification techniques. The project evaluates and compares Zero-Shot and Few-Shot prompting approaches and generates the top three most probable tags for each ticket.

## Dataset Used

The project utilizes a Customer Support Ticket Dataset containing customer complaints, requests, and inquiries.

Ticket Categories:

* Billing inquiry
* Cancellation request
* Product inquiry
* Refund request
* Technical issue

The dataset includes:

* Ticket Subject
* Ticket Description
* Ticket Type (Target Category)

## Methodology and Approach

### Data Preprocessing

* Loaded and explored the customer support ticket dataset.
* Combined ticket subject and ticket description into a single text field for classification.
* Extracted unique ticket categories as candidate labels.

### Zero-Shot Classification

A Zero-Shot classification approach was implemented using the Hugging Face Transformer model:

* facebook/bart-large-mnli

The model predicts ticket categories without any task-specific training examples.

### Few-Shot Classification

A Few-Shot prompting strategy was implemented by providing labeled examples before classification. This allows the model to leverage contextual examples to improve category prediction.

### Top-3 Tag Prediction

In addition to predicting the most likely category, the model generates the top three probable tags ranked by confidence, providing more flexible support-ticket routing.

## Technologies and Libraries Used

* Python
* Google Colab
* Pandas
* NumPy
* Hugging Face Transformers
* BART Large MNLI
* Scikit-learn
* Matplotlib
* Seaborn

## Model Evaluation

### Zero-Shot Classification

* Accuracy: 30.00%

### Few-Shot Classification

* Accuracy: 28.00%

### Performance Analysis

* Both approaches performed better than random guessing across five ticket categories.
* Zero-Shot classification slightly outperformed the Few-Shot approach on the evaluation sample.
* The model successfully identified relevant support domains but occasionally confused semantically similar categories such as billing inquiries and refund requests.
* Performance limitations are expected since no task-specific fine-tuning was performed.

## Key Results and Findings

* Successfully implemented automated support ticket tagging using an LLM.
* Compared Zero-Shot and Few-Shot prompting techniques.
* Generated ranked Top-3 category predictions for support tickets.
* Demonstrated the practical application of prompt engineering for text classification.
* Highlighted the challenges of classifying semantically similar support categories without fine-tuning.

## Visualizations

The project includes:

* Accuracy Comparison Chart
* Confusion Matrix
* Category Distribution Analysis

## Conclusion

This project demonstrates the use of Large Language Models for automated customer support ticket classification. Both Zero-Shot and Few-Shot prompting techniques were evaluated and compared. While the achieved accuracy indicates room for improvement, the model successfully identified relevant ticket categories and generated meaningful tag recommendations. Future enhancements may include fine-tuning transformer models on domain-specific support data, advanced prompt optimization, and Retrieval-Augmented Generation (RAG) techniques.

