# AI Chat Application

A full-stack AI-powered chat application that provides real-time streaming responses using Spring Boot, React, and Ollama with the Llama3 model.

## Features

- Real-time streaming AI responses
- Clean and modern chat interface
- Message history with user/AI distinction
- Loading states and visual feedback
- Keyboard shortcuts (Enter to send)
- Responsive design

## Architecture

```mermaid
graph LR
    User[User] -->|Interacts| React[React Frontend<br/>Port 3000]
    React -->|HTTP Streaming<br/>GET /stream| Spring[Spring Boot API<br/>Port 8080]
    Spring -->|Spring AI Client| Ollama[Ollama Server<br/>Port 11434]
    Ollama -->|Llama3 Model| Spring
    Spring -->|Streaming Response| React
    React -->|Display| User
```

The application consists of three main components:

1. **Frontend (React)**: User interface that handles chat interactions and displays streaming responses
2. **Backend (Spring Boot)**: REST API that processes requests and communicates with the AI model
3. **Ollama**: Local AI server running the Llama3 language model

## Technology Stack

### Backend
- **Spring Boot** 4.0.2
- **Spring AI** 2.0.0-M2 (Ollama integration)
- **Java** 17
- **Maven** for dependency management

### Frontend
- **React** 19.2.4
- **React Scripts** 5.0.1
- **Fetch API** with streaming support

### AI Model
- **Ollama** server
- **Llama3** language model

## Prerequisites

Before running this application, ensure you have the following installed:

