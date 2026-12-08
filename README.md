# 🚀 End-to-End CI/CD Pipeline on AWS

An automated CI/CD pipeline for a Python Flask application using GitHub Actions, Docker, and AWS.

## 📌 Project Overview

This project demonstrates how to build a Python Flask application and automate its testing and deployment workflow using GitHub Actions.

The application is containerized using Docker, while GitHub Actions automates dependency installation and application testing whenever code is pushed to the main branch.

The project is designed to demonstrate practical Cloud and DevOps engineering concepts.

## 🏗️ Architecture

```text
       Developer
           |
           v
      GitHub Repository
           |
           v
      GitHub Actions
           |
           v
      Python CI Pipeline
           |
           v
   Install Dependencies
           |
           v
      Run Pytest
           |
           v
     Test Validation
           |
           v
    AWS Deployment Workflow
```

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application development |
| Flask | Web framework |
| Pytest | Automated testing |
| Docker | Application containerization |
| GitHub | Version control |
| GitHub Actions | CI/CD automation |
| AWS | Cloud platform |
| Nginx | Reverse proxy |

## 📂 Project Structure

```text
aws-cicd-pipeline/
│
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── deploy.yml
│
├── app/
│   └── app.py
│
├── nginx/
│
├── tests/
│   └── test_app.py
│
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md
```

## ⚙️ CI/CD Workflow

### 1. Continuous Integration (CI)

- Automatically triggers when code is pushed to the main branch.
- Installs Python 3.13.
- Installs application dependencies.
- Executes automated tests using Pytest.
- Validates application functionality.

### 2. Docker Containerization

- Uses a Python 3.13 slim base image.
- Installs application dependencies.
- Copies Flask application files.
- Exposes port 5000.

### 3. Deployment Workflow

A separate GitHub Actions workflow is configured to trigger on pushes to the main branch or manually through workflow dispatch.

AWS deployment automation is a planned enhancement.

## 🧪 Run Locally

Clone the repository:

```bash
git clone https://github.com/aswinnk2006/aws-cicd-pipeline.git
```

Navigate into the project:

```bash
cd aws-cicd-pipeline
```

Install dependencies:

```bash
pip install -r requirements.txt
pip install pytest
```

Run the application:

```bash
python app/app.py
```

Open:

```text
http://localhost:5000
```

Health check:

```text
http://localhost:5000/health
```

## 🐳 Run Using Docker

Build the Docker image:

```bash
docker build -t aws-cicd-app .
```

Run the container:

```bash
docker run -d -p 5000:5000 --name aws-cicd-container aws-cicd-app
```

Access the application:

```text
http://localhost:5000
```

## ✅ Run Automated Tests

```bash
python -m pytest -v
```

The project includes tests for:

- Flask home endpoint.
- Application health endpoint.

## 🎯 Key Learning Outcomes

- Understanding CI/CD pipeline architecture.
- Automating Python application testing.
- Working with GitHub Actions.
- Containerizing applications using Docker.
- Understanding AWS deployment workflows.
- Learning practical Cloud and DevOps concepts.

## 🔮 Future Improvements

- Implement actual AWS EC2 deployment.
- Integrate Docker image publishing.
- Configure Nginx reverse proxy.
- Add application monitoring.
- Implement deployment notifications.

## 👨‍💻 Author

**Aswin Kumar M**

Cloud & DevOps Fresher | Internship Seeker

GitHub: https://github.com/aswinnk2006

LinkedIn: https://www.linkedin.com/in/aswin-kumar-m-513102361/

Email: aswink81653@gmail.com
