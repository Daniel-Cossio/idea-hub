---
  id: 3
  slug: 003-strata-viabilidad
  title: Investigar Strata y viabilidad
  status: done
  priority: medium
  tags:
    - strata
    - llm
    - amd-hip
    - rx-7600
    - qwen4
    - opencode
  target_stack:
    - Niko1221/Strata 0.1.76
    - AMD HIP (RDNA 3)
    - MTP Speculative Decoding
    - OpenCode
  created_at: 2026-11-09 03:08:30.696070+00:00
  updated_at: 2026-12-13T03:42:00+00:00
  telegram_root_msg_id: None
  repo_path: /home/ubuntu/Documentos/git/personal-docs
  app_url: 
---

investigar strata y viabilidad

---

## ✅ Resultado de Investigación y Viabilidad (`done`)
Ya fue investigado, evaluado en dos entornos y **adoptado en producción** en PC local:

1. **En Colab L4 (`personal-docs/34-...`):** PoC de `Niko1221/Strata` (`v0.1.59`) descartado para `Qwen3.8-Flash-Next` en L4 (`52 GiB` RAM, `0 B` swap) por superar el piso de `66.4 GB` en `Q2_0`; en Colab Jarvis (Tier 2) se mantuvo `llama-server` con `--cache-reuse 256` y `--slot-save-path`.
2. **En PC Local AMD RX 7600 8 GB VRAM (`personal-docs/41-...`):** **100% viable y en producción** con `Niko1221/Strata 0.1.76` (`windows-x86_64-hip-rdna3` + drafter MTP) en `D:\repos\qwen4-35b\`, saltando de `~14.7 tok/s` (Vulkan) a **43.2–47.3 tok/s** y **128K** de contexto elástico conectado a OpenCode.

**Referencias:**
- `/home/ubuntu/Documentos/git/personal-docs/34-evaluacion-qwen38-v31-strata-pxpipe-y-modernizacion-dcss-ui.md`
- `/home/ubuntu/Documentos/git/personal-docs/41-migracion-qwen4-strata-hip-rdna3-mtp-rx7600-y-opencode.md`
---

## 💬 Bitácora de Captura (Telegram Log)
[2026-11-09T03:08:30.696070+00:00] Captura inicial (text): investigar strata y viabilidad