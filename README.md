# IndiLearn — AI for Bharat (design)

Requirements and system design for **IndiLearn**: an AI-powered, multilingual learning platform that helps students and developers in Tier-2/3 Indian cities become job-ready, even on slow or offline connections.

This repo is the **design**, not code:
| File | What's in it |
|---|---|
| `requirements.md` | user stories with acceptance criteria: onboarding in six Indian languages, an AI skill graph (a confidence of 0–1 per skill), personalised learning paths, a multilingual AI tutor, offline-first caching, a job-readiness score |
| `design.md` | the architecture: AWS MVP (Bedrock, DynamoDB, S3 + CloudFront), the AI pipelines (skill assessment, path generation, multilingual explanations via Bhashini, offline sync) and why each service was chosen |
| `assets/` | AWS architecture diagram |
