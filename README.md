# 🐳 Flask Docker Demo App

A simple **Flask web application** containerized using **Docker** — built as a hands-on DevOps learning project.

---

## 📁 Project Structure

```
Docker/
├── app.py               # Flask application
├── requirements.txt     # Python dependencies
└── Dockerfile           # Docker image definition
```

---

## 🐍 Flask Application — `app.py`

```python
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello():
    return 'hello, Suhas'

@app.route('/contact')
def contact():
    return "Contact"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000, debug=True)
```

**Routes:**

| Route      | Response         |
|------------|------------------|
| `/`        | `hello, Suhas`   |
| `/contact` | `Contact`        |

---

## 📦 Dependencies — `requirements.txt`

```
Flask
```

> ⚠️ **Common Error Fix:** If you get `ERROR: Invalid requirement: 'echo flask'`, your `requirements.txt` was created incorrectly via CMD echo.
>
> **Fix in PowerShell:**
> ```powershell
> "flask" | Out-File -FilePath requirements.txt -Encoding utf8
> cat requirements.txt   # Verify output shows: Flask
> pip install -r .\requirements.txt
> ```

---

## 🐋 Dockerfile

```dockerfile
FROM python:3.11.15-alpine3.23
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 5000
CMD [ "python", "app.py" ]
```

**Dockerfile breakdown:**

| Instruction              | Purpose                                      |
|--------------------------|----------------------------------------------|
| `FROM python:3.11.15-alpine3.23` | Lightweight Python base image (~5MB) |
| `WORKDIR /app`           | Sets working directory inside container      |
| `COPY requirements.txt .`| Copies deps file first (layer cache benefit) |
| `RUN pip install -r ...` | Installs Flask inside the image              |
| `COPY . .`               | Copies all app files into the container      |
| `EXPOSE 5000`            | Documents the port Flask listens on          |
| `CMD ["python", "app.py"]` | Starts the app when container runs         |

---

## 🚀 Getting Started

### 1. Run Locally (without Docker)

```bash
PS D:\Cloud-Devops\Docker> pip install -r .\requirements.txt

[notice] A new release of pip is available: 24.0 -> 26.1.2
[notice] To update, run: python.exe -m pip install --upgrade pip
PS D:\Cloud-Devops\Docker> 

![alt text](image.png)

pip install -r requirements.txt
python app.py
```

Visit: [http://127.0.0.1:5000](http://127.0.0.1:5000)

---

### 2. Build Docker Image

```bash
docker build . -t demoappb17b:v1.0

![alt text](image-1.png)
![alt text](image-2.png)
```

**Build output confirms:**
```
[+] Building 9.7s (11/11) FINISHED
 => [1/5] FROM docker.io/library/python:3.11.15-alpine3.23
 => [3/5] COPY requirements.txt .
 => [4/5] RUN pip install -r requirements.txt
 => [5/5] COPY . .
 => naming to docker.io/library/demoappb17b:v1.0
```

---

### 3. Verify Image Created

```bash
docker images
```

```
IMAGE                             ID             DISK USAGE
demoappb17b:v1.0                  0387c67d1ea0        110MB
docker/welcome-to-docker:latest   c4d56c24da4f       22.2MB

![alt text](image-3.png)
```

---

### 4. Run the Container

```bash
docker run -p 5001:5000 demoappb17b:v1.0
```

> `-p 5001:5000` maps **host port 5001** → **container port 5000**

**To run in background (detached mode):**
```bash
docker run -d -p 5001:5000 demoappb17b:v1.0
```

**Container logs confirm:**
```
 * Serving Flask app 'app'
 * Debug mode: on
 * Running on all addresses (0.0.0.0)
 * Running on http://127.0.0.1:5000
 * Running on http://172.17.0.2:5000

 ![alt text](image-4.png)
```

---

### 5. Access the App

| URL                              | Response       |
|----------------------------------|----------------|
| http://localhost:5001/           | `hello, Suhas` |
| http://localhost:5001/contact    | `Contact`      |

---
```
![alt text](image-5.png)
![alt text](image-6.png)
```
## 🔧 Useful Docker Commands

```bash
# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# Stop a running container
docker stop <container_id>

# Remove a container
docker rm <container_id>

# Remove an image
docker rmi demoappb17b:v1.0

# View container logs
docker logs <container_id>
```

---

## 🧠 Key Concepts Learned

- Writing a minimal **Flask** web app with multiple routes
- Creating a `requirements.txt` correctly in **PowerShell**
- Using **Alpine Linux** as a lightweight Docker base image
- **Layer caching** — copying `requirements.txt` before app code to speed up rebuilds
- **Port mapping** with `-p host:container`
- Running containers in **detached mode** with `-d`

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![Flask](https://img.shields.io/badge/Flask-3.x-black?logo=flask)
![Docker](https://img.shields.io/badge/Docker-alpine-2496ED?logo=docker)
![Alpine](https://img.shields.io/badge/Alpine-3.23-0D597F?logo=alpinelinux)

---

## 👨‍💻 Author

**Suhas** — Cloud & DevOps Learning Journey 🚀