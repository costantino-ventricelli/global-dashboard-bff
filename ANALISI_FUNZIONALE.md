# Analisi Funzionale: Global Dashboard

## Obiettivo del Progetto
Realizzare una dashboard globale che aggreghi dati da diverse fonti eterogenee (SOAP e REST) per fornire informazioni integrate sui paesi del mondo.
La funzionalità "Core" sarà mostrare le previsioni meteo (o il meteo storico) in corrispondenza delle festività nazionali dei vari paesi.

## Servizi Esterni Integrati
*   **CountryInfoService (SOAP)**: Dati Geografici (Capitali, Bandiere).
*   **Nager.Date (REST)**: Giorni festivi.
*   **Open-Meteo (REST)**: Meteo.

---

## User Stories

### Story 0: Landing Page (Accesso Pubblico)
**Attore**: Visitatore

1.  **Arrivo sul Sito**: L'utente digita l'URL dell'applicazione.
2.  **Visualizzazione Landing**: Il sistema mostra una pagina di benvenuto accattivante con:
    *   **Hero Section**: Titolo ("Your World, Your Dashboard") e spiegazione del servizio.
    *   **Call to Action**: Due pulsanti ben visibili "Accedi" e "Registrati".
3.  **Navigazione**:
    *   Cliccando su "Accedi" -> va alla pagina di Login.
    *   Cliccando su "Registrati" -> va alla pagina di Registrazione.

### Story 1: Registrazione Utente
**Attore**: Visitatore (Utente non loggato)

1.  **Accesso alla Piattaforma**: L'utente accede alla Home Page pubblica dell'applicazione.
2.  **Avvio Registrazione**: L'utente clicca sulla CTA (Call to Action) "Registrati" presente nell'header o nella landing page.
3.  **Compilazione Dati**: Il sistema presenta un form di registrazione. L'utente inserisce:
    *   **Username**: Un identificativo univoco.
    *   **Email**: Un indirizzo email valido.
    *   **Password**: Una password sicura.
    *   **Conferma Password**: Per evitare errori di digitazione.
4.  **Conferma**: L'utente clicca sul bottone "Crea Account".
5.  **Esito**:
    *   Se i dati sono validi, il sistema crea l'utenza e reindirizza l'utente alla pagina di Login con un messaggio di successo.
    *   Se ci sono errori (es. username già in uso), il sistema mostra un messaggio di errore chiaro.

### Story 2: Login e Accesso
**Attore**: Utente Registrato

1.  **Accesso al Login**: L'utente clicca su "Accedi" dalla Home Page.
2.  **Inserimento Credenziali**: L'utente inserisce Username e Password.
3.  **Autenticazione**: L'utente clicca su "Login".
4.  **Redirezione**:
    *   Il sistema verifica le credenziali.
    *   In caso di successo, l'utente viene reindirizzato alla sua "Home Personale" (Dashboard View).

### Story 3: Creazione Nuova Dashboard
**Attore**: Utente Loggato

1.  **Visualizzazione Home Personale**: L'utente atterra nella sua area riservata. Se non ha ancora dashboard, vede un messaggio di benvenuto e un pulsante ben visibile "Crea la tua prima Dashboard".
2.  **Definizione Dashboard**: Cliccando il pulsante, appare un modale o una nuova pagina dove inserire:
    *   **Nome Dashboard**: (Es. "Viaggio di Nozze", "Monitoraggio Clienti Esteri").
    *   **Descrizione** (Opzionale): Una breve nota.
3.  **Salvataggio**: L'utente conferma la creazione.
4.  **Esito**: Il sistema mostra la nuova Dashboard vuota, pronta per essere popolata.

### Story 4: Aggiunta Widget Paese e Visualizzazione Dati
**Attore**: Utente Loggato all'interno di una Dashboard

1.  **Aggiunta Widget**: L'utente clicca sul pulsante "Aggiungi Paese".
2.  **Selezione Paese**:
    *   Il sistema interroga il servizio esterno (SOAP) per ottenere l'elenco aggiornato dei paesi.
    *   L'utente visualizza una lista a tendina (o con ricerca) e seleziona il paese desiderato (es. "Francia").
3.  **Configurazione e Salvataggio**: L'utente conferma la scelta.
4.  **Visualizzazione Widget**: Il widget appare nella dashboard caricando i dati in tempo reale:
    *   **Intestazione**: Mostra il Nome del Paese e la Bandiera (da SOAP).
    *   **Dati Festività/Meteo**: Il sistema recupera le festività imminenti (da REST Nager.Date) e per ciascuna interroga il meteo sulla capitale (da REST Open-Meteo).
    *   **Risultato**: L'utente vede una lista tipo: *"14 Luglio - Presa della Bastiglia: Soleggiato 28°C"*.

## Bozza Interfaccia Utente (UI Mockups)

Ecco le bozze grafiche definitive in stile **Material You** per guidare lo sviluppo dell'interfaccia.

### Landing Page (Pubblica)
![Landing Page](./docs/img/landing_page_material_you_1766569117302.png)

### Registrazione
![Registrazione](./docs/img/registration_page_material_you_refined_1766568359560.png)

### Login
![Login](./docs/img/login_page_material_you_1766568041062.png)

### Dashboard - Lista Widget
![Dashboard](./docs/img/dashboard_material_you_refined_1766568373761.png)
