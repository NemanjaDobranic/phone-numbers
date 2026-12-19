# Phone Numbers

A small REST service that autocompletes phone numbers, written in **plain Java** with the JDK's built-in HTTP server. No framework.

Given the start of a phone number, it returns up to 10 matching entries from a CSV dataset, most specific match first.

## How it works

- The query may be in any format: digits only, or separated by `-` or spaces. Everything except digits is ignored when matching.
- A number matches when its digits start with the digits of the query.
- Results are ordered by relevance. Shorter numbers come first, and numbers that start with the query exactly as it was typed are moved to the top.
- Phone numbers are returned exactly as they appear in the dataset.
- The dataset is loaded into memory once. Requests are served from a cached thread pool, so many clients can call the endpoint at the same time.

## API

### `GET /api/v1/phone-numbers/autocomplete?query={number}`

Example request:

```
GET /api/v1/phone-numbers/autocomplete?query=00392750
```

Example response, `200 OK`:

```json
{
  "content": [
    { "name": "John Doe", "phoneNumber": "00392-750" },
    { "name": "John Wayne", "phoneNumber": "00392-7501" },
    { "name": "Bruce Wayne", "phoneNumber": "00392-750 14" },
    { "name": "Lil' John", "phoneNumber": "00392-750 14 19" },
    { "name": "John Little", "phoneNumber": "00392-750 14 41" },
    { "name": "Jane Doe", "phoneNumber": "00392-750 14 69 4" }
  ]
}
```

| Status | When |
|---|---|
| `200 OK` | Matches found, or an empty list |
| `400 Bad Request` | The `query` parameter is missing |
| `404 Not Found` | Unknown path |
| `405 Method Not Allowed` | Any method other than `GET` |

## Tech stack

- Java, `com.sun.net.httpserver.HttpServer`
- Gson for JSON
- CSV dataset (`PhoneNumbers/phone_numbers.csv`)

## Project structure

```
PhoneNumbers/src/
├── main/    Server (HTTP handler) and ServerUtility (query parsing, response body)
├── phone/   Phone, PhoneBook (matching and ordering), PhoneCsv (dataset file)
└── misc/    Download (fetches the dataset)
```

## Getting started

The repository is an Eclipse project.

```bash
git clone https://github.com/NemanjaDobranic/phone-numbers.git
```

1. Import the `PhoneNumbers` folder into Eclipse as an existing project. Gson is included in `lib/`.
2. Run `main.Server`.

The console prints `Server is up and running on port 8000`. Try it:

```bash
curl "http://localhost:8000/api/v1/phone-numbers/autocomplete?query=00392750"
```
