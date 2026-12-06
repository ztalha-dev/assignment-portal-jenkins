# Assignment Submission Portal - Jenkins CI (CSC418 Assignment 3)
Student: Talha Zahid (SP23-BCS-023)
Course: CSC418 - DevOps for Cloud Computing

## Setup and Execution
1. Start the local report receiver outside Docker on port 5001 (0.0.0.0):
   $env:RECEIVER_TOKEN="my-secret-token-123"; python receiver/receiver.py
2. Start Jenkins Controller (sp23-bcs-023-jenkins-controller) on port 8080 with 0 built-in executors.
3. Build Dockerfile.agent and start Jenkins Agent (sp23-bcs-023-jenkins-agent / node sp23-bcs-023-linux).
4. Run pipeline job sp23-bcs-023-assignment-pipeline (Poll SCM * * * * *) to test, archive artifacts, and POST test-report.json to http://host.docker.internal:5001/report.
