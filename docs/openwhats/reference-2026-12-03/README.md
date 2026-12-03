> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../CLAUDE_CONTEXT.md).

# OpenWhats

Projeto de estudo AFIXAR: CRM de atendimento WhatsApp oficial, preparado para múltiplas empresas e números. **Este repositório contém a engenharia para desenvolvimento com Claude Code; o aplicativo ainda não foi implementado.** Revisão 2 em 03/12/2026.

## Arquitetura do produto

- Uma caixa de entrada por empresa, com filtros por canal/número, fila, equipe e responsável.
- Uma conversa por contato/canal durante o atendimento; dois números mantêm conversas distintas vinculadas ao cadastro autorizado.
- Pipelines e etapas independentes da forma de conexão, com histórico comercial separado do estado do atendimento.
- Evolution como transporte oficial; conector Meta e gestão de templates com capacidades verificadas por versão.
- Modalidades Cloud API e Coexistence (Business no aparelho com o mesmo número), esta última condicionada à elegibilidade e homologação específica.
- Templates oficiais com ciclo completo, respostas prontas, multimídia/voz, filas, timeline, permissões e critérios de aceite.

Stack definida: Next.js, NestJS, TypeScript, TypeORM, MariaDB, Redis/BullMQ, Socket.IO e storage privado. O banco Evolution é independente. Não há certificação automática de MySQL/PostgreSQL nem suporte implícito a todo recurso do WhatsApp.

## Começar no Claude Code

Guia de abertura do ZIP/bundle e instalação por etapa: [GETTING_STARTED.md](docs/GETTING_STARTED.md).

1. Abrir a raiz no Claude Code.
2. Ler [PROMPT.md](PROMPT.md) e executar `/bootstrap-openwhats`.
3. Implementar somente a fase atual de [docs/ROADMAP.md](docs/ROADMAP.md), com resultado real em [docs/STATUS.md](docs/STATUS.md).
4. Avançar com `/implement-phase` ou tarefa delimitada com `/implement-feature`.
5. Antes de conectar conta real, concluir o contrato e as validações de `/verify-evolution`. Usar somente ambiente e números de teste autorizados.

Não existem ainda `package.json`, aplicação, migrations, Compose ou suíte executável. Os comandos de build/test são alvos da fase 0, não instruções já funcionais.

## Ler primeiro

| Documento | Finalidade |
|---|---|
| [Revisão técnica](docs/REVIEW.md) | O que faltava, o que foi especificado e o que ainda bloqueia a conclusão |
| [Matriz de recursos](docs/FEATURE_MATRIX.md) | Escopo e separação entre especificação, implementação e homologação |
| [Conector Meta](docs/META_CONNECTOR.md) | Configuração, autorização e ciclo da conexão |
| [Business no aparelho](docs/COEXISTENCE.md) | Modalidade oficial, echoes, histórico e limitações |
| [Templates](docs/TEMPLATES.md) | Gestão completa e regras de envio |
| [Respostas prontas](docs/QUICK_REPLIES.md) | Catálogo interno e atalhos |
| [Multimídia](docs/MEDIA.md) | Tipos, gravação, armazenamento e homologação |
| [CRM e históricos](docs/HISTORY_AND_CRM.md) | Caixa única, funis, estados e timeline |
| [Aceite](docs/ACCEPTANCE.md) | Cenários que precisam ser demonstrados |

Contexto completo em [llms.txt](llms.txt). Fonte única de dados: `docs/DATA_MODEL.md`; fonte única do contrato: `docs/PROVIDER_CONTRACT.md`. Os arquivos antigos com nomes alternativos apenas apontam para os canônicos.

## Estado e licenciamento

Nenhuma conexão Meta/Evolution real, mensagem externa, deploy ou alteração em servidor foi executada por este pacote. Concluir a documentação não significa software pronto. Licença do OpenWhats ainda não definida; revisar também os termos das dependências antes de distribuição. O nome OpenWhats não implica uma licença de código aberto.
