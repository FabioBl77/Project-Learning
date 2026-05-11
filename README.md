# Tech-Worms

## Descrizione del Progetto

TechBook è un'applicazione web sviluppata con Spring Boot che implementa un sistema di gestione per una libreria digitale interattiva. L'applicazione permette agli utenti di registrarsi, esplorare una collezione di libri, partecipare a sfide di lettura e competere in classifiche globali. Include funzionalità amministrative per la gestione di utenti, libri e sfide.

### Funzionalità Principali

#### Per gli Utenti Normali:
- **Registrazione e Login**: Gli utenti possono creare un account e accedere al sistema.
- **Esplorazione Libreria**: Visualizzazione della collezione di libri disponibili, con dettagli sui libri e statistiche di lettura.
- **Partecipazione a Sfide**: Gli utenti possono unirsi a sfide di lettura proposte, leggere libri e completare le sfide entro le scadenze.
- **Classifiche**: Visualizzazione delle classifiche globali basate sul numero di letture e completamenti di sfide.
- **Profilo Personale**: Gestione del proprio profilo, visualizzazione delle sfide personali e dello storico delle letture.
- **Lettura Libri**: Possibilità di leggere libri direttamente nell'applicazione.

#### Per gli Amministratori:
- **Gestione Utenti**: Visualizzazione, modifica e rimozione degli utenti registrati.
- **Gestione Libri**: Aggiunta, modifica e rimozione di libri dalla libreria.
- **Gestione Sfide**: Creazione, modifica e monitoraggio delle sfide di lettura.
- **Dashboard Amministrativa**: Panoramica generale dello stato del sistema, utenti attivi, sfide in corso, ecc.

### Architettura Tecnica

- **Framework**: Spring Boot 3.5.0
- **Linguaggio**: Java 17
- **Database**: MySQL (ospitato su Aiven Cloud)
- **Template Engine**: Thymeleaf per le viste HTML
- **Build Tool**: Maven
- **Dipendenze Principali**:
  - Spring Boot Starter Web: Per lo sviluppo di applicazioni web
  - Spring Boot Starter Data JDBC: Per l'accesso al database relazionale
  - Spring Boot Starter Thymeleaf: Per il rendering dei template
  - MySQL Connector/J: Driver JDBC per MySQL
  - Spring Boot DevTools: Per lo sviluppo e il debugging

### Struttura del Progetto

- `backend/`: Directory principale del backend
  - `src/main/java/com/libreria/techbook/`: Codice sorgente Java
    - `controller/`: Controller per la gestione delle richieste HTTP
    - `model/`: Classi modello per rappresentare entità (User, Prodotto, Challange, ecc.)
    - `service/`: Servizi per la logica di business e accesso ai dati
    - `configuration/`: Configurazioni aggiuntive
  - `src/main/resources/`: Risorse statiche e di configurazione
    - `templates/`: Template Thymeleaf per le pagine HTML
    - `static/`: File statici (CSS, immagini)
    - `application.properties`: Configurazione dell'applicazione
  - `pom.xml`: File di configurazione Maven

### Come Eseguire l'Applicazione

1. Assicurati di avere Java 17 installato.
2. Clona il repository.
3. Naviga nella directory `backend/`.
4. Esegui `mvnw spring-boot:run` (su Windows) o `./mvnw spring-boot:run` (su Linux/Mac).
5. L'applicazione sarà disponibile su `http://localhost:8080`.

### Database

L'applicazione utilizza un database MySQL ospitato su Aiven Cloud. Le credenziali sono configurate in `application.properties`. L'applicazione crea automaticamente le tabelle necessarie al primo avvio.

### Contributi

Questo progetto è stato sviluppato come demo per Spring Boot e può essere esteso con ulteriori funzionalità.