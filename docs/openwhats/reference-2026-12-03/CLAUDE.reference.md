> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../CLAUDE_CONTEXT.md).

# OpenWhats — contexto persistente

@AGENTS.reference.md

Ler primeiro `docs/STATUS.md`, `docs/FEATURE_MATRIX.md` e `docs/ROADMAP.md`; abrir apenas os módulos necessários. Índice: `llms.txt`. Revisão e decisões: `docs/REVIEW.md`, `docs/ARCHITECTURE.md` e `docs/adr/`.

Usar agentes `claude-reference/agents/` por especialidade. `whatsapp-integrator` implementa a integração; `whatsapp-specialist` revisa seu contrato em modo somente leitura. Não dar aos dois a mesma edição.

Comandos do projeto: `/bootstrap-openwhats`, `/implement-phase`, `/implement-feature`, `/verify-evolution`, `/review-release`. São instruções para trabalho incremental; não são prova de aplicação instalada. Fonte canônica de início: `PROMPT.md`.

## Compact Instructions

Preservar fase/tarefa, requisitos envolvidos, modalidade do canal, decisões e capacidades verificadas, arquivos alterados, comandos/testes reais, bloqueios e próxima ação. Preservar especialmente: caixa única, chat por canal, pipelines independentes, Coexistence condicionada, política antes do envio real e sem retry cego. Atualizar `docs/STATUS.md` ao concluir incremento.
