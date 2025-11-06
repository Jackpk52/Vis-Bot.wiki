# Installation Guide

## Prerequisites

- Python 3.8 or higher
- Discord Bot Token
- Server with Manage Messages permission

## Step-by-Step Setup

### 1. Bot Creation
1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. Create a New Application
3. Navigate to the "Bot" section
4. Create a bot and copy the token
5. Enable these Privileged Gateway Intents:
   - Message Content Intent
   - Server Members Intent

### 2. Bot Invitation
Use this invite URL (replace CLIENT_ID with your bot's ID):

[https://discord.com/oauth2/authorize?client_id=CLIENT_ID&permissions=274878032960&scope=bot%20applications.commands](https://discord.com/oauth2/authorize?client_id=CLIENT_ID&permissions=274878032960&scope=bot%2520applications.commands)


### 3. Local Setup
```bash
# Clone the repository
git clone https://github.com/yourusername/sprite-bot.git
cd sprite-bot

# Install dependencies
pip install -r requirements.txt

# Create environment file
echo "DISCORD_TOKEN=your_bot_token_here" > .env

# Deploy slash commands
python deploy-commands.py

# Run the bot
python main.py

# Docker Setup (Alternative)

# Dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY . .
RUN pip install -r requirements.txt

CMD ["python", "main.py"]

# Required Permissions

Send Messages

Attach Files

Use Slash Commands

Read Message History

