# TaskFlow

Applicazione di gestione progetti e task (in stile Trello semplificato), sviluppata come progetto personale per dimostrare competenze full-stack su più tecnologie: **C# / .NET**, **Angular**, **React** e, in fase successiva, **Spring Boot**.

## Obiettivo del progetto

Questo progetto nasce per due motivi:

1. **Consolidare e dimostrare** competenze in C# e .NET (richieste in fase di colloquio)
2. **Imparare** Angular, React e Spring Boot costruendo qualcosa di concreto e coerente, invece di tutorial isolati

L'idea è avere un'unica applicazione, con un solo backend e due frontend diversi (stessa interfaccia implementata sia in Angular che in React), per poter mostrare in un colloquio sia la padronanza del backend richiesto sia la capacità di adattarsi a stack diversi.

## Cos'è TaskFlow

Un gestionale semplificato di progetti e task, simile a Trello/Asana in versione ridotta. Un utente può:

- Registrarsi e autenticarsi
- Creare progetti
- Invitare altri utenti come membri di un progetto
- Creare task all'interno di un progetto, assegnarli a un membro, impostare priorità, stato (Da fare / In corso / Fatto) e scadenza
- Commentare i task

## Stack tecnologico

### Backend
- **ASP.NET Core Web API** (.NET 10)
- **Entity Framework Core** (SQLite in sviluppo)
- **Autenticazione JWT** con ruoli (Admin / Member)
- **Swagger / OpenAPI** per la documentazione interattiva delle API
- Architettura a livelli: **Controller → Service → Repository**, con DTO per non esporre mai le entità del database direttamente

### Frontend
- **Angular** — prima versione dell'interfaccia
- **React** — stessa interfaccia, seconda implementazione, per confrontare i due approcci

### Estensione futura (Fase 2/3)
- **Spring Boot** (Java) — microservizio indipendente per la gestione delle notifiche, comunicante via REST/message queue con il backend principale, per dimostrare un'architettura poliglotta a microservizi

### Infrastruttura
- **Docker / docker-compose** per l'avvio dell'intero stack con un solo comando
- **Git / GitHub** per il versionamento

## Architettura

```
TaskFlow/
 ├── TaskFlow.Api/        Backend ASP.NET Core Web API (C#)
 ├── taskflow-angular/    Frontend Angular
 ├── taskflow-react/      Frontend React
 └── README.md
```

### Modello dati

- **User**: utente registrato (email, password hashata con BCrypt, ruolo)
- **Project**: progetto, con un proprietario (Owner) e più membri
- **ProjectMember**: tabella ponte per la relazione molti-a-molti tra User e Project
- **TaskItem**: task appartenente a un progetto, assegnabile a un utente, con stato e priorità
- **Comment**: commento associato a un task

### Endpoint principali (backend)

| Metodo | Endpoint | Descrizione |
|---|---|---|
| POST | `/api/auth/register` | Registrazione utente |
| POST | `/api/auth/login` | Login, restituisce JWT |
| GET | `/api/projects` | Lista progetti dell'utente autenticato |
| POST | `/api/projects` | Crea un nuovo progetto |
| GET | `/api/projects/{id}` | Dettaglio progetto |
| PUT | `/api/projects/{id}` | Modifica progetto |
| DELETE | `/api/projects/{id}` | Elimina progetto (solo Owner/Admin) |
| GET | `/api/projects/{id}/tasks` | Task di un progetto |
| POST | `/api/tasks` | Crea task |
| PUT | `/api/tasks/{id}` | Modifica task |
| DELETE | `/api/tasks/{id}` | Elimina task |
| POST | `/api/tasks/{id}/comments` | Aggiungi commento a un task |

## Stato di avanzamento

- [x] Setup ambiente di sviluppo (.NET, Node, Angular CLI)
- [x] Creazione progetto ASP.NET Core Web API
- [x] Configurazione Swagger UI
- [x] Definizione dei Models (User, Project, ProjectMember, TaskItem, Comment)
- [x] Configurazione DbContext e prima migration
- [x] Database SQLite creato (taskflow.db)
- [x] DTO di autenticazione (RegisterDto, LoginDto, AuthResponseDto)
- [x] Configurazione JWT in appsettings.json
- [x] AuthService (hashing password con BCrypt + generazione token JWT)
- [x] Registrazione AuthService in Program.cs (Dependency Injection + JWT Bearer)
- [x] AuthController con endpoint register/login
- [x] Test manuale endpoint Auth da Swagger (registrazione e login verificati, JWT generato correttamente)
- [ ] CRUD Progetti
- [ ] CRUD Progetti
- [ ] CRUD Task
- [ ] CRUD Commenti
- [ ] Frontend Angular
- [ ] Frontend React
- [ ] Microservizio Spring Boot (notifiche)
- [ ] Dockerizzazione completa
- [ ] Deploy

## Note tecniche di approfondimento

Sezione con concetti chiave del progetto spiegati in breve — utile come ripasso prima di un colloquio.

### Cosa sono le migrations (Entity Framework Core)

Le classi C# (i **Models**, es. `User`, `Project`, `TaskItem`) e il **database** sono due cose separate: le prime sono solo codice, il secondo è dove i dati vengono realmente salvati su disco, in tabelle.

Una **migration** è uno step di cambiamento del database, generato automaticamente da Entity Framework Core leggendo i Models. Il flusso è:

1. Si scrivono/modificano le classi C# (i Models)
2. Si lancia `dotnet ef migrations add NomeMigration` → EF Core confronta lo stato attuale del database con le classi C# e genera un file di codice che descrive i comandi SQL necessari (senza ancora eseguirli)
3. Si lancia `dotnet ef database update` → EF Core esegue davvero quei comandi sul database, creando/modificando le tabelle

**Perché è utile:**
- **Tracciabilità**: ogni migration è salvata in `Migrations/`, quindi c'è uno storico di ogni modifica allo schema del database nel tempo (simile ai commit Git, ma per il database)
- **Riproducibilità**: su un altro computer basta `dotnet ef database update` per ricreare il database identico, senza scrivere SQL a mano
- **Evolutività**: se in futuro si aggiunge un campo a un Model, basta una nuova migration ed EF Core capisce da solo se serve un `ALTER TABLE` o altro, senza ricreare tutto da zero

### Convenzione sui file

Un file contiene una sola classe, con lo stesso nome (es. `RegisterDto.cs` contiene solo `RegisterDto`). Rende il progetto più leggibile ed è la convenzione standard in C#/.NET.

## Come avviare il progetto (backend)

```bash
cd TaskFlow.Api
dotnet run
```

L'API sarà disponibile su `http://localhost:5070`, con Swagger UI su `http://localhost:5070/swagger`.

## Autrice

Progetto personale realizzato da Federica Pilato come portfolio tecnico multi-stack.