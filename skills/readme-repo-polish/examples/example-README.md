<a id="readme-top"></a>

<div align="center">

# Bokhyllan

**Ett litet REST-API för att hålla koll på böcker du läst och vill läsa**

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white)

[Kom igång](#kom-igång) · [Endpoints](#endpoints) · [Arkitektur](#arkitektur)

</div>

Bokhyllan är ett eget hobbyprojekt. Du lägger till böcker, sätter betyg och ser vad som står på tur. Det här är ett påhittat exempel som visar hur skillens mall ser ut i praktiken.

<details><summary><b>Innehåll</b></summary>

- [Teknik](#teknik)
- [Kom igång](#kom-igång)
- [Datamodell](#datamodell)
- [Endpoints](#endpoints)
- [Arkitektur](#arkitektur)

</details>

## Teknik

| Del | Val |
|---|---|
| Språk | Java 21 |
| Ramverk | Spring Boot 3.5 |
| Databas | PostgreSQL 17 |
| Tester | JUnit 5, Testcontainers |

<p align="right"><a href="#readme-top">Till toppen ↑</a></p>

## Kom igång

```bash
git clone https://github.com/<user>/bokhyllan.git
cd bokhyllan
docker compose up -d
./mvnw spring-boot:run
```

> [!TIP]
> `docker compose up -d` startar databasen åt dig, så du behöver inte installera PostgreSQL själv.

> [!CAUTION]
> `docker compose down -v` raderar databasen och all data i den.

<p align="right"><a href="#readme-top">Till toppen ↑</a></p>

## Datamodell

```mermaid
erDiagram
    AUTHOR ||--o{ BOOK : skriver
    BOOK ||--o{ REVIEW : har
```

<details><summary><b>Alla fält</b></summary>

```mermaid
erDiagram
    AUTHOR { long id string name }
    BOOK { long id string title int year long authorId }
    REVIEW { long id int rating string comment long bookId }
    AUTHOR ||--o{ BOOK : skriver
    BOOK ||--o{ REVIEW : har
```

</details>

<p align="right"><a href="#readme-top">Till toppen ↑</a></p>

## Endpoints

| Metod | Route | Beskrivning |
|---|---|---|
| GET | `/api/books` | Alla böcker, med paginering |
| GET | `/api/books/{id}` | En bok |
| POST | `/api/books` | Lägg till en bok |

<details><summary><b>Lägg till en bok</b> <code>POST /api/books</code></summary>

```json
{ "title": "Dune", "year": 1965, "authorId": 1 }
```

</details>

<p align="right"><a href="#readme-top">Till toppen ↑</a></p>

## Arkitektur

```mermaid
sequenceDiagram
    autonumber
    participant C as Klient
    participant BC as BookController
    participant BS as BookService
    participant R as BookRepository
    C->>BC: GET /api/books/{id}
    BC->>BS: findById(id)
    BS->>R: findById(id)
    alt Boken finns
        rect rgba(46, 160, 67, 0.2)
        R-->>BS: Optional<Book>
        BS-->>BC: BookDto
        BC-->>C: 200 OK
        end
    else Boken saknas
        rect rgba(219, 109, 40, 0.2)
        R-->>BS: Optional.empty()
        BS--)BC: BookNotFoundException
        Note over BC: Fångas av GlobalExceptionHandler
        BC-->>C: 404 Not Found
        end
    end
```

| Symbol | Betyder |
|---|---|
| Heldragen pil | Anrop |
| Streckad pil | Svar |
| Öppen spets | Exception |
| Grön / orange | 2xx / 4xx |
| `alt` | Som if/else, bara en av rutorna händer |

<p align="right"><a href="#readme-top">Till toppen ↑</a></p>
