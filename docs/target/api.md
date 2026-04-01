# API Specification

## Endpoints

### GET /

Serves the main HTML page.

- **Content-Type**: `text/html`
- **Authentication**: None
- **Parameters**: None

**Response**: HTML document containing:
- H1 heading: "Hello World"
- Server time display (rendered at request time)
- Greeting button
- Greeting result display area
- Inline CSS (dark theme, warm palette)
- Inline JavaScript (fetch logic for greeting button)

### GET /api/greeting

Returns a random greeting as JSON.

- **Content-Type**: `application/json`
- **Authentication**: None
- **Parameters**: None

**Response Schema**:

```json
{
  "greeting": "string"
}
```

**Response Example**:

```json
{
  "greeting": "hello"
}
```

**Possible greeting values**: `"hello"`, `"hi"`, `"hey"`, `"greetings"`, `"welcome"`

**Status Codes**:

| Code | Description          |
|------|----------------------|
| 200  | Success              |
