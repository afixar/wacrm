> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../CLAUDE_CONTEXT.md).

# Referência arquivada do OpenWhats

Este diretório conserva os **54 arquivos** da revisão de engenharia OpenWhats de
03/12/2026, commit `0829a12a5216e090d90b511c70ef08fca22d42cb`, preparado antes de a
aplicação existente em `afixar/wacrm` ser adotada como base de trabalho.

**Esta referência não contém as instruções ativas de implementação do fork.**
Leia o [estado atual](../BASELINE.md), o [contexto para Claude](../CLAUDE_CONTEXT.md)
e o [plano de adoção](../ADOPTION_PLAN.md) antes de usar qualquer trecho abaixo.

## O que continua útil

O pacote registra produto, contratos, decisões propostas, matriz de recursos e
40 cenários de aceite. Os requisitos de canais, identidade, templates, respostas
prontas, mídia, histórico, isolamento e Coexistence continuam referências de
escopo. Consulte o [índice original](llms.txt) ou a
[matriz de aceite](docs/ACCEPTANCE.md) para localizar cada tema.

## O que não descreve o wacrm atual

As afirmações de “aplicação não implementada”, “fase 0”, ausência de
`package.json`, uso de pnpm e criação de monorepo dizem respeito ao pacote
OpenWhats independente. O `wacrm` possui uma aplicação Next.js, usa npm e tem
integrações com Supabase/PostgreSQL e Meta. A proposta MariaDB/TypeORM,
NestJS e Evolution não foi aplicada por esta importação documental.

Os estados de teste e publicação em `docs/STATUS.md`, `docs/FEATURE_MATRIX.md`
e nos demais documentos são históricos do pacote. Eles não demonstram nem
negam a existência de recursos no código atual. Use `../BASELINE.md` para a
avaliação do fork, com evidência específica por recurso e por teste executado.

Não executar `/bootstrap-openwhats` nem substituir a aplicação por um scaffold
com base nesta referência. Nenhum workflow deste diretório está instalado como
comando do Claude Code. As ADRs preservadas descrevem decisões do projeto novo;
sua aplicação ao fork exige seguir o plano de adoção ativo.

## Neutralização dos arquivos

| Original | Nome na referência |
| --- | --- |
| `AGENTS.md` | `AGENTS.reference.md` |
| `CLAUDE.md` | `CLAUDE.reference.md` |
| `.claude/` | `claude-reference/` |
| `SKILL.md` em cada workflow | `WORKFLOW_REFERENCE.md` |
| `.env.example` | `ENV.reference.txt` |
| `.editorconfig` | `EDITORCONFIG.reference.txt` |
| `.gitignore` | `GITIGNORE.reference.txt` |

Os documentos receberam um aviso e tiveram suas referências aos nomes
neutralizados atualizadas. O conteúdo das três configurações foi preservado
para consulta, sem ativá-las. Frontmatter YAML foi mantido no início dos arquivos
que o utilizavam. O manifesto [PROVENANCE.json](PROVENANCE.json) lista os 54
caminhos originais e seus correspondentes, com SHA-256 antes e depois da
transformação. Este índice e o manifesto são adições da importação, não arquivos
do pacote original.

## Licença e evidências

A importação não altera a licença MIT existente no `wacrm`. A observação histórica
sobre licença ainda não definida refere-se ao pacote independente OpenWhats e
não substitui a licença do fork.

Esta preservação de documentos não executa migrações, testes da aplicação,
conexões reais, envios de mensagens ou implantação. Os cenários de aceite
continuam pendentes até que haja execução e evidência registradas para a versão
concreta do produto.
