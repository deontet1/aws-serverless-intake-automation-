A fully serverless, event‑driven document processing pipeline built on AWS. 
Designed to replace manual intake workflows with automated OCR, structured storage, 
and asynchronous processing in mind. 

Key capabilities:
• Event driven workflow using S3, Lambda, Textract, SNS, and DynamoDB
• Handles multi page documents through the asynchronous Textract workflow
• Uses an event based pattern with no polling and almost no idle cost
• IAM permissions are scoped tightly to each function so every component only has the access it needs

👉 Full Case Study (Architecture, Code, Screenshots, ADRs): 
https://deontet1.github.io/aws-serverless-intake-automation/
