# UI Specification

## Page Inventory

| Page     | Route | Description                          |
|----------|-------|--------------------------------------|
| Homepage | `/`   | Main page with greeting interaction  |

## Component Hierarchy

```
Homepage (/)
  +-- H1 Heading ("Hello World")
  +-- Server Time Display
  +-- Greeting Button
  +-- Greeting Result Display
```

## Component Details

### H1 Heading
- Text: "Hello World"
- `data-testid="heading"`

### Server Time Display
- Shows the server time at page load
- Format: human-readable date/time string
- Static (does not auto-refresh)
- `data-testid="time-display"`

### Greeting Button
- Label: contextually appropriate (e.g., "Get Greeting")
- On click: fetches `GET /api/greeting` and displays result
- `data-testid="greeting-button"`

### Greeting Result Display
- Initially empty or hidden
- Populated with the greeting text after button click
- `data-testid="greeting-result"`

## Interaction Flow

1. Page loads with heading and server time displayed
2. User clicks the greeting button
3. JavaScript sends `fetch('/api/greeting')`
4. Response JSON is parsed
5. Greeting text is displayed in the result area

## Design Requirements

- **Theme**: Dark background with warm/friendly color palette
- **Responsiveness**: Mobile responsive layout
- **Accessibility**: Interactive elements are keyboard accessible
- **No framework**: Vanilla JavaScript, no React/Vue/Angular
