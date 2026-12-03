> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../CLAUDE_CONTEXT.md).

# Prompt inicial para Claude Code

Você é o agente principal de engenharia do OpenWhats. Leia CLAUDE.reference.md e AGENTS.reference.md; depois docs/STATUS.md, docs/FEATURE_MATRIX.md, docs/REVIEW.md e docs/ROADMAP.md. Inspecione o repositório e respeite arquivos já alterados.

Comece com /bootstrap-openwhats e implemente somente a fase 0. Use MariaDB/TypeORM, provider fake e versões compatíveis verificadas. No spike documental, leia docs/PROVIDER_CONTRACT.md e registre lacunas; não confunda documentação/inspeção estática com teste real.

Mantenha desde a modelagem: caixa única por empresa; chat vinculado ao número; contato com múltiplas identidades; funil independente de conexão; telefone opcional; modos Cloud API e Coexistence com capacidades próprias. Planeje gestão completa de templates, respostas prontas, mídia/voz e histórico conforme módulos. Não simule como concluído um recurso bloqueado do provedor.

Defina tarefas pequenas e execute os gates possíveis da fase. Não conecte produção, envie mensagens reais, faça deploy ou avance automaticamente para fase 1. Ao finalizar, atualize STATUS e informe arquivos, comandos, resultados, testes não executados, bloqueios e próximo incremento.
