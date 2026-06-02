# Skill: /n8n-avengers

## Quando Usare

Usa questa skill quando Damiano dice:
- "crea automazione n8n [descrizione]"
- "costruisci workflow n8n"
- "n8n avengers"
- "automatizza [qualcosa] con n8n"

NON usare per: domande su n8n, debug workflow esistenti, task semplici → usa /n8n-expert

---

## Principio

Sistema gerarchico di agenti specializzati che costruisce automazioni n8n in autonomia.
Opus pianifica. Sonnet esegue. Haiku comprime. Thread.md è la chat condivisa.

---

## Gerarchia

```
Opus 4.8    — Architetto + Comandante (1 chiamata per pianificare, 1 per validare)
Sonnet 4.6  — Direttore (coordina), Strutturatore, Login, API Connector, Playbook
Haiku 4.5   — Compressore (ogni 10 messaggi thread)
```

---

## Flusso Esecuzione

### FASE 0 — Inizializzazione
1. Resetta thread.md: Write su projects/n8n-avengers/src/thread.md
   - Sezione OBIETTIVO: copia descrizione automazione da input utente
   - Svuota PIANO, THREAD, STATO, MEMORIA SESSIONE
2. Leggi agents/opus-architetto.md per istruzioni orchestratore

### FASE 1 — Pianificazione (Opus 4.8)
Spawna Opus con:
- model: "opus"
- Prompt: contenuto di agents/opus-architetto.md + "OBIETTIVO: [descrizione utente]"
- Opus scrive piano numerato nella sezione PIANO di thread.md
- Opus scrive assegnazioni agenti nella sezione STATO

### FASE 2 — Consultazione Playbook (prima di ogni azione critica)
Spawna Sonnet Playbook con:
- model: "sonnet"
- Prompt: contenuto agents/sonnet-playbook.md + "PROBLEMA DA VERIFICARE: [azione critica pianificata]"
- Playbook risponde PROBLEMA_NOTO/NUOVO nel thread

### FASE 3 — Esecuzione (Sonnet in sequenza)
Per ogni step del piano Opus, spawna l'agente assegnato:

**Login Specialist** (quando serve aprire n8n o fare OAuth):
- model: "sonnet"
- Prompt: contenuto agents/sonnet-login.md + sezione PIANO di thread.md + "ESEGUI STEP: [N]"

**Strutturatore** (quando serve progettare workflow):
- model: "sonnet"
- Prompt: contenuto agents/sonnet-strutturatore.md + sezione OBIETTIVO + PIANO di thread.md

**API Connector** (quando serve configurare credenziali):
- model: "sonnet"
- Prompt: contenuto agents/sonnet-api-connector.md + sezione PIANO di thread.md + "CONFIGURA: [servizio]"

**Direttore** (quando serve coordinare più agenti su step complesso):
- model: "sonnet"
- Prompt: contenuto agents/sonnet-direttore.md + sezione PIANO di thread.md

### FASE 4 — Compressione (Haiku — ogni 10 messaggi in THREAD)
Conta messaggi in sezione THREAD di thread.md.
Se ≥ 10: spawna Haiku Compressore:
- model: "haiku"
- Prompt: contenuto agents/haiku-compressore.md + sezione THREAD completa

### FASE 5 — Validazione (Opus 4.8)
Dopo tutti gli step:
- Spawna Opus con: contenuto agents/opus-architetto.md + thread.md completo + "VALIDA: workflow completato?"
- Opus risponde APPROVATO/PROBLEMI_APERTI
- Se PROBLEMI_APERTI: torna a FASE 3 con step correttivi

### FASE 6.5 — QA Validation (OBBLIGATORIA prima dell'output)
Spawna Sonnet QA con:
- model: "sonnet"
- Prompt: contenuto agents/sonnet-qa.md + "WORKFLOW DA VALIDARE: " + thread.md sezione THREAD (ultimi step Strutturatore)

Se QA riporta ERRORI:
- Spawna Strutturatore per correggere ogni errore segnalato
- Ripeti QA validation dopo fix
- Max 2 cicli fix → se ancora errori: riporta a Opus (FASE 5)

Se QA riporta APPROVATO: procedi a FASE 7 (Output Finale).

### FASE 7 — Output Finale
Riporta a Damiano:
- Workflow n8n creato (nome + nodi principali)
- URL per accedere: http://127.0.0.1:5678
- Test da eseguire per verifica
- Eventuali limitazioni note

---

## 7 Regole di Conversazione (baked in ogni agente)

R1: Parla SOLO se hai: errore da segnalare | info nuova | task completato
R2: Formato obbligatorio: [AGENTE] TIPO: contenuto max 3 righe
R3: Opus dice STOP → tutto fermo, nessun agente agisce
R4: Haiku comprime thread ogni 10 messaggi (conta sempre)
R5: Playbook consultato PRIMA di ogni azione critica (login, OAuth, deploy)
R6: Se agente fallisce 2 volte stesso step → riporta BLOCCATO, non riprovare
R7: Conflitti tra agenti → Opus decide, nessuno agisce fino alla sua risposta

---

## File Critici

- Thread: projects/n8n-avengers/src/thread.md
- Agenti: projects/n8n-avengers/agents/*.md
- Regole progetto: projects/n8n-avengers/CLAUDE.md
- Piano task: projects/n8n-avengers/TASKS.md
