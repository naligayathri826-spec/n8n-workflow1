# Customer Care AI Support Workflow

## Description
This project is an automated customer support workflow built using n8n. It monitors incoming Gmail messages, classifies them using Google Gemini AI, adds the appropriate Gmail label, and sends an automatic reply.

## Features
- Gmail Trigger
- AI-based email classification using Google Gemini
- Automatic categorization into:
  - Technical Support
  - Payments
  - General
  - Others
- Automatically adds Gmail labels
- Sends automated replies

## Workflow

Gmail Trigger
↓
AI Agent (Google Gemini)
↓
Code (JavaScript)
↓
Switch

- Technical Support → Add Label → Reply
- Payments → Add Label → Reply
- General → Add Label → Reply
- Others → Add Label → Reply

## Technologies Used

- n8n
- Gmail API
- Google Gemini AI
- JavaScript

## Test Cases

### Technical Support
Subject:
Laptop not connecting to WiFi

Expected:
- TechSupport label added
- Automatic reply sent

### Payments
Subject:
Payment not received

Expected:
- Payments label added
- Automatic reply sent

### General
Subject:
Office working hours

Expected:
- General label added
- Automatic reply sent

### Others
Subject:
Hello

Expected:
- Others label added
- Automatic reply sent
