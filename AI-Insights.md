# AI Insights (Ollama Integration)

## Architecture

```
Collectors ──→ NetworkSnapshot::build() ──→ InsightsCollector.submit_snapshot()
                                                       │
                                          background thread (analysis_loop)
                                                       │
                                              ┌────────▼────────┐
                                              │ POST /api/chat  │
                                              │ localhost:11434  │
                                              └────────┬────────┘
                                                       │
                                              Insight { timestamp, text }
                                                       │
                                              Arc<Mutex<Vec<Insight>>>
                                                       │
                                              UI renders scrollable list
```

## NetworkSnapshot

Built from the last 500 packets + current connection/health data:
- Protocol distribution
- Top 10 destination IPs by packet count
- Up to 20 unique DNS query domains
- Up to 50 DNS resolution mappings (IP → hostname)
- Up to 10 error/warning-severity expert info messages
- Connection counts (established vs. other)
- Gateway/DNS RTT and loss
- Current bandwidth rates

## Ollama API

- **Endpoint:** `POST http://localhost:11434/api/chat`
- **Model:** `llama3.2` (configurable)
- **System prompt:** Network security and performance analyst persona
- **Settings:** temperature 0.3, max tokens 512, streaming disabled
- **Timeout:** 30 seconds
- **HTTP client:** `ureq` v2

## Analysis Schedule

- **Auto:** Every 15 seconds (only when packets are available)
- **On-demand:** `a` key from any tab
- **Throttle:** Won't re-analyze if last analysis was < 15 seconds ago

## Output Format

Emoji-prefixed bullet points:
- 🔴 Critical
- 🟡 Warning
- 🟢 Healthy
- 🔵 Info

## Status States

| Status | UI Display |
|--------|------------|
| `Idle` | "Waiting for data..." |
| `Analyzing` | Spinner animation |
| `Available` | Scrollable insight list |
| `Error(msg)` | Error message display |
| `OllamaUnavailable` | Setup instructions (install Ollama, pull model) |

## Setup

```bash
# Install Ollama
curl -fsSL https://ollama.com/install.sh | sh

# Start server
ollama serve

# Pull model
ollama pull llama3.2

# Run NetWatch
sudo netwatch
# Switch to tab 8 (Insights)
```
