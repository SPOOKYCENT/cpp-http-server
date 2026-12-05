# C++ HTTP Server

A lightweight HTTP server built from scratch in **C++17** using Linux/POSIX TCP sockets. The project explores the fundamentals of HTTP communication, socket programming, request/response handling, routing, and concurrent client processing.

The server supports HTTP request parsing, method-based route dispatching, file operations, persistent connections, and Gzip response compression using Zlib.

## Features

- **TCP Socket Programming:** Creates a TCP server using the POSIX socket API.
- **Multithreaded Client Handling:** Handles incoming client connections using a separate thread for each client.
- **HTTP Request Parsing:** Parses HTTP request methods, paths, versions, headers, and request bodies.
- **HTTP Response Generation:** Constructs HTTP responses with status codes, headers, and response bodies.
- **Routing System:** Supports route registration and dispatches requests based on URL prefixes.
- **HTTP Methods:** Implements GET, POST, PUT, PATCH, and DELETE dispatching through the routing interface.
- **File Operations:** Supports reading files through GET requests and uploading file contents through POST requests.
- **Gzip Compression:** Compresses HTTP response bodies when clients advertise Gzip support.
- **Persistent Connections:** Supports HTTP keep-alive connections and explicit connection closure.

## Architecture

The server is organized around a request-processing pipeline.

```text
             HTTP CLIENT
                  |
                  v
             TCP SOCKET
                  |
                  v
             HTTP SERVER
                  |
                  v
          Client Connection
                  |
                  v
          Dedicated Thread
                  |
                  v
          HTTP Request Parser
                  |
                  v
                Router
                  |
          +-------+-------+
          |       |       |
          v       v       v
        Hello   Echo    File
         View   View    View
          |       |       |
          +-------+-------+
                  |
                  v
           HTTP Response
                  |
                  v
          Gzip Compression
             (Optional)
                  |
                  v
          Response to Client
```

## Routing and Endpoints

The current router registers the following routes:

| Endpoint | Method | Description |
|---|---|---|
| `/hello` | GET | Returns a simple greeting |
| `/echo/{message}` | GET | Returns the requested path content |
| `/echo/` | POST | Returns the submitted request body |
| `/file/{filename}` | GET | Reads and returns a file from the public directory |
| `/file/{filename}` | POST | Writes the request body to a file |

Unsupported HTTP methods return `405 Method Not Allowed`, while unmatched routes return `404 Not Found`.

## HTTP Communication

The server processes HTTP requests and generates corresponding HTTP responses.

### Request Processing

The request parser extracts:

- HTTP method
- Request path
- HTTP version
- Request headers
- Request body using the Content-Length header

### Response Generation

The response component provides:

- HTTP status codes and status messages
- Response headers
- Response body
- Content-Length calculation
- HTTP response serialization

## Gzip Compression

The server integrates **Zlib** to support Gzip response compression.

When a client includes `gzip` in its `Accept-Encoding` header, the router compresses the response body and adds the appropriate `Content-Encoding: gzip` header.

## Project Structure

```text
cpp-http-server/
│
├── public/                 # Files served or uploaded by the server
│
├── src/
│   ├── main.cpp            # Application entry point
│   ├── server.cpp          # TCP server and client handling
│   │
│   ├── core/
│   │   ├── request.cpp     # HTTP request parsing
│   │   ├── response.cpp    # HTTP response construction
│   │   ├── routes.cpp      # Route registration
│   │   ├── router.cpp      # Request dispatching
│   │   └── compression.cpp # Gzip compression
│   │
│   └── views/
│       └── views.cpp       # Route handlers
│
├── build/                  # Build directory
├── CMakeLists.txt
└── README.md
```

## Tech Stack

- **Language:** C++17
- **Networking:** TCP, POSIX Socket API
- **Concurrency:** C++ Threads
- **Compression:** Zlib
- **Build System:** CMake
- **Operating System:** Linux

## Getting Started

### Prerequisites

- Linux environment
- GCC/G++ with C++17 support
- CMake 3.10 or later
- Zlib development libraries

On Ubuntu/Debian:

```bash
sudo apt update
sudo apt install build-essential cmake zlib1g-dev
```

### Clone the Repository

```bash
git clone https://github.com/SPOOKYCENT/cpp-http-server.git
cd cpp-http-server
```

### Build

```bash
mkdir -p build
cd build
cmake ..
cmake --build .
```

### Run

```bash
./http_server
```

The server starts listening on port **8080**.

## Testing the Endpoints

Use `curl` to interact with the server.

### GET Request

```bash
curl http://localhost:8080/hello
```

Expected response:

```text
Hello!
```

### GET Echo

```bash
curl http://localhost:8080/echo/HelloWorld
```

### POST Echo

```bash
curl -X POST http://localhost:8080/echo/ \
     -d "Hello from client"
```

### GET File

```bash
curl http://localhost:8080/file/example.txt
```

### POST File

```bash
curl -X POST http://localhost:8080/file/example.txt \
     -d "Hello from HTTP server"
```

### Test Gzip Compression

```bash
curl -H "Accept-Encoding: gzip" \
     --compressed \
     http://localhost:8080/hello
```

## Future Improvements

- Improved HTTP parsing and validation.
- Support for chunked transfer encoding.
- More robust request-body handling.
- Thread pool for managing client connections.
- Better connection lifecycle and timeout management.
- Additional HTTP methods and status codes.
- Improved file upload validation and path security.
- HTTPS support using TLS.

---

*C++ HTTP Server is an educational systems programming project focused on understanding HTTP internals, TCP socket programming, concurrent connection handling, and server-side request processing.*
