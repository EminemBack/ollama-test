```
How to run tha Llama3.1-8b in Ollama 
```

# Start the container
docker-compose up -d

# Pull Llama 3.1 8B model (this will take a few minutes - ~4.7GB download)
docker-compose exec ollama ollama pull llama3.1:8b

# Test it with a simple query
docker-compose exec ollama ollama run llama3.1:8b "Explain photosynthesis in one sentence"

# Or start an interactive chat session
docker-compose exec ollama ollama run llama3.1:8b