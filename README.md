# RepoWing

RepoWing connects to GitHub, indexes repositories with PostgreSQL and pgvector, and answers codebase questions with source citations.

## Local development

### Requirements

- Node.js 20.9 or later and npm
- Java 21
- Docker Desktop with Docker Compose
- GitHub OAuth app credentials and a [Groq API key](https://console.groq.com/keys)
- [Ollama](https://ollama.com/download) for local repository embeddings

### Configure the backend

1. Copy `backend/src/main/resources/application.properties.example` to `backend/src/main/resources/application.properties`.
2. Set the GitHub OAuth client ID and secret, token-encryption password, and token-encryption salt in the copied file. Keep this local file out of Git.
3. Configure the GitHub OAuth app callback URL as `http://localhost:8080/login/oauth2/code/github`.
4. Set `GROQ_API_KEY` in the terminal or IDE that launches the backend, or set `spring.ai.openai.chat.api-key` in the ignored local properties file. RepoWing sends chat requests to Groq through Spring AI's OpenAI-compatible client.

If you are upgrading an existing setup, remove `spring.ai.openai.api-key` and any old `spring.ai.vectorstore.pgvector.table-name` and `spring.ai.vectorstore.pgvector.dimensions` overrides from your local `application.properties` so the defaults in `application.yml` apply. Use **Re-index repository** in the chat sidebar for repositories indexed with the previous model. The backend creates `vector_store_nomic` for the new embeddings and preserves the existing vector table.

### Run the services

Start the local PostgreSQL/pgvector database from the repository root:

```powershell
docker compose up -d postgres
```

Start Ollama and download the embedding model once:

```powershell
ollama pull nomic-embed-text
```

The backend expects Ollama at `http://127.0.0.1:11434`. Override `spring.ai.ollama.base-url` in your local backend properties if Ollama listens elsewhere.

In one terminal, start the backend:

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

In another terminal, install and start the frontend:

```powershell
cd client
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The frontend uses `http://localhost:8080` as its default API URL; set `NEXT_PUBLIC_API_BASE_URL` in `client/.env.local` only if you use a different backend URL.

The Compose database listens on port `5433` on the host. Repository indexing runs locally through Ollama. Chat sends the question and retrieved code excerpts to Groq.
