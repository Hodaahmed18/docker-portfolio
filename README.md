# 🐳 Dockerized Portfolio Website

![Docker](https://img.shields.io/badge/Docker-Container-blue?style=flat-square&logo=docker)
![Nginx](https://img.shields.io/badge/Nginx-Alpine-green?style=flat-square&logo=nginx)
![Status](https://img.shields.io/badge/Status-Live-brightgreen?style=flat-square)

> A static portfolio website containerised with Docker and served via Nginx Alpine. Pull and run anywhere in one command.

---

## 🚀 Quick Start

```bash
docker run -d -p 8080:80 hodaahmed18/portfolio
```

Then open: `http://localhost:8080`

---

## 🛠️ Build From Source

```bash
git clone https://github.com/Hodaahmed18/docker-portfolio.git
cd docker-portfolio
docker build -t portfolio .
docker run -d -p 8080:80 portfolio
```

---

## 📦 How It Works

| Layer | Detail |
|-------|--------|
| Base image | `nginx:alpine` |
| Custom content | `index.html` copied into container |
| Exposed port | Container port 80 → host port 8080 |

---

## 🔧 Useful Commands

| Command | Purpose |
|---------|---------|
| `docker ps` | Check container is running |
| `docker stop <id>` | Stop the container |
| `docker rm <id>` | Remove the container |
| `docker pull hodaahmed18/portfolio` | Get latest version |

---

## ⚠️ Common Issues

**Port already in use?** Change the host port:
```bash
docker run -d -p 3000:80 hodaahmed18/portfolio
```

**Nothing loading?** Check container is running:
```bash
docker ps
```

**Docker not running?**
```bash
sudo systemctl start docker
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Docker | Containerisation |
| Nginx Alpine | Web server |
| HTML/CSS | Portfolio content |
| RHEL 10 EC2 | Build environment |
