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