# 🌱 AiRing Backend ![Render Web Services Instance Badge](https://img.shields.io/badge/🌐%20Web%20Services-682699) ![Instance Runtime Badge](https://img.shields.io/badge/🐋%20Docker-1D63ED)
> [!Note]
> 비용 문제로 운영 중단

> https://airing-s7z0.onrender.com

## Settings
### General
||Value|
|---|---|
|Name|AiRing|
|Region|Singapore (Southeast Asia)|
|Instance Type|Free<br>0.1 CPU 512 MB|

### Build & Deploy
||Value|
|---|---|
|Repository|https://github.com/AiRing-Project/AiRing|
|Branch|main|
|Root Directory|backend|
|Dockerfile Path|./Dockerfile|

### Health Checks
||Value|
|---|---|
|Health Check Path|/health-check|

## Environment
### Environment Variables
|Key|Value|
|---|---|
|AI_SERVER_URL|https://airing-ai.onrender.com/|
|AWS_ACCESS_KEY|********************|
|AWS_SECRET_KEY|****************************************|
|DATABASE_PASSWORD|********************************|
|DATABASE_URL|jdbc:postgresql://postgresql-instance-hostname/postgresql-instance-database|
|DATABASE_USERNAME|postgresql-instance-username|
|HIBERNATE_BINDER_LEVEL|INFO|
|HIBERNATE_SQL_LEVEL|INFO|
|JWT_SECRET_KEY|your-secret-key|

# 🛢️ PostgreSQL Database ![Render Web Services Instance Badge](https://img.shields.io/badge/🐘%20PostgreSQL%2016-336791)
> [!Note]
> Free Plan은 30일 limit이 존재 ⇒ 비용 문제로 운영 중단

## Settings
### General
||Value|
|---|---|
|Name|airing_postgres|
|Region|Singapore (Southeast Asia)|
|PostgreSQL Version|16|

### Postgres Instance
||Value|
|---|---|
|Instance Type|Basic-256mb<br>256 MB RAM<br>0.1 CPU<br>1 GB Storage|

# 🤖 AiRing AI Server ![Render Web Services Instance Badge](https://img.shields.io/badge/🌐%20Web%20Services-682699) ![Instance Runtime Badge](https://img.shields.io/badge/🐍%20Python%203-306998)
> [!Note]
> Free instances는 512MB memory limit이 있어서 model을 로드하려면 업그레이드가 필수 ⇒ 비용 문제로 배포 중단

> https://airing-ai.onrender.com

## Settings
### General
||Value|
|---|---|
|Name|AiRing-AI|
|Region|Singapore (Southeast Asia)|
|Instance Type|Free<br>0.1 CPU 512 MB|

### Build & Deploy
||Value|
|---|---|
|Repository|https://github.com/AiRing-Project/AiRing|
|Branch|main|
|Root Directory|ai/app|
|Build Command|pip install -r requirements.txt|
|Start Command|uvicorn main:app --host 0.0.0.0 --port $PORT|

### Health Checks
||Value|
|---|---|
|Health Check Path|/health-check|

## Environment
### Environment Variables
|Key|Value|
|---|---|
|GEMINI_API_KEY|your-gemini-api-key|
|OPENAI_API_KEY|your-openai-api-key|
|PORT|8000|