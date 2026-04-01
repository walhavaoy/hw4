# Requirements

## Requirements Table

| ID     | Type           | Priority | Description                                                                 |
|--------|----------------|----------|-----------------------------------------------------------------------------|
| REQ-01 | Functional     | Must     | Server renders an HTML page at GET / with a "Hello World" heading           |
| REQ-02 | Functional     | Must     | HTML page displays the current server time at page load                     |
| REQ-03 | Functional     | Must     | HTML page contains a button to fetch a random greeting                      |
| REQ-04 | Functional     | Must     | GET /api/greeting returns a JSON object with a random greeting string       |
| REQ-05 | Functional     | Must     | Greeting is randomly selected from: hello, hi, hey, greetings, welcome     |
| REQ-06 | Non-functional | Must     | UI uses a dark theme with a warm/friendly color palette                     |
| REQ-07 | Non-functional | Must     | UI is mobile responsive                                                    |
| REQ-08 | Non-functional | Must     | Application is implemented as a single TypeScript file (src/index.ts)       |
| REQ-09 | Non-functional | Must     | Server listens on port 3000                                                |
| REQ-10 | Non-functional | Must     | Interactive elements have data-testid attributes for testability            |

## Assumptions

- Server time is rendered once at page load and does not auto-refresh
- No authentication or authorization is required
- No persistent storage or database is needed
- The greeting array is hardcoded; no external configuration
- The application runs as a single Node.js process
- No test framework is specified in the initial scope