- **Node.js** (v14 or higher) and **npm**
- **Java** 17 or higher
- **Maven** 3.6+
- **Ollama** - [Download and install from ollama.ai](https://ollama.ai)

### Ollama Setup

1. Install Ollama from [ollama.ai](https://ollama.ai)
2. Pull the Llama3 model:
   ```bash
   ollama pull llama3
   ```
3. Verify Ollama is running:
   ```bash
   ollama list
   ```

## Project Structure

```
Udemy-Personal/
├── README.md                          # This file
├── spring-ai-backend/                 # Backend application
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── sample/dev/
│   │   │   │       ├── DevApplication.java           # Main Spring Boot application
│   │   │   │       └── controller/
│   │   │   │           └── ChatController.java       # REST API controller
│   │   │   └── resources/
│   │   │       └── application.properties            # Configuration file
│   │   └── test/
│   ├── pom.xml                        # Maven dependencies
│   └── mvnw                          # Maven wrapper
└── ai-chat-frontend/                  # Frontend application
    ├── src/
    │   ├── App.js                    # Main React component
    │   ├── App.css                   # Styling
    │   └── index.js                  # React entry point
    ├── package.json                  # NPM dependencies
    └── public/                       # Static assets
```

## Installation & Setup

### 1. Backend Setup (Spring Boot)

Navigate to the backend directory:

```bash
cd spring-ai-backend
```

The backend uses Maven for dependency management. The key dependencies are configured in `pom.xml`:
- Spring Boot Web MVC
- Spring AI with Ollama integration

**Configuration** (`application.properties`):
- Application name: `dev`
- Ollama base URL: `http://localhost:11434`
- Chat model: `llama3`

Build and run the backend:

```bash
# Using Maven wrapper (recommended)
./mvnw clean install
./mvnw spring-boot:run

# Or using Maven directly
mvn clean install
mvn spring-boot:run
```

The backend will start on **http://localhost:8080**

### 2. Frontend Setup (React)

Navigate to the frontend directory:

```bash
cd ai-chat-frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm start
```

The frontend will start on **http://localhost:3000** and automatically open in your browser.

## Running the Complete Application

Follow these steps in order:

1. **Start Ollama** (if not already running):
   ```bash
   # Ollama typically runs as a background service
   # Verify it's running:
   ollama list
   ```

2. **Start the Backend**:
   ```bash
   cd spring-ai-backend
   ./mvnw spring-boot:run
   ```
   Wait for the message: `Started DevApplication`

3. **Start the Frontend**:
   ```bash
   cd ai-chat-frontend
   npm start
   ```
   The application will open at http://localhost:3000

4. **Start Chatting**:
   - Type a message in the input field
   - Press Enter or click Send
   - Watch the AI response stream in real-time!

## API Documentation

### Endpoint: Stream Chat

**URL**: `GET /stream`

**Parameters**:
- `message` (required): The user's message/question

**Example Request**:
```
GET http://localhost:8080/stream?message=Hello%20AI
```

**Response**:
- Content-Type: `text/event-stream` (streaming)
- Body: Streamed text chunks from the AI model

**CORS Configuration**:
- Allowed origin: `http://localhost:3000`
- Configured in `ChatController.java` with `@CrossOrigin` annotation

### Implementation Details

The `ChatController` uses Spring AI's `ChatClient` to:
1. Accept user prompts via the `/stream` endpoint
2. Stream responses from Ollama using Reactor's `Flux<String>`
3. Return chunks of text as they're generated

```java
@GetMapping("stream")
public Flux<String> streamChat(@RequestParam String message) {
    return chatClient.prompt()
            .user(message)
            .stream()
            .content();
}
```

### Frontend Streaming

The React frontend uses the Fetch API with `ReadableStream` to:
1. Send requests to the backend
2. Read response chunks as they arrive
3. Update the UI in real-time

Key implementation in `App.js`:
- Uses `response.body.getReader()` for streaming
- Decodes chunks with `TextDecoder`
- Updates message state incrementally for smooth display

## Configuration

### Backend Configuration

**File**: `spring-ai-backend/src/main/resources/application.properties`

```properties
spring.application.name=dev

# Ollama Configuration
spring.ai.ollama.base-url=http://localhost:11434
spring.ai.ollama.chat.model=llama3
```

**Customization Options**:
- Change `base-url` if Ollama runs on a different host/port
- Change `model` to use different Ollama models (e.g., `llama2`, `mistral`)

### Frontend Configuration

The frontend is configured to connect to the backend at `http://localhost:8080`.

To change the backend URL, modify line 23 in `App.js`:
```javascript
const response = await fetch(`http://localhost:8080/stream?message=${encodeURIComponent(prompt)}`);
```

### Port Configuration

- **Frontend**: Port 3000 (default Create React App port)
- **Backend**: Port 8080 (default Spring Boot port)
- **Ollama**: Port 11434 (default Ollama port)

To change the Spring Boot port, add to `application.properties`:
```properties
server.port=8080
```

## Features Explained

### Real-time Streaming
The application streams AI responses token-by-token, providing a natural conversational experience similar to ChatGPT.

### Message History
All user and AI messages are preserved in the session, displayed with distinct styling:
- User messages: Right-aligned with blue background
- AI messages: Left-aligned with white background

### Loading States
- "AI is thinking..." indicator while waiting for responses
- Disabled send button during processing
- Visual feedback for better UX

### User Experience
- Clean, modern interface with rounded corners and proper spacing
- Scrollable message area (400px height)
- Responsive input area with flex layout
- Keyboard support (Enter key to send)

## Troubleshooting

### Issue: Backend fails to start

**Error**: `Connection refused to localhost:11434`

**Solution**: 
- Ensure Ollama is installed and running
- Check Ollama status: `ollama list`
- Verify Ollama is accessible: `curl http://localhost:11434`

### Issue: Frontend can't connect to backend

**Error**: CORS or network errors in browser console

**Solution**:
- Verify backend is running on port 8080
- Check backend logs for startup errors
- Ensure CORS is properly configured in `ChatController.java`

### Issue: Ollama model not found

**Error**: `Model llama3 not found`

**Solution**:
- Pull the model: `ollama pull llama3`
- Verify model is available: `ollama list`
- Check spelling in `application.properties`

### Issue: Slow responses

**Possible Causes**:
- First request is always slower (model loading)
- System resources (Ollama needs adequate RAM/CPU)
- Model size (Llama3 is a large model)

**Solutions**:
- Wait for the first response (model initialization)
- Close other resource-intensive applications
- Consider using a smaller model like `llama2:7b`

### Issue: Port already in use

**Error**: `Port 8080 already in use` or `Port 3000 already in use`

**Solution**:
- Stop other applications using these ports
- Change the port in configuration
- For React: `PORT=3001 npm start`
- For Spring Boot: Add `server.port=8081` to `application.properties`

## Development

### Running Tests

**Backend**:
```bash
cd spring-ai-backend
./mvnw test
```

**Frontend**:
```bash
cd ai-chat-frontend
npm test
```

### Building for Production

**Backend**:
```bash
cd spring-ai-backend
./mvnw clean package
java -jar target/dev-0.0.1-SNAPSHOT.jar
```

**Frontend**:
```bash
cd ai-chat-frontend
npm run build
# Serve the build folder with a static server
```

## Future Enhancements

- [ ] User authentication and session management
- [ ] Message persistence (database integration)
- [ ] Multiple conversation threads
- [ ] Model selection UI
- [ ] Response regeneration
- [ ] Message editing and deletion
- [ ] Dark mode support
- [ ] Markdown rendering in responses
- [ ] Code syntax highlighting
- [ ] File upload support

## License

This is a demo project for educational purposes.

## Acknowledgments

- [Spring AI](https://docs.spring.io/spring-ai/reference/) - Spring AI framework
- [Ollama](https://ollama.ai) - Local AI model hosting
- [React](https://react.dev) - Frontend framework
- [Meta Llama](https://llama.meta.com/) - Llama3 language model
