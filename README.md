# n8n Self-Hosted Setup Guide

## What is This?

This is your personal, self-hosted n8n automation platform. n8n is a powerful workflow automation tool that lets you connect different apps and services together without writing code. Think of it as Zapier or Make.com, but completely free and running on your own machine.

## Why This Setup?

- **100% Free**: No subscriptions, no usage limits, no credit card required
- **Local & Private**: All your data stays on your machine
- **AI-Ready**: Includes LangChain nodes for connecting to local AI models (Ollama, Gemma)
- **Persistent Storage**: Everything is saved to your external SSD at `YOUR FILE PATH e.g. C:\Local_n8n`
- **Production-Grade**: Uses PostgreSQL database instead of SQLite for better performance

---

## Files in This Directory

### 1. `docker-compose.yml`

This file defines two Docker containers that work together:

- **postgres**: A PostgreSQL database that stores all your workflows, credentials, and execution history
- **n8n**: The main n8n application that runs the web interface and executes workflows

**Key Features:**

- Data is stored in `./postgres_data` and `./n8n_data` folders (created automatically)
- n8n waits for postgres to be healthy before starting
- Includes `host.docker.internal` mapping so n8n can talk to services running on your Windows machine (like your FastAPI/Vosk backend)

### 2. `.env`

Contains all your configuration and credentials:

**Database Settings:**

```
POSTGRES_USER=n8n_user
POSTGRES_PASSWORD=secure_n8n_password_123!
POSTGRES_DB=n8n
```

**n8n Security:**

```
N8N_ENCRYPTION_KEY=super_secure_randomly_generated_key_change_this
```

⚠️ **Important**: This key encrypts sensitive data like API credentials. Don't lose it! If you change it, you'll lose access to your saved credentials.

**Optional Basic Auth:**

```
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=password123
```

This adds an extra browser login prompt. You can disable it by setting `N8N_BASIC_AUTH_ACTIVE=false`.

**Privacy Settings:**

```
N8N_DIAGNOSTICS_ENABLED=false
N8N_PERSONALIZATION_ENABLED=false
```

These disable telemetry and analytics, keeping n8n fully offline.

---

## How to Use

### Starting n8n

Open PowerShell, navigate to this folder, and run:

```powershell
cd YOUR FILE PATH e.g. C:\Local_n8n
docker-compose up -d
```

The `-d` flag runs containers in the background (detached mode).

### Checking Status

```powershell
docker-compose ps
```

You should see both `n8n-n8n-1` and `n8n-postgres-1` with status "Up".

### Accessing the Web Interface

Open your browser and go to:

```
http://localhost:5678
```

On first run, you'll need to create an "owner account" with your email and password. This is your main n8n login.

### Stopping n8n

```powershell
docker-compose down
```

This stops the containers but keeps your data safe in `postgres_data` and `n8n_data`.

### Viewing Logs

If something goes wrong:

```powershell
docker-compose logs -f
```

Press `Ctrl+C` to exit the logs view.

---

## Connecting to Local Services

Your n8n instance can communicate with services running on your Windows host machine (like FastAPI, Vosk, or Ollama).

**How:**
Inside any n8n HTTP Request node, use this URL format:

```
http://host.docker.internal:PORT
```

**Examples:**

- FastAPI running on port 8000: `http://host.docker.internal:8000`
- Ollama API on port 11434: `http://host.docker.internal:11434`
- Vosk service on port 5000: `http://host.docker.internal:5000`

---

## AI Integration

### LangChain Nodes

n8n includes built-in LangChain nodes for working with AI models:

1. Go to the n8n editor
2. Click the `+` button to add a node
3. Search for "LangChain" or "AI"
4. You'll find nodes like:
   - **Chat Models** (for conversational AI)
   - **LLMs** (for text generation)
   - **Embeddings** (for vector search)
   - **Vector Stores**

### Connecting to Local Ollama

1. Add a "Chat Model" node
2. Select "Ollama"
3. Set the base URL to: `http://host.docker.internal:11434`
4. Choose your model (e.g., `gemma2`, `llama3`)

---

## Troubleshooting

### Container Won't Start

**Problem:** `docker-compose up -d` fails with "unauthorized" error

**Solution:**

```powershell
docker logout
docker-compose up -d
```

### Postgres is Unhealthy

**Problem:** `n8n-postgres-1` shows "(unhealthy)" status

**Solution:** Wait 30-60 seconds. The first start takes time to initialize the database. Check logs:

```powershell
docker-compose logs postgres
```

### Can't Access localhost:5678

**Check:**

1. Are containers running? `docker-compose ps`
2. Is port 5678 already in use by another app?
3. Try restarting: `docker-compose restart n8n`

### Lost Encryption Key

If you lose or change `N8N_ENCRYPTION_KEY`, you'll need to re-enter all saved credentials in n8n. Your workflows will remain, but stored API keys/passwords will be inaccessible.

---

## Data Backup

### What to Backup

To back up all your work, copy these folders:

- `postgres_data/` - Contains the database with all workflows and settings
- `n8n_data/` - Contains binary files and local n8n storage
- `.env` - Contains your configuration

### How to Backup

Simply copy the entire `YOUR FILE PATH e.g. C:\Local_n8n` folder to another location.

### Restoring

Copy the backup folder back to `YOUR FILE PATH e.g. C:\Local_n8n` and run `docker-compose up -d`.

---

## Upgrading n8n

To get the latest version of n8n:

```powershell
docker-compose down
docker-compose pull
docker-compose up -d
```

This downloads the latest `n8nio/n8n:latest` image and restarts with your existing data intact.

---

## Cost & Licensing

### Free Features (What You Have)

- ✅ Unlimited workflows
- ✅ Unlimited executions
- ✅ 400+ integrations
- ✅ All AI/LangChain nodes
- ✅ Use forever, no trial period
- ✅ No credit card required

### What Costs Money (You Don't Need)

- ❌ n8n Cloud (hosted version, ~$20/month) - You're self-hosting, so skip this
- ❌ Enterprise features (SSO, audit logs) - Only for big companies

**You can use your current setup indefinitely without paying anything.**

---

## Common Commands Reference

```powershell
# Start n8n
docker-compose up -d

# Stop n8n (keeps data)
docker-compose down

# Restart n8n
docker-compose restart

# View logs
docker-compose logs -f

# Check status
docker-compose ps

# Update to latest version
docker-compose pull && docker-compose up -d

# Remove everything (including data!)
docker-compose down -v  # ⚠️ WARNING: Deletes all workflows!
```

---

## Getting Help

- **Official Documentation**: https://docs.n8n.io/
- **Community Forum**: https://community.n8n.io/
- **GitHub**: https://github.com/n8n-io/n8n

---

## Quick Start Checklist

- [x] Docker Desktop installed and running
- [x] Files created: `docker-compose.yml` and `.env`
- [x] Containers started: `docker-compose up -d`
- [x] Web interface accessible: http://localhost:5678
- [x] Owner account created
- [ ] Create your first workflow!
- [ ] Connect to your local Ollama/FastAPI services
- [ ] Explore LangChain AI nodes

**You're all set! Start building amazing automation workflows! 🚀**
