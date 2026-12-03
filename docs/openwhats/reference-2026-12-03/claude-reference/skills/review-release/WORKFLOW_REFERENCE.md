---
name: review-release
description: Revisa gates técnicos e riscos antes de uma release.
disable-model-invocation: true
---

> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../../../../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../../../../CLAUDE_CONTEXT.md).

Leia TESTING, SECURITY e STATUS. Inspecione diff, execute lint/typecheck/test/build/e2e disponíveis, revise migrations, secrets, RBAC, backup e dependências. Liste bloqueadores e evidências. Não publique nem faça deploy.
