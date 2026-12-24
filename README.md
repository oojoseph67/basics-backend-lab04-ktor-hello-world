# Laboratory Work 4 — Ktor Hello World REST API

A Ktor 2.3.7 REST API with JSON content negotiation and automated tests.

## Endpoints
| Method | Path | Description |
|---|---|---|
| GET | `/` | `Hello, Ktor!` |
| GET | `/health` | `{"status":"UP"}` |
| GET | `/api/messages` | list all messages |
| GET | `/api/messages/{id}` | get one message |
| POST | `/api/messages` | create a message (`{"text":"...","author":"..."}`) |

## Run
```bash
./gradlew run
```
## Tests
```bash
./gradlew test
```
`ApplicationTest` contains `testRoot` and `testHealth`.

`screenshots/` contains curl sessions and test results; see `notes.txt` for details.
