# Data Model

## Overview

hw4 uses no database. All data is in-memory and stateless.

## Entities

### Greeting

An array of string literals representing possible greeting messages.

**Type**: `string[]`

**Values**: `["hello", "hi", "hey", "greetings", "welcome"]`

**Selection**: Random selection using `Math.random()` at request time.

## Entity Diagram

```mermaid
erDiagram
    GREETING {
        string value "One of: hello, hi, hey, greetings, welcome"
    }

    API_RESPONSE {
        string greeting "Randomly selected greeting"
    }

    GREETING ||--|| API_RESPONSE : "random selection"
```

## Data Flow

```mermaid
flowchart LR
    A["Greeting Array<br/>(in-memory)"] --> B["Math.random()<br/>selection"]
    B --> C["API Response<br/>{greeting: string}"]
```

## Notes

- Server time is computed at request time using `new Date()`, not stored
- No session state or cookies are used
- Each request to `/api/greeting` is independent and stateless
