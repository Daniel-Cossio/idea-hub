---
  id: 007
  slug: 007-evaluacion-obsidian-documentacion
  title: Evaluación de Obsidian para organizar la documentación
  status: archived
  priority: medium
  tags:
    - obsidian
    - markdown
    - documentation
    - knowledge-base
    - git
  target_stack:
    - Obsidian
    - Markdown
    - Git / Syncthing
    - MCP (opcional)
  repo_path: /home/ubuntu/Documentos/git/personal-docs
  app_url: 
  created_at: 2026-11-13T03:24:40.981834+00:00
  updated_at: 2026-12-13T03:08:00+00:00
  telegram_root_msg_id: 13
---

Hay que evaluar la utilidad de Obsidian para organizar la documentación.

---

## 🔍 Evaluación Técnica (2026-12-12)

### Veredicto: **Descartada / Cerrada (`archived`)**
Tras evaluar costos, límites, alternativas y consumo real de tokens para agentes IA, se decidió **no adoptar Obsidian** y mantener el flujo actual con `personal-docs` + Git + VS Code (`README.md` + `NN-*.md`), ya que Obsidian no reduce consumo de tokens y añade fricción innecesaria (código cerrado, sync en Android).

### 1. Arquitectura y Costo
- **Local-First en Markdown puro:** Todo vive en archivos `.md` locales; cero lock-in propietario.
- **Costo:** **$0** para uso personal y comercial (app completa, plugins core y comunitarios en Linux, Windows y Android).
- **Licencia:** Freemium propietaria (no open-source), pero los datos siguen siendo texto plano bajo Git.
- **Opcional de pago:** *Obsidian Sync* ($4–$10/mes) si se quiere sincronización cifrada oficial sin configurar Git/Syncthing.

### 2. Ventajas concretas sobre leer solo en GitHub / VS Code
- **Grafo de conocimiento y backlinks (`[[archivo]]`):** Permite enlazar informes entre sí (ej. `[[19-despliegue-llm-remoto-colab-opencode-y-optimizacion-contexto]]` ↔ `[[47-lanzador-oc-tier2-keepalive-vision-mmproj-y-tmux-opencode]]`) sin romper compatibilidad básica de Markdown.
- **Lectura cómoda en Android + Desktop:** App nativa en Linux (Flatpak/AppImage/.deb) y Android, ideal para consultar runbooks desde el móvil en lugar de navegar GitHub/Termux.
- **Búsqueda instantánea + Bases/Properties/Dataview:** El frontmatter YAML que ya usas (`status`, `tags`, `priority`) se puede consultar como tablas o vistas filtrables dentro de Obsidian.
- **Canvas y Mermaid nativo:** Tus diagramas Mermaid de `personal-docs` se renderizan nativamente sin extensiones extra.

### 3. Integración con tu flujo actual (Git + Agentes IA)
- **Git en Desktop (Linux/Windows):** Plugin *Obsidian Git* (commit/pull automático) o seguir haciendo `git pull`/`push` desde consola/VS Code.
- **Android (sin pagar Sync):** *Syncthing* (P2P directo Linux ↔ Android) o *Obsidian Git* + Termux. *(Nota: el plugin Obsidian Git en Android suele ser más frágil que Syncthing o Git en PC).*
- **Agentes IA (Antigravity / OpenCode):** No necesitas que Obsidian esté abierto; los agentes siguen leyendo/escribiendo `.md` directo en disco (o mediante servidores MCP headless como `obsidian-mcp` / `MCPVault` si quisieras exponer búsqueda semántica/estructurada).
- **Regla de convivencia:** Mantener enlaces estándar `[texto](archivo.md)` si quieres que sigan funcionando 100% en GitHub/VS Code, o usar `[[wikilinks]]` sabiendo que son propios de Obsidian (aunque Obsidian permite configurar **Use Markdown links** en *Files & Links* para compatibilidad total con GitHub/VS Code).

### 4. Recomendación práctica
1. **Prueba cero-riesgo (5 minutos):** Abrir `/home/ubuntu/Documentos/git/personal-docs` (o clonarlo en tu PC/Android) como **Vault existente** en Obsidian y activar en *Settings → Files & Links*: **New link format = Relative path to file** y **Use [[Wikilinks]] = OFF** (así todo link que crees en Obsidian funciona también en GitHub y VS Code).
2. **Ignorar `.obsidian/` en `.gitignore` (o commitear solo lo útil):** Agregar `.obsidian/workspace*.json` al `.gitignore` de `personal-docs` para evitar conflictos de merge entre dispositivos.
3. **Mantener `personal-docs` como fuente de verdad:** Seguir generando los informes `NN-*.md` con `generate-tech-report` y usar Obsidian como visor/organizador encima del mismo repo Git.
---

## 💬 Bitácora de Captura (Telegram Log)
[2026-11-13T03:24:40.981834+00:00] Captura inicial (voice): Hay que evaluar la utilidad de Obsidian para organizar la documentación.