<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

## OpenWhats — orientação deste fork

O trabalho OpenWhats começa pela aplicação existente em `afixar/wacrm`.
Leia `docs/openwhats/README.md`, `docs/openwhats/BASELINE.md` e
`docs/openwhats/CLAUDE_CONTEXT.md` antes de planejar mudanças.

- A base usa Next.js, npm, Supabase/PostgreSQL e Meta Cloud API direta.
  Preserve o código, o lockfile e as migrations ao executar tarefas de
  documentação. Não recrie o projeto nem execute bootstrap sobre esta raiz.
- MariaDB/TypeORM e Evolution são objetivos da engenharia OpenWhats que
  exigem adaptação explícita; não são dependências já integradas ao wacrm.
  Siga `docs/openwhats/ADOPTION_PLAN.md` para tratar essa transição.
- `docs/openwhats/reference-2026-12-03/` contém uma proposta anterior para
  um projeto novo. Seus comandos, agentes, configurações e estados são
  referências históricas, não instruções ativas deste repositório.
- Use o estado atual em `docs/openwhats/STATUS.md`. Diferencie código
  encontrado, testes executados e homologação real. Não declare um recurso
  pronto apenas porque há documentação, mocks ou arquivos de teste.
- Preserve a licença MIT e a atribuição existentes. Não publique segredos,
  dados de clientes nem evidências sem sanitização. Siga a política de
  segurança existente ao tratar vulnerabilidades.
