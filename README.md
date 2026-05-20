# Multi-Stage Docker Build Demo - Todo App

This repository demonstrates a **multi-stage Docker build** for a simple Todo application.  
The goal is to showcase how to separate the **build stage** (Node.js) from the **runtime stage** (Nginx), resulting in a smaller, production-ready image.

---

## 🚀 Features
- Multi-stage Dockerfile using:
  - **Node.js (18-alpine)** for building the frontend
  - **Nginx (latest)** for serving static files
- Optimized image size (only build artifacts are copied to runtime)
- Easy to run locally with Docker
