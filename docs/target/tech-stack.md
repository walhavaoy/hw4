# Tech Stack

## Runtime

| Component   | Technology       | Version    |
|-------------|-----------------|------------|
| Runtime     | Node.js         | >= 18      |
| Framework   | Express         | ^4.18      |
| Language    | TypeScript      | ^5.3       |
| Build       | tsc             | (bundled)  |
| Dev runner  | tsx             | ^4.7       |

## Dependencies

### Production

| Package  | Version  | Purpose                    |
|----------|----------|----------------------------|
| express  | ^4.18.0  | HTTP server framework      |

### Development

| Package         | Version     | Purpose                       |
|-----------------|-------------|-------------------------------|
| typescript      | ^5.3.0      | TypeScript compiler           |
| @types/express  | ^4.17.21    | Express type definitions      |
| @types/node     | ^20.11.0    | Node.js type definitions      |
| tsx             | ^4.7.0      | TypeScript execution for dev  |

## What Is Not Used

- **Database**: No database or ORM
- **Frontend framework**: No React, Vue, Angular, or similar
- **Test framework**: Not specified in initial scope
- **Bundler**: No webpack, esbuild, or Vite (server-side only)
- **CSS preprocessor**: Inline CSS only
- **Environment variables**: No dotenv or config library
