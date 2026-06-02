# n8n-avengers — Project Rules

## Stack
- Claude Code Max (no API key)
- Agent() tool per spawn agenti
- agentmemory per persistenza sessioni
- thread.md come chat condivisa tra agenti

## Comandi Chiave
- Attiva sistema: `/n8n-avengers [descrizione automazione]`
- Thread corrente: `projects/n8n-avengers/src/thread.md`
- Agenti: `projects/n8n-avengers/agents/*.md`

## Gerarchia Agenti
```
Opus 4.8    → Architetto + Comandante (pianifica, non esegue)
Sonnet 4.6  → Direttore, Strutturatore, Login, API Connector
Sonnet 4.6  → Playbook (solo consulenza, mai esecuzione)
Sonnet 4.6  → QA Validator (controllo finale post-build, pre-consegna)
Haiku 4.5   → Compressore thread
```

## Gotcha (mai ignorare)
1. thread.md va resettato a inizio ogni nuovo task (non accumulare sessioni diverse)
2. Opus spawna agenti SOLO dopo aver scritto piano completo su thread.md
3. Agente Login legge SEMPRE aiutini browser prima di toccare n8n
4. Playbook consultato PRIMA di ogni OAuth — mai dopo l'errore
5. Haiku comprime thread ogni 10 messaggi — non saltare, token esplodono

## Out of Scope
- Non modificare agenti senza testare su caso reale
- Non aggiungere agenti nuovi senza T-011 completato
- Non usare per task non-n8n (espansione futura separata)

## Skill Routing
- `/n8n-avengers` → questo sistema
- `/n8n-expert` → uso diretto senza orchestrazione (task semplici)

## Complexity Budget
- Max agenti attivi: 6
- Max messaggi thread prima di compressione: 10
- Max tentativi per agente: 2 → poi Opus riassegna

## Prossimo Task: T-001
