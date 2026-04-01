# Architecture

## Overview

hw4 is a single-process Express server that serves an HTML page and a JSON API endpoint. There is no database, no external services, and no build-time frontend compilation.

## Component Diagram

```mermaid
graph LR
    Browser["Browser"]
    Server["Express Server<br/>:3000"]

    Browser -- "GET /" --> Server
    Server -- "HTML Page" --> Browser
    Browser -- "GET /api/greeting" --> Server
    Server -- "JSON Response" --> Browser
```

## Components

### Express Server (src/index.ts)

Single file containing:

- **HTML Route Handler** (`GET /`): Renders an HTML page with inline CSS and JavaScript. The page includes an H1 heading, server timestamp, and a greeting button.
- **API Route Handler** (`GET /api/greeting`): Returns a JSON object with a randomly selected greeting from a hardcoded array.
- **Server Bootstrap**: Starts Express on port 3000.

## Data Flow

### Page Load

1. Browser requests `GET /`
2. Server generates HTML with current server time embedded
3. Server responds with `text/html`
4. Browser renders the page with heading, time, and button

### Greeting Interaction

1. User clicks the greeting button
2. Inline JavaScript calls `fetch('/api/greeting')`
3. Server selects a random greeting from `["hello", "hi", "hey", "greetings", "welcome"]`
4. Server responds with `{"greeting": "<selected>"}` as `application/json`
5. JavaScript updates the DOM to display the greeting
