# Contract Drafting AI - Complete Setup & Build Guide

## 🚀 Quick Start (5 minutes)

```bash
# 1. Clone and navigate to project
git clone https://github.com/ashuprakash-cyber/contract-drafting-ai.git
cd contract-drafting-ai

# 2. Backend setup
cd backend
npm install
echo 'ANTHROPIC_API_KEY=your_key_here' > .env
npm run dev

# 3. Frontend setup (in new terminal)
cd frontend
npm install
npm start
```

## 📦 Project Structure

```
contract-drafting-ai/
├── backend/               # Node.js + Express API
│   ├── src/
│   │   ├── server.ts      # Main API server
│   │   ├── services/      # Core business logic
│   │   ├── data/          # Templates & clauses
│   │   ├── utils/         # Validation, encryption, logging
│   │   └── middleware/    # Auth, error handling
│   ├── package.json
│   └── .env.example
├── frontend/              # React UI
│   ├── src/
│   │   ├── components/    # React components
│   │   ├── hooks/         # State management
│   │   └── App.tsx
│   └── package.json
└── README.md
```

## 🔑 API Keys Required

1. **Anthropic Claude API** (for contract generation)
   - Get key: https://console.anthropic.com
   - Add to backend/.env: `ANTHROPIC_API_KEY=sk-ant-...`

2. (Optional) **Pinecone API** (for RAG vector search)
   - Get key: https://www.pinecone.io
   - Add to backend/.env: `PINECONE_API_KEY=...`

## 🛠 Core Features

### 1. Draft Contracts
- Input: Contract type, parties, commercial terms
- Output: Full contract draft with AI generation
- API: `POST /api/draft`

### 2. Analyze Redlines
- Input: Original draft + counterparty draft
- Output: Deviations with risk levels + negotiation tips
- API: `POST /api/redline`

### 3. Search Clause Library
- Input: Natural language query
- Output: Matching clauses with explanations
- API: `POST /api/clauses/search`

### 4. Explain Clauses
- Input: Clause text
- Output: Purpose, implications, risks, alternatives
- API: `POST /api/clauses/explain`

## 📋 Supported Contract Types

- **NDA** - Non-Disclosure Agreement (confidentiality, residuals)
- **MSA** - Master Service Agreement (services, IP, liability)
- **DPA** - Data Processing Agreement (GDPR/DPDP compliance)
- **Employment** - Employment Agreement

## 🎯 Implementation Roadmap

✅ Phase 1 (Complete):
- Backend API structure
- Template system
- Playbook enforcement
- LLM integration (Claude)

🔄 Phase 2 (In Progress):
- React frontend components
- Clause library database
- Redline comparison engine
- Audit logging

🔜 Phase 3 (Planned):
- Vector embeddings (Pinecone)
- E-signature integration
- Contract CLM integration
- Advanced analytics dashboard

## 💻 Development

### Backend Development
```bash
cd backend
npm run dev          # Start with hot reload
npm run build        # Build for production
npm start            # Run production build
```

### Frontend Development
```bash
cd frontend
npm start            # Start dev server
npm run build        # Build for production
```

## 🔐 Security & Compliance

- All sensitive data encrypted
- Audit logging for all actions
- Human-in-the-loop review required
- Indian law compliance (IT Act 2000, DPDP 2023)
- Tenant/user data isolation

## 📝 Example API Calls

### Draft a Contract
```bash
curl -X POST http://localhost:3001/api/draft \
  -H "Content-Type: application/json" \
  -d '{
    "contractType": "NDA",
    "parties": {
      "discloser": "Tech Startup Inc.",
      "recipient": "Consulting Firm Ltd."
    },
    "terms": {
      "duration": "2 years",
      "jurisdiction": "India"
    }
  }'
```

### Analyze Redlines
```bash
curl -X POST http://localhost:3001/api/redline \
  -H "Content-Type: application/json" \
  -d '{
    "contractType": "MSA",
    "originalDraft": "[original contract text]",
    "counterpartyDraft": "[counterparty contract text]"
  }'
```

## 📚 Complete Code Files

See the repository for all implementation files:
- Backend: `backend/src/server.ts`, `services/`, `data/`, `utils/`
- Frontend: `frontend/src/components/`, `hooks/`
- Configuration: `.env.example`, `package.json` files

## 🤝 Contributing

This is a legal tech project specializing in Indian contract law. Contributions welcome!

## 📄 License

MIT License - See LICENSE file
