# Deliverable D2 — Trento Energy Portfolio Optimizer (TEPO)

Repository ufficiale del **Deliverable D2** (*Sviluppo, Architettura di Sistema, Specifiche Web API e Deployment*) per il progetto **TEPO** (*Trento Energy Portfolio Optimizer*), sviluppato nell'ambito dell'insegnamento di **Ingegneria del Software** (A.A. 2026/2027) presso l'**Università degli Studi di Trento** in cooperazione con l'iniziativa *"100 progetti per il Comune di Trento"*.

- **Codice sorgente del software:** [https://github.com/T-E-P-O/TEPO](https://github.com/T-E-P-O/TEPO)
- **Deliverable D1 (Requisiti):** [https://github.com/T-E-P-O/D1](https://github.com/T-E-P-O/D1)
- **Demo online (Render):** [https://tepo.onrender.com](https://tepo.onrender.com)
- **Team di sviluppo (Gruppo T14):**
  - Mirco Negri
  - Gabriele Duca
  - Riccardo Scheda

---

## Contenuto del Deliverable

In conformità alle direttive del corso per l'A.A. 2026/2027, il documento D2 unifica e integra la documentazione del processo di sviluppo in sprint e la progettazione architetturale di sistema (precedentemente collocata nel D3):

1. **Introduzione e Architettura di Sistema** (`sections/01_Introduzione_Architettura.tex`):
   - Scopo del deliverable D2 e principi guida della PA (*"L'AI propone. L'utente confronta. Il Comune decide."*).
   - Architettura logica a livelli e stack tecnologico motivato (Java 21, Spring Boot 3.3.4, Google OR-Tools CP-SAT 9.11, PostgreSQL 16, React 18, Vite, TypeScript, Nginx, Docker, Render).
   - Analisi di trade-off ingegneristico rispetto alle alternative tecnologiche esaminate.
2. **Organizzazione del Repository, Ambienti e Pipeline CI/CD** (`sections/02_Repository_Pipeline.tex`):
   - Albero completo del monorepo multi-modulo.
   - Strategia di branching con feature branch e convenzione dei commit in lingua italiana conforme a *Conventional Commits*.
   - Pipeline di Continuous Integration su GitHub Actions (`.github/workflows/ci.yml`); deploy via hook solo se il secret è configurato (attualmente non configurato: deploy manuale da dashboard Render).
   - Manuale operativo di avvio locale con Docker Compose e script di verifica.
3. **Epiche e Product Backlog** (`sections/03_Epiche_ProductBacklog.tex`):
   - Le 5 Macro-Epiche di progetto (EP-01 Dominio, EP-02 Scenari, EP-03 Ottimizzazione, EP-04 Analisi What-If, EP-05 AI e Importazione Dati).
   - Product Backlog completo con stima in Story Points (scala Fibonacci), priorità MoSCoW e allocazione negli sprint.
   - Formalizzazione della *Definition of Ready* (DoR) e della *Definition of Done* (DoD).
4. **Processo di Sviluppo Incrementale in Sprint** (`sections/04_Processo_Sviluppo_Sprint.tex`):
   - Rendicontazione dettagliata dei 4 Sprint di sviluppo bisettimanali (Sprint 1, Sprint 2, Sprint 3, Sprint 4).
   - Per ciascuno sprint: specifiche User Story, piani di implementazione tecnica, evoluzione progressiva dei Component Diagram e Class Diagram, suite di test collaudate e retrospettive agili.
5. **Architettura e Diagrammi Finali di Sistema** (`sections/05_Architettura_Diagrammi_Finali.tex`):
   - Component Diagram finale integrato.
   - Class Diagram completo del backend Spring Boot.
   - Entity-Relationship Diagram (ERD) e schema relazionale PostgreSQL con indici e tipi di dato a 64 bit.
   - Sequence Diagram dei flussi critici (ottimizzazione matematica, assistenza AI sovrintendente con fallback e validazione umana, importazione CSV a due stadi con dataset salvato transazionale).
6. **Specifiche delle Web API (RESTful & OpenAPI 3.0)** (`sections/06_Specifiche_Web_API.tex`):
   - Standard RESTful, codici di stato HTTP e gestione centralizzata degli errori (RFC 7807).
   - Specifica formale delle 29 operazioni REST su 25 percorsi (9 controller, `oas3.yaml`), con URI, payload JSON di richiesta/risposta ed esempi dal dataset demo sintetico (100 edifici demo sintetici, coordinate sintetiche su Trento).
7. **Frontend Architecture e User Experience** (`sections/07_Frontend_UX.tex`):
   - Architettura della SPA React 18, gestione dello stato di sessione A/B e routing.
   - Design System "Strumento Civico" (temi *Chiaro* / *Scuro*, accessibilità orientata a WCAG 2.1 AA (audit formale e misura strumentale del contrasto non ancora eseguiti), tavolozza comandi `Ctrl+K`).
   - Undici viste in navigazione: Dashboard, Scenario, Risultato, Confronto, Sensibilità, Edifici, Interventi, Mappa, Import, Assistente AI, Impostazioni AI; schermate reali del frontend finale (2 gennaio 2027, dati sintetici).
   - Schede analitiche e screenshot reali delle viste operative dell'applicazione, incluse Assistente AI e Impostazioni AI.
8. **Deployment e Infrastruttura di Esercizio** (`sections/08_Deployment_Esercizio.tex`):
   - Containerizzazione con immagini Docker multi-stage (backend e frontend).
   - Orchestrazione locale con `docker-compose.yaml`.
   - Blueprint Infrastructure-as-Code `render.yaml` per Render con managed PostgreSQL, normalizzazione dinamica della porta e delle connessioni TLS. Il deploy da CI via hook avviene solo se il secret dell'hook è configurato; allo stato attuale non lo è, quindi il deploy è manuale dalla dashboard Render.
   - Obiettivi prestazionali, limiti configurati del solver e protocollo di misura (nessuno SLA dichiarato senza misure registrate).
9. **Tracciabilità dei Requisiti e Conclusioni** (`sections/09_Tracciabilita_Conclusioni.tex`):
   - Matrice di tracciabilità end-to-end (RF/RNF $\leftrightarrow$ US $\leftrightarrow$ Componenti $\leftrightarrow$ Endpoint API $\leftrightarrow$ Test $\leftrightarrow$ Stato), con coperture parziali e debiti aperti dichiarati (login #23, pilot dati reali #35, endpoint `/api/runs` senza test dedicati, contrasto WCAG non misurato strumentalmente, nessun report di copertura).
   - Analisi delle variazioni rispetto alla baseline di D1.
   - Conclusioni sull'efficacia dello Specification-Driven Development e prospettive evolutive.

---

## Registro delle modifiche

- **v1.4 (2 gennaio 2027):** allineamento a TEPO `main` del 2 gennaio 2027 — Assistente AI conversazionale, chiavi AI multiple per provider, import salvati (dataset attivabili), mappa Google Maps principale con fallback OpenStreetMap, stampa A4, 29 operazioni API su 25 percorsi, figure del frontend finale, temi Chiaro/Scuro. Coperture parziali e debiti aperti dichiarati in Sezione 9.
- **Strumenti di sviluppo:** GitHub, Overleaf, Docker/Render, OpenCode e HyperFrames (per il video), allineati al D3.

La release corrente del deliverable è la **v1.4**, con il PDF compilato allegato.

## Compilazione locale e Overleaf

### Compilazione locale (LaTeX)
Per compilare il documento PDF a partire dai sorgenti:

```bash
# Tramite tectonic (consigliato, compila autonomamente scaricando i pacchetti)
tectonic D2_main.tex

# Oppure tramite latexmk
latexmk -pdf D2_main.tex

# Oppure tramite pdflatex
pdflatex D2_main.tex
pdflatex D2_main.tex
```

Il PDF si genera dai sorgenti con i comandi sopra; le release del deliverable, quando pubblicate, allegano il PDF compilato.

### Sincronizzazione con Overleaf
Il repository è predisposto per l'importazione diretta o la sincronizzazione Git con [Overleaf](https://www.overleaf.com):
- Master file: `D2_main.tex`
- Compilatore: `pdfLaTeX`
