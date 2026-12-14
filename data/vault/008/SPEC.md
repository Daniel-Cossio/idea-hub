---
  id: 008
  slug: 008-investigacion-t3-code-chat-stack
  title: Investigar qué es T3 (T3 Code / T3 Chat / T3 Stack)
  status: refining
  priority: medium
  tags:
    - t3
    - t3-code
    - ai-agents
    - opencode
    - web-stack
  target_stack:
    - T3 Code (MIT)
    - OpenCode / Claude Code / Codex
    - Next.js / tRPC (T3 Stack)
  repo_path: 
  app_url: https://t3code.org
  created_at: 2026-11-13T16:10:27.801824+00:00
  updated_at: 2026-12-13T03:44:00+00:00
  telegram_root_msg_id: 15
---

Investigar que es t3

---

## 🔍 Evaluación Técnica Profunda: T3 Code (`pingdotgg/t3code`) (2026-12-12)

### 1. Qué es y cómo funciona
- **Control Plane Universal Open-Source (MIT)** creado por Ping Labs / Theo Browne (`t3.gg`).
- **Modelo Host–Cliente:**
  - **Host Server (`apps/server`):** Corre en tu servidor/VPS Linux donde viven los repositorios y los CLIs. Gestiona los procesos de agentes, sesiones de terminal, una base SQLite con *event sourcing* (`EventSink`) y **Git worktrees aislados** por cada hilo.
  - **Clientes:** App de escritorio (Electron), **Web** (local o `app.t3.codes`) y **apps móviles nativas (iOS / Android)**. Todos se sincronizan en tiempo real vía RPC/WebSockets (por red local, **Tailscale** o su relay **T3 Connect**).
- **Integración con OpenCode (ACP):** Soporta nativamente el **Agent Client Protocol (ACP v1/v2)** y permite conectar **OpenCode**, Claude Code, Codex, Cursor, Antigravity, Pi, etc., bajo modelo **BYO-Agent / BYO-Key** ($0 de costo extra).

### 2. Qué valor real te aportaría (en Oracle Cloud + Tailscale + Android)
- **Supervisión móvil real sin depender de Termux/SSH:** Puedes lanzar tareas de `opencode`, ver el progreso en tiempo real, revisar **diffs inline**, aprobar ediciones y hacer commits/PRs desde Android o navegador.
- **Paralelismo limpio:** Cada hilo abre su propio **Git worktree**, evitando que dos agentes se pisen archivos en el mismo repo.
- **Compatible con Jarvis / Tier 2 (`oc-jarvis` / `oc-tier2`):** Como OpenCode apunta a tu `llama-server` en Colab L4, no sufres el sobrecosto de tokens que otros reportan con el SDK de Claude.

### 3. Limitaciones, bugs y fricciones en Linux ARM64 Headless
- **Permisos agresivos por defecto:** Los hilos nuevos suelen iniciar en **Full access** (ejecución automática sin confirmación) si no los cambias manualmente a *Supervised* o *Auto-accept edits*.
- **Bug de preview web en Linux headless:** El navegador headless integrado para previsualizar apps suele quedarse colgado en *"Connecting to browser..."* o en blanco en servidores Linux sin GUI.
- **Detección headless por Bundle ID de macOS:** Algunos hooks/SDKs revisan `__CFBundleIdentifier === "com.t3tools.t3code"` (solo macOS) y en Linux headless pueden tratar la sesión como no interactiva.
- **Fricción ARM64 y `PATH` en `systemd`:** En servidores ARM64 sin escritorio puede requerir ajustes manuales de `PATH` (para que encuentre `~/.local/bin/opencode` o `~/.opencode/bin/opencode`) o compilar/ajustar dependencias Node.
- **Telemetría por defecto:** Hay que desactivarla explícitamente con `T3CODE_TELEMETRY_ENABLED=false`.
- **Estado de madurez:** Iteración muy rápida; si el daemon remoto se reinicia o hay desfase de versión con el cliente móvil, puede requerir reiniciar el servicio (`t3 serve` / `t3 status`).

### 4. Decisión Actual (`refining` / En Pausa)
- **Uso como referencia arquitectónica:** En lugar de instalar T3 Code completo (con sus fricciones de preview headless/ARM64/permisos), usar su patrón **Host–Client** (daemon ligero en Oracle Cloud + PWA/Web móvil sobre Tailscale) como base para una app propia que unifique el flujo de **Tailscale + Termux** en una sola interfaz para lanzar y vigilar agentes (`opencode` / `oc-tier2`) desde el celular.
---

## 💬 Bitácora de Captura (Telegram Log)
[2026-11-13T16:10:27.801824+00:00] Captura inicial (text): Investigar que es t3