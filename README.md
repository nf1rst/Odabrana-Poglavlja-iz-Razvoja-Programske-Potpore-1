# Headphone Manager

A **desktop CRUD application** for managing a headphone catalog, written in **Java** with a **JavaFX** user interface and a **Microsoft SQL Server** database. Headphone data can also be imported from a **dummy custom REST API**, which is fetched on a background thread so the UI never freezes.

## Features

- Create, read, update and delete headphones
- Table view with selection, form-based editing and input validation
- Import headphone data from a dummy custom API without blocking the UI
- Drag and drop headphone comparison feature
- Authentication and password storage with BCrypt
- Database access through a HikariCP connection pool
- Clean separation between UI, logic and data access

## Project overview

| Area               | Technology                              |
|--------------------|-----------------------------------------|
| Language           | Java 25                                 |
| UI                 | JavaFX                                  |
| Database           | Microsoft SQL Server (MSSQL)            |
| Connection pooling | HikariCP                                |
| JDBC driver        | Microsoft JDBC Driver for SQL Server    |
| External data      | Dummy custom REST API (JSON over HTTP)  |
| Concurrency        | Background threads / JavaFX `Task`      |
| Build tool         | Maven                                   |

## Architecture

The application follows a layered, pattern-based structure that keeps the JavaFX UI separate from business logic and database code.

```
┌─────────────────────────────┐
│  View (JavaFX / FXML)       │  Screens, tables, forms
├─────────────────────────────┤
│  Controller                 │  UI events, calls services
├─────────────────────────────┤
│  Service / API client       │  Logic, validation, API fetching
├─────────────────────────────┤
│  Repository                 │  SQL queries via JDBC
├─────────────────────────────┤
│  HikariCP  →  MSSQL         │  Pooled connections
└─────────────────────────────┘
```

Data flows in two ways:

1. **User actions** (add, edit, delete) go from the controller through the service and DAO to the database.
2. **API import** runs on a background thread, fetches JSON from the dummy API, maps it to `Headphone` objects and saves them through the same DAO.

## Project Structure

Adjust names to match your project.

```
headphone-manager/
├── src/main/java/hr/algebra
│   ├── MainApplication.java                  # JavaFX entry point
│   ├── models/                     # Headphone and other entities
│   ├── database/                  # db initialization inside a static block
│   ├── exceptions/                # custom exceptions
│   ├── controller/                # JavaFX controllers
│   ├── service/                   # Business logic, API client
│   ├── repositories/              # DB communication layer 
│   ├── dao/                       # Database access (JDBC)
│   ├── db/                        # HikariCP DataSource setup
│   └── util/                      # Validation, helpers
│   └── xml/                       # XML export 
├── src/main/resources/hr/algebra
│   ├── views/                     # FXML views
│   ├── assets/                    # images and sounds
│   ├── configSettings/            # application configuration
│   ├── sql/                       # initialization script for db structure
├── .env.example
└── README.md
```

## Getting Started

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/nf1rst/Odabrana-Poglavlja-iz-Razvoja-Programske-Potpore-1.git
   ```
2. **Locate directory with pom.xml**

#### ( with Maven)

3. **mvn javafx:run**

#### (without Maven)

3. In IntelliJ open the Meaven pannel: plugins -> javafx -> javafx:run

## Configuration

For the application to run,  create a config.xml file with the following structure:

```text
<?xml version="1.0" encoding="UTF-8"?>

<config>
    <database>
        <url>your_connection_string</url>
        <username>your_username</username>
        <password>your_password</password>
    </database>
</config>
```
Instead of dummy values, use you connection stirng url, username and password for DB connection.

The config.xml file is inside of .gitignore

## Loading Data from the API

The API for loading custom dummy data into the application is DummyJSON. 

If the URL is not available anymore by the time you download this project, you can create a new one

#### Creating DummyJSON API 

Link: https://dummyjson.com/custom-response

An example of dummy data that can be sent into the endpoint is commented inside the HttpUtil method, above the URL.

After pasting the data into the Mock API for custom JSON data, copy the URL and place it in the project instead of the old outdated one

## Author

Student project.

- Name: `Nina Firšt`