# Open WebUI + Ollama (LAN setup)

This project provides a complete local LLM (Large Language Model) stack using Docker containers, allowing you to run and manage LLM models locally while enabling access from other devices on your local network.

## Purpose

This setup enables you to:
- Run Ollama in Docker for local LLM inference
- Manage and interact with models through Open WebUI
- Allow other devices on your LAN to access the Open WebUI interface
- Use Claude Code to call the Open WebUI API for local LLM operations

## Architecture

The setup consists of three main components:
1. **Ollama**: The LLM inference engine that runs models locally
2. **Open WebUI**: A web interface for managing and interacting with LLM models
3. **Model Initialization**: Automated model pulling from configuration

## Prerequisites

- Docker
- Docker Compose
- NVIDIA Container Toolkit (if you want to use GPU acceleration)
- Firewall configured to allow:
  - Port 3000/tcp for Open WebUI
  - Port 11434/tcp for Ollama (if direct access is needed)

## Project Structure

```bash
project/
├─ docker-compose.yml     # Main Docker Compose configuration
├─ README.md              # This file
└─ config/
   └─ ollama_config.yaml  # Model configuration and settings
```

## Services

### Ollama Service
- **Image**: `ollama/ollama:latest`
- **Container Name**: `ollama`
- **Port Mapping**: 
  - `11435:11434` (mapped to avoid direct LAN exposure)
- **GPU Support**: Enabled via NVIDIA Container Toolkit
- **Environment Variables**:
  - `OLLAMA_HOST`: 0.0.0.0:11434
  - `OLLAMA_NUM_PARALLEL`: 1 (single request at a time, optimized for 32B models)
  - `OLLAMA_MAX_LOADED_MODELS`: 1 (only one model loaded into VRAM at a time)
  - `OLLAMA_ORIGINS`: "*" (allows all origins)
  - `CUDA_VISIBLE_DEVICES`: "0" (uses first GPU)

### Open WebUI Service
- **Image**: `ghcr.io/open-webui/open-webui:main`
- **Container Name**: `open-webui`
- **Port Mapping**: `3000:8080` (exposes Open WebUI on port 3000)
- **Dependencies**: Depends on the `ollama` service
- **Environment Variables**:
  - `OLLAMA_BASE_URL`: http://ollama:11434 (points to the ollama service)
  - `WEBUI_AUTH`: "True" (enables authentication)
  - `WEBUI_NAME`: "Local LLM Stack"

### Ollama Init Service
- **Image**: `alpine:3.20`
- **Purpose**: Automatically pulls specified models when Ollama is ready
- **Model Pulling**: Reads models from `config/ollama_config.yaml`
- **Wait Logic**: Waits for Ollama to be ready before pulling models

## Configuration

### ollama_config.yaml
This file contains the configuration for the LLM stack:
- **Models**: 
  - `qwen2.5-coder:32b` (main model, ~20GB VRAM Q4)
  - `qwen2.5-coder:7b` (fallback for smaller tasks, ~5GB VRAM)
- **Network Settings**: 
  - Exposes Open WebUI to LAN
  - Exposes Ollama to LAN (with port mapping)
- **Notes**: 
  - Recommended to use Open WebUI API as the external entrypoint
  - Direct Ollama LAN access requires firewall configuration

## Usage

1. **Start the stack**:
   ```bash
   docker-compose up -d
   ```

2. **Access Open WebUI**:
   - Open your browser and navigate to `http://localhost:3000`
   - Default authentication is enabled (credentials will be shown in logs)

3. **Access Ollama API**:
   - The Ollama API is available at `http://localhost:11435`
   - For direct Ollama access, ensure port 11434 is open in your firewall

## Network Configuration

The setup uses a custom Docker network (`llm_net`) for service communication:
- Ollama and Open WebUI communicate internally through this network
- Open WebUI is exposed to the host network on port 3000
- Ollama is mapped to port 11435 (not 11434) to avoid direct LAN exposure

## Security Considerations

- Authentication is enabled for Open WebUI (WEBUI_AUTH=True)
- Ollama API is not directly exposed to LAN by default
- For production use, consider additional security measures
- Model data is stored in Docker volumes

## Troubleshooting

### Common Issues
1. **GPU Not Detected**: Ensure NVIDIA Container Toolkit is properly installed
2. **Port Conflicts**: Check if ports 3000 or 11435 are already in use
3. **Model Pulling Failures**: Check network connectivity to Docker Hub

### Logs
To view service logs:
```bash
docker-compose logs -f
```

## Development

This setup is designed to be easily extensible:
- Add new models by updating `config/ollama_config.yaml`
- Modify service configurations in `docker-compose.yaml`
- Customize Open WebUI settings through environment variables

## License

This project is available under the MIT License.