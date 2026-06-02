# n8n-avengers

Sistema di agenti AI specializzati per costruire automazioni n8n in autonomia.

Opus 4.8 pianifica. Sonnet 4.6 esegue. Haiku 4.5 comprime. Zero blocchi.

---

## Come funziona

Scrivi `/n8n-avengers crea automazione: [descrizione]` e il sistema costruisce il workflow n8n completo senza input aggiuntivi.

```
Tu: /n8n-avengers crea automazione Gmail → Calendar
      ↓
Opus pianifica 16 step
      ↓
Agenti specializzati eseguono in sequenza
      ↓
QA Validator controlla errori
      ↓
Workflow funzionante in n8n
```

---

## Agenti

| Agente | Modello | Ruolo |
|--------|---------|-------|
| Architetto | Opus 4.8 | Pianifica, non esegue mai |
| Direttore | Sonnet 4.6 | Coordina agenti, distribuisce ordini |
| Strutturatore | Sonnet 4.6 | Progetta nodi e struttura workflow |
| Login Specialist | Sonnet 4.6 | Browser, sessioni n8n, OAuth |
| API Connector | Sonnet 4.6 | Credenziali, verifica post-OAuth |
| Playbook | Sonnet 4.6 | Knowledge base 15+ errori noti |
| QA Validator | Sonnet 4.6 | Controllo qualità pre-consegna (8 check) |
| Compressore | Haiku 4.5 | Comprime thread ogni 10 messaggi |

---

## Prerequisiti

- Claude Code Max (abbonamento)
- n8n installato in locale (`npm install -g n8n`)
- Chrome DevTools MCP configurato (per browser automation)

---

## Setup

### 1. Copia la skill

```
.claude/skills/n8n-avengers/SKILL.md  →  tua cartella .claude/skills/
projects/n8n-avengers/agents/         →  tua cartella projects/n8n-avengers/
projects/n8n-avengers/src/thread.md   →  tua cartella projects/n8n-avengers/src/
```

### 2. Configura il tuo account Google

Nei file agents/ cerca `[TUO_ACCOUNT_GOOGLE]` e sostituisci con la tua email Google:

```bash
# Su Mac/Linux
grep -r "\[TUO_ACCOUNT_GOOGLE\]" projects/n8n-avengers/agents/

# Su Windows PowerShell
Select-String -Path "projects\n8n-avengers\agents\*" -Pattern "\[TUO_ACCOUNT_GOOGLE\]"
```

### 3. Avvia n8n

```powershell
# Windows
$env:N8N_SECURE_COOKIE='false'; n8n start

# Mac/Linux
N8N_SECURE_COOKIE=false n8n start
```

### 4. Usa la skill

```
/n8n-avengers crea automazione: quando ricevo email con oggetto URGENTE, crea evento Calendar domani
```

---

## Automazioni testate

- Gmail → Google Calendar (evento da email)
- Schedule → Gmail (report settimanale con riassunto AI)
- Webhook → Gmail + Calendar
- Gmail → Google Sheets

---

## Struttura file

```
.claude/skills/n8n-avengers/
└── SKILL.md                    ← skill principale (trigger + flusso)

projects/n8n-avengers/
├── agents/
│   ├── opus-architetto.md
│   ├── sonnet-direttore.md
│   ├── sonnet-strutturatore.md
│   ├── sonnet-login.md
│   ├── sonnet-api-connector.md
│   ├── sonnet-playbook.md
│   ├── sonnet-qa.md
│   └── haiku-compressore.md
├── src/
│   └── thread.md               ← chat condivisa tra agenti (reset per ogni task)
├── SPEC.md
├── TASKS.md
├── CLAUDE.md
└── ONBOARDING.md
```

---

## 7 Regole di conversazione

Gli agenti seguono queste regole per non bloccarsi:

1. Parla solo se hai errore, info nuova, o task completato
2. Formato obbligatorio: `[AGENTE] TIPO: contenuto max 3 righe`
3. Opus dice STOP → tutto fermo
4. Haiku comprime thread ogni 10 messaggi
5. Playbook consultato prima di ogni OAuth
6. Agente fallisce 2 volte → Opus riassegna
7. Conflitti → voto, Opus ha veto

---

## Licenza

MIT — usa, modifica, condividi liberamente.
