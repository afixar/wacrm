# OpenWhats no wacrm

Engenharia para continuar o projeto com Claude Code, a partir do fork
[`afixar/wacrm`](https://github.com/afixar/wacrm). Revisão de 03/12/2026.

**Já existe uma aplicação neste repositório.** O pacote OpenWhats anterior
era uma especificação para um projeto novo. Esta documentação conecta os
requisitos daquela especificação ao código existente, sem tratar propostas
de arquitetura como funcionalidades já entregues.

## Ler nesta ordem

| Arquivo | Uso |
| --- | --- |
| [BASELINE.md](BASELINE.md) | Stack, recursos encontrados e diferenças verificadas no código |
| [CLAUDE_CONTEXT.md](CLAUDE_CONTEXT.md) | Instruções ativas para o Claude trabalhar neste fork |
| [ADOPTION_PLAN.md](ADOPTION_PLAN.md) | Etapas para canais, Evolution, MariaDB/ORM e homologação |
| [PROMPT.md](PROMPT.md) | Tarefa inicial pronta para usar com o Claude |
| [STATUS.md](STATUS.md) | Evidências, pendências e próximo incremento |
| [llms.txt](llms.txt) | Índice do contexto e especificações por recurso |
| [Referência completa](reference-2026-12-03/ARCHIVE_INDEX.md) | Os 54 arquivos da engenharia anterior, com instruções históricas neutralizadas |

## Decisões de produto preservadas

- Uma caixa de entrada por empresa, com filtros por número/canal, equipe,
  fila e responsável. A mesma pessoa pode ter chats distintos em números
  diferentes; cada resposta usa o número do chat selecionado.
- Funis e etapas comerciais independentes do canal e do estado do
  atendimento. Mover um negócio não equivale a encerrar uma conversa.
- Conexão oficial Meta; Evolution como transporte pretendido. Business no
  aparelho exige o fluxo oficial de Coexistence e sua homologação específica.
- Templates oficiais com ciclo de gestão; respostas prontas como catálogo
  interno; mídia e voz; histórico de mensagens e atividades com autoria.
- Isolamento por empresa, recuperação de falhas, identidade sem telefone
  quando suportada e evidência real antes de declarar completude.

Os detalhes e as fontes externas estão nas especificações arquivadas. As
conclusões sobre o código atual estão em [BASELINE.md](BASELINE.md).

## Abrir o projeto

O endereço real é `https://github.com/afixar/wacrm.git`. Use Node compatível
com `engines` e npm conforme `packageManager` de
[package.json](../../package.json). A base inspecionada declara Node
`>=22.12.0` e `npm@10.9.9`.

```bash
git clone https://github.com/afixar/wacrm.git
cd wacrm
npm ci
```

Enquanto este pacote estiver em revisão, selecione a branch
`docs/openwhats-engineering` antes de abrir o Claude. A aplicação depende
de configuração e migrations próprias; siga o [README da aplicação](../../README.md)
e [`.env.local.example`](../../.env.local.example). A instalação de
dependências não configura Supabase nem estabelece uma conexão WhatsApp.

Abra a raiz no Claude e use [PROMPT.md](PROMPT.md). Não execute o antigo
`/bootstrap-openwhats` nesta aplicação. Não há substituição automática de
npm por pnpm, de Supabase por MariaDB, nem de Meta direta por Evolution.

## Estado da entrega

Esta alteração entrega documentação, revisão estática e instruções para
desenvolvimento. Não implementa migração de banco, adaptador Evolution,
onboarding Coexistence ou múltiplos canais por conta. Testes existentes
continuam sujeitos à execução; os 40 cenários de aceite do OpenWhats
permanecem pendentes de comprovação para este fork.

A [licença MIT existente](../../LICENSE) é preservada. Observações de licença
ou publicação do pacote anterior referem-se àquele pacote separado e não
substituem a licença nem o estado deste repositório.
