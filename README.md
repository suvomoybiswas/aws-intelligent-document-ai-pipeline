# AWS Intelligent Document AI Pipeline

![AWS](https://img.shields.io/badge/AWS-AI-orange)
![Python](https://img.shields.io/badge/Python-3.10-blue)
![ML](https://img.shields.io/badge/MachineLearning-NLP-green)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

An end-to-end AI pipeline built using AWS AI services that extracts text from documents, analyzes sentiment, translates content into different languages, converts text to speech, and transcribes the generated audio back to text.

This project demonstrates how multiple AWS AI services can be orchestrated to build an intelligent document processing system.

---

# Architecture

The pipeline integrates multiple AWS AI services through a SageMaker notebook using the Boto3 SDK.


User
│
▼
Amazon S3 (Document Storage)
│
▼
Amazon Textract
(Text Extraction)
│
▼
Amazon Comprehend
(Sentiment Analysis)
│
▼
Amazon Translate
(Language Translation)
│
▼
Amazon Polly
(Text → Speech)
│
▼
Amazon Transcribe
(Speech → Text)


Architecture Diagram:

![Architecture](architecture/architecture-diagram.png)

---

# AWS Services Used

## Amazon Textract

Amazon Textract automatically extracts text and structured data from documents using deep learning models.

Features:

- Optical Character Recognition (OCR)
- Document layout detection
- Confidence scoring
- Bounding box coordinates

Textract returns **block objects** containing:

- detected text
- position in document
- confidence score

---

## Amazon Comprehend

Amazon Comprehend is an NLP service used to analyze text and extract insights.

Capabilities:

- Sentiment detection
- Entity recognition
- Key phrase extraction
- Language detection

Sentiment categories:

| Sentiment | Meaning |
|-----------|--------|
| Positive | Positive tone detected |
| Negative | Negative tone detected |
| Neutral | No strong sentiment |
| Mixed | Combination of positive and negative |

SentimentScore ranges from **0 to 1**, where **1 indicates highest model confidence**.

---

## Amazon Translate

Amazon Translate is a neural machine translation service that enables multilingual applications.

Use cases:

- Cross-language communication
- Multilingual document processing
- Global application support

Example translation:


English → Spanish
English → French
English → German


---

## Amazon Polly

Amazon Polly converts text into realistic speech using neural text-to-speech models.

Features:

- 60+ voices
- multiple languages
- natural speech synthesis

Output format:


MP3 audio file


---

## Amazon Transcribe

Amazon Transcribe converts speech into text using Automatic Speech Recognition.

Features:

- batch transcription
- real-time streaming transcription
- punctuation and capitalization
- timestamps for each word

Example output:


{
"transcript": "Hello and welcome to the AWS AI pipeline demonstration."
}


---

# Project Workflow

1. Upload PDF document to Amazon S3
2. Extract text using Amazon Textract
3. Perform sentiment analysis using Amazon Comprehend
4. Translate extracted text using Amazon Translate
5. Convert translated text into speech using Amazon Polly
6. Transcribe generated audio back into text using Amazon Transcribe

---

# Installation

Clone the repository.

```bash
git clone https://github.com/yourusername/aws-intelligent-document-ai-pipeline.git

Navigate into the project.

cd aws-intelligent-document-ai-pipeline

Install dependencies.

pip install -r requirements.txt

Configure AWS credentials.

aws configure
Running the Pipeline
python scripts/run_pipeline.py
Example Output

Extracted text:

data/output/extracted_text.txt

Sentiment analysis:

data/output/sentiment.json

Translated text:

data/output/translated_text.txt

Generated speech:

data/output/speech.mp3

Transcribed speech:

data/output/transcribed_text.txt
Skills Demonstrated

AWS AI Services
Machine Learning Pipelines
Natural Language Processing
Speech Processing
Cloud Architecture
Python Boto3 SDK
Document Intelligence Systems

Future Improvements

Real-time document processing pipeline

Serverless orchestration using AWS Lambda

API gateway integration

Web dashboard for results visualization

Automated deployment using Terraform

Author

Suvo Biswas