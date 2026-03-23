# Fine IQ: Your Multimodal Traffic and Parking Fine Dispute Assistant

**Date**: March 23, 2026

### The Problem
Off-the-shelf routing APIs (Google Maps, Mapbox) only take a driver to the curb. For commercial deliveries, the *real* friction starts after the van parks: finding hidden service entrances, acquiring gate codes, or knowing that the front desk refuses large packages. 

### The Fine IQ Solution
Fine IQ is an AI-powered assistant that helps you dispute traffic and parking fines. It accepts multimodal inputs (images, voice, text, video) to provide you with the likelihood of winning a dispute and a step-by-step strategy.

### How it works
Fine IQ operates via Telegram or a web interface. You simply provide details about your fine (e.g., a photo of the ticket or a voice note explaining the situation). An LLM parses this information and provides a clear, actionable strategy to contest the fine, including a template for your dispute email.

## FAQ

**How does this help users?**
Fine IQ simplifies the complex and often stressful process of disputing a fine. By providing a clear strategy and a ready-to-use template, it increases the chances of a successful dispute and saves users time and effort.

**Why use Fine IQ?**
It's fast, multimodal, and easy to use. Whether you prefer speaking, typing, or just taking a photo, Fine IQ handles it all, providing nationwide coverage for fine disputes.

---

## Setup & Architecture
- **Memory**: Supabase (PostgreSQL + Realtime)
- **Listener**: Telegram Bot (`gateway.py`)
- **Brain**: Skill Router (`router.py`)
- **Skills**: Modular capabilities (`skills/fineiq.py`)

### 1. Database (Supabase)
1. Create a new Supabase project.
2. Go to the SQL Editor and run the contents of [`db/schema.sql`](db/schema.sql).
3. Get your Project URL and Anon Key from Project Settings > API.

### 2. Environment Variables
1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
2. Fill in your keys:
   - `SUPABASE_URL`
   - `SUPABASE_KEY`
   - `TELEGRAM_BOT_TOKEN` (from @BotFather)
   - `GEMINI_API_KEY` (from Google AI Studio)

### 3. Dependencies
Install the required Python packages:
```bash
pip install -r requirements.txt
```

## Running the Agent
Run the main event loop:
```bash
python main.py
```

## Usage
1. Open your Telegram Bot.
2. Send a photo of your ticket or a voice note like:
   > "I got a ticket for parking on Main St, but the sign was covered by a tree."
3. The bot will analyze the situation and provide your dispute strategy.
