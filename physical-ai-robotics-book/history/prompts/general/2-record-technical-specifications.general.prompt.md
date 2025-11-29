---
id: 2
title: Record technical specifications
stage: general
date: 2025-11-29
surface: agent
model: claude-sonnet-4-5-20250929
feature: none
branch: main
user: unknown
command: /sp.specification
labels: [specification, technical]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
 - none
tests:
 - none
---

## Prompt

# Technical Specifications

## 1. The Book (Frontend)
- **Framework:** Docusaurus 3.x
- **Deployment:** GitHub Pages
- **Styling:** Custom CSS for "Robotics/Cyberpunk" aesthetic.

## 2. The Brain (Backend API)
- **Language:** Python 3.10+
- **Framework:** FastAPI
- **Database (Vector):** Qdrant Cloud (Free Tier)
- **Database (Relational):** Neon (Serverless Postgres) for User Data.
- **Auth:** Node.js Auth Server using Better-Auth (connected to Neon).

## 3. The RAG System
- **LLM:** OpenAI GPT-4o-mini (via ChatKit/LangChain)
- **Embeddings:** OpenAI text-embedding-3-small
- **Context:** Must support "Selected Text" search.

## 4. Bonus Features
- **Personalization:** API endpoint to rewrite text based on User Hardware Profile (stored in Neon).
- **Translation:** API endpoint to translate text to Urdu.
- **Matrix Skills:** Claude Code skills defined in `/skills` folder.

## Response snapshot

Recorded the technical specifications for the project.

## Outcome

- ✅ Impact: Recorded technical specifications
- 🧪 Tests: none
- 📁 Files: none
- 🔁 Next prompts: Implement the features according to the specifications
- 🧠 Reflection: Ensure all specifications are clear and implementable.
