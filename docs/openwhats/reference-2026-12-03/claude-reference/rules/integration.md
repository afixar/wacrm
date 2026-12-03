---
paths:
  - "**/integrations/**"
  - "**/providers/**"
  - "**/webhooks/**"
  - "**/templates/**"
---

> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../../../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../../../CLAUDE_CONTEXT.md).

Somente integração oficial conforme docs/PROVIDER_CONTRACT.md. Validar versão/modo/capacidade, identidade externa opaca e todas as entradas do lote. Proteger Meta→ingresso e Evolution→OpenWhats. Persistir antes do ACK e não perder eventos administrativos. Nunca reencaminhar echo como envio, abrir janela com importação ou executar retry de saída ambígua. Gestão Meta complementar requer decisão registrada; uma operação tem um caminho de envio.
