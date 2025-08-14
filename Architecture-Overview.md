# Architecture Overview

This project is a minimal Node.js application designed to demonstrate a basic HTTP server. Below is an overview of its architecture:

## Components

### 1. **HTTP Server**
The core of the application is an HTTP server created using Node.js' built-in `http` module. It listens on port 3000 and responds with a simple `Hello, World!` message.

#### Code Snippet:
```javascript
const http = require('http');

const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain');
  res.end('Hello, World!\n');
});

const PORT = 3000;
server.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}/`);
});
```

### 2. **CodeQL Workflow**
The repository includes a CodeQL workflow for security analysis. This ensures that the code is scanned for vulnerabilities and adheres to best practices.

## Design Philosophy
The project is intentionally simple, focusing on:
- **Ease of Use:** Minimal setup required to get started.
- **Clarity:** Straightforward code structure for learning purposes.
- **Security:** Integration with GitHub's CodeQL for automated security checks.