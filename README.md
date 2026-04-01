# Open WebUI + Ollama (LAN setup)

Mục tiêu:
- Chạy Ollama trong Docker
- Chạy Open WebUI để quản lý model
- Cho phép máy khác trong mạng LAN truy cập Open WebUI
- Có thể dùng Claude Code trên máy cá nhân để gọi qua Open WebUI API

---

## 1. Yêu cầu

- Docker
- Docker Compose
- NVIDIA Container Toolkit nếu muốn dùng GPU
- Firewall cho phép cổng:
  - 3000/tcp cho Open WebUI
  - 11434/tcp cho Ollama nếu muốn expose trực tiếp

---

## 2. Cấu trúc project

```bash
project/
├─ docker-compose.yml
├─ README.md
└─ config/
   └─ ollama_config.yaml