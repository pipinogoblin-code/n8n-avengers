# SPEC — n8n-avengers
*Data: 2026-06-02 | Stack: Claude Code Skills + Agent() tool + agentmemory | Sizing: SMALL*

---

## Problem Statement

Claude si blocca a costruire automazioni n8n: login browser, credenziali OAuth, workflow complessi richiedono troppi tentativi e deviazioni.

## Problema Esteso

Ogni sessione n8n con Claude Code:
- 3-5 tentativi falliti su login browser prima di riuscire
- Credenziali OAuth configurate male (campo calendar sbagliato, account sbagliato)
- Workflow complessi che perdono il filo a metà costruzione
- Contesto perso tra sessioni — si riparte da zero ogni volta

Costo: 30-60 minuti sprecati su ogni sessione n8n.

## Soluzione

Skill `/n8n-avengers` che attiva una gerarchia di agenti specializzati:
- Opus 4.8 pianifica e coordina
- Sonnet 4.6 specializzati eseguono task singoli
- thread.md come chat condivisa tra agenti
- Playbook con tutti gli errori noti pre-caricato

## User Stories

1. Come Damiano, voglio dire "crea automazione Gmail → Calendar" e ricevere il workflow funzionante senza blocchi
2. Come Damiano, voglio che gli agenti risolvano errori OAuth autonomamente senza chiedermi conferma
3. Come Damiano, voglio che la sessione successiva ricordi cosa ha funzionato in quella precedente

## Criteri di Accettazione

- REQ-001: `/n8n-avengers [descrizione]` produce workflow n8n funzionante entro 1 sessione
- REQ-002: Agente Login Specialist apre n8n e verifica sessione senza input utente
- REQ-003: Agente API Connector configura credential OAuth correttamente al primo tentativo
- REQ-004: Se un agente fallisce 2 volte → Opus riassegna automaticamente senza chiedere
- REQ-005: thread.md mantiene storico completo — sessione successiva riparte da contesto salvato
- REQ-006: Playbook agent consultato PRIMA di ogni azione critica (login, OAuth, deploy)

## Out of Scope

- Automazioni al di fuori di n8n (Python scripts, API dirette)
- Uso commerciale / multi-utente
- Agenti AI builder (estensione futura separata)

## Metriche di Successo

- Automazione Gmail → Calendar costruita in < 15 minuti (oggi: 45+ min)
- Zero richieste di conferma all'utente durante costruzione workflow standard

## ROI Stima

- Risparmio: 30 min/sessione × 3 sessioni/settimana = 90 min/settimana
- Costo build: ~6 ore
- Break-even: 4 settimane → verde

## Test Autonomia

Sistema (gira senza input utente durante esecuzione).

## Potenziale Prodotto

No — uso personale.
