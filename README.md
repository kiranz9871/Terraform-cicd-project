# 🚀 DevOps CI/CD Project – Python Flask App with Docker, Terraform & GitHub Actions

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

---

## 📖 Project Overview

This project demonstrates how to build, test, containerize, and deploy a **Python Flask** application using **Docker**, **Terraform**, and **GitHub Actions** to create a complete **CI/CD pipeline**.

The project covers the entire development lifecycle from **code creation → testing → containerization → deployment → infrastructure provisioning on AWS**.

It highlights my ability to implement industry-standard DevOps practices and build **production-ready, automated workflows** using modern tools.

---

## 🌟 Why This Project?

This project showcases:

✅ End-to-end automation with CI/CD pipelines  
✅ Infrastructure as Code using Terraform for AWS deployments  
✅ Containerization with Docker for consistent environments  
✅ Automated testing with Pytest  
✅ Secure cloud deployment and secrets management  
✅ Real-world application setup from scratch

---

## 🏆 Key DevOps Skills Demonstrated

- **CI/CD Pipelines** – Automated workflows using GitHub Actions  
- **Infrastructure as Code (IaC)** – Provisioning AWS resources via Terraform  
- **Containerization** – Docker for packaging and running applications  
- **Cloud Deployment** – EC2 instances with proper networking and security  
- **Testing & Quality Assurance** – Pytest integrated into the pipeline  
- **Secrets Management** – Secure use of credentials via GitHub Secrets


## 📂 Project Structure

Terraform-cicd-Project/
│
├── app/
│ ├── app.py # Python Flask application
│ ├── requirements.txt # Project dependencies
│ ├── test_app.py # Unit tests using Pytest
│ └── Dockerfile # Docker image definition
│
├── terraform/
│ ├── main.tf # Infrastructure resources (EC2, security groups)
│ ├── variables.tf # Input variables
│ └── outputs.tf # Output values such as public IP
│
├── .github/
│ └── workflows/
│ └── ci-cd.yml # GitHub Actions workflow for CI/CD
│
└── README.md # Project documentation



## ⚡ CI/CD Workflow Breakdown

### 🔨 **1. Build Stage**
- Sets up Python 3.10 environment
- Installs dependencies from `requirements.txt`
- Ensures consistent environment setup

### ✅ **2. Test Stage**
- Runs unit tests using `pytest` on `test_app.py`
- Validates the application before proceeding to deployment
- Prevents faulty code from being deployed

### 🐳 **3. Deploy Stage**
- Builds and tags Docker images
- Pushes the image to **Docker Hub**
- Uses Terraform to provision AWS EC2 infrastructure
- Configures security groups to allow SSH (port 22) and HTTP (port 80/5000)
- Deploys the containerized Flask application


## ☁️ AWS Infrastructure Provisioned via Terraform

- **Provider:** AWS  
- **Resources Created:**  
  - EC2 Instance (Ubuntu)  
  - Security Group allowing ports 22 (SSH) and 80 (HTTP)  
- **Outputs:** Public IP address to access the deployed app

---

## 🔑 GitHub Secrets Configuration

For security and automation, the following secrets must be configured in GitHub:

| Secret Name             | Description                         |
|----------------------   |-------------------------------------|
| `DOCKER_USERNAME`       | Docker Hub username                 |
| `DOCKER_PASSWORD`       | Docker Hub password or access token |
| `AWS_ACCESS_KEY_ID`     | AWS IAM access key                  |
| `AWS_SECRET_ACCESS_KEY` | AWS IAM secret key                  |

To add these, go to **GitHub → Settings → Secrets → Actions**.

---

## 🚀 How to Run the Pipeline
# Steps

1. **Clone the repository**
   git clone https://github.com/kiranz9871/terraform-cicd-project.git
   cd terraform-cicd-project

2. **Add GitHub Secrets
Navigate to your repository → Settings → Secrets → Actions
Add the required secrets: DOCKER_USERNAME, DOCKER_PASSWORD, AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY

3. **Commit changes and push to main branch
git add .
git commit -m "Add CI/CD pipeline setup"
git push origin main
 
4.**Monitor the pipeline
Go to the Actions tab in GitHub
Watch the workflow run through Build → Test → Deploy stages

5.**Access the application

After deployment, Terraform outputs the EC2 public IP
Visit the application in your browser at:
http://<EC2-Public-IP>

## ☁️ AWS Infrastructure with Terraform
- **Provider:** AWS  
- **Resources:**  
  - EC2 Instance (Ubuntu)  
  - Security Group (allow port 22 & 80)  
- **Outputs:** Public IP for deployed Flask app  

--------------------------------------------------------------------------------------------------------
## Local Development Instructions (Optional)
-To test the Flask app locally before deployment:
Create a Python virtual environment

python -m venv venv
.\venv\Scripts\activate      # Windows
# or
source venv/bin/activate     # Linux/macOS


-Install dependencies
pip install -r requirements.txt

-Run the app
python app.py

-Run tests
pytest test_app.py


---------------------------------------------------------------------------------------------------------
📦 Docker Instructions (Optional)

-Build the Docker image
docker build -t myflaskapp .


-Run the container
docker run -d -p 5000:5000 myflaskapp


Access the app
Open http://localhost:5000 in your browser.

-----------------------------------------------------------------------------------------------------------
📞 Contact

For feedback, questions, or collaboration, feel free to connect with me:
GitHub: https://github.com/kiranz9871
LinkedIn: https://www.linkedin.com/in/kiran-zirpe-26068b146
Email: kiranzirpe9871@gmail.com




