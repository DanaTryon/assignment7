# 🧾 QR Code Generator — Dockerized CLI Application

This project is a command-line QR Code Generator written in Python and fully containerized using Docker. It accepts a URL as input and generates a timestamped QR code image saved to a local directory. The application is designed with security, portability, and automation in mind — perfect for DevOps workflows and cloud deployment.

---

## 🚀 Features

- ✅ Generate QR codes from any valid URL
- 🐳 Dockerized for consistent cross-platform execution
- 🔐 Runs as a non-root user inside the container
- 📁 Saves output to a mounted volume for easy access
- 🤖 GitHub Actions workflow for CI and Docker build verification

---

## 🛠️ Setup Instructions

### 1. Clone the Repository
```bash
git clone https://github.com/DanaTryon/assignment7.git
cd assignment7
```

### 2. Create a Virtual Environment (Optional for Local Testing)
```bash
python3.12 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```
### 3. Build the Docker Image
```bash
docker build -t qr-code-generator-app .
```

### 4. Run the Container with Volume Mount
```bash
mkdir -p qr_codes
docker run --rm -v "$(pwd)/qr_codes:/app/qr_codes" qr-code-generator-app --url https://github.com/DanaTryon
```

### 🐳 DockerHub

The image is publicly available on DockerHub:

danatryon/qr-code-generator-app

You can pull and run it directly:
```bash
docker pull danatryon/qr-code-generator-app
docker run --rm -v "$(pwd)/qr_codes:/app/qr_codes" danatryon/qr-code-generator-app --url https://github.com/DanaTryon
```

### 🐙 GitHub Actions Workflow
This project includes a CI workflow that:

- Installs dependencies

- Runs the QR generator with a test URL

- Verifies QR code creation

- Builds the Docker image

- Runs the container to confirm functionality

Workflow file: .github/workflows/ci.yml

### 📂 Project Structure

```bash
assignment7/
├── main.py
├── requirements.txt
├── Dockerfile
├── qr_codes/          # Output directory (mounted)
├── .github/
│   └── workflows/
│       └── ci.yml     # GitHub Actions workflow
└── README.md
```

### 🐙 QR Code for this Github repository
![Sample QR Code](qr_codes/QRCode_20251017180824.png)

### 🐳 DockerHub QR Code
![QR Code for DockerHub](qr_codes/QRCode_20251017190503.png)

