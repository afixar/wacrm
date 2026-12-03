> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../../CLAUDE_CONTEXT.md).

# API interna proposta — `/api/v1`

Contrato OpenWhats a implementar, não rotas confirmadas Evolution/Meta. A fase correspondente gera DTOs e OpenAPI versionado. Todas as rotas privadas exigem sessão, tenant e permissão no servidor; IDs enviados pelo cliente não estabelecem propriedade.

## Convenções

- JSON validado, erros `{code, message, requestId, details?}` sem segredos; paginação por cursor opaco e limite máximo. Respostas de listas incluem próximo cursor.
- `Idempotency-Key` para envio, submissões remotas, início de importação e operações repetíveis; escopo tenant+operação+canal/conta. Mesma chave com payload diferente retorna conflito.
- Atualizações concorrentes incluem `version`/`If-Match`; conflito retorna 409/412 conforme o padrão único escolhido no OpenAPI. Não sobrescrever silenciosamente.
- `202` significa solicitado/enfileirado, não entregue. Expor IDs e estado para acompanhar. Uma operação remota com resultado incerto permanece identificável para reconciliação.
- O tenant é contexto da sessão/requisição verificada. Em múltiplas abas, trocar tenant não deve mudar o contexto de uma requisição/job já emitido. Revalidar acesso em cada operação.
- Download, exportação, busca e sockets seguem as mesmas restrições de fila/equipe/conversa. Não vazar existência de objeto de outro tenant.

## Acesso, administração e canais

| Método e caminho | Finalidade e permissão |
|---|---|
| POST `/auth/login`, `/auth/refresh`, `/auth/logout` | Autenticação, rotação e revogação |
| POST `/auth/password/forgot`, `/auth/password/reset` | Recuperação com resposta neutra e token de uso único |
| GET `/me`; POST `/tenants/switch` | Perfil, vínculos e seleção validada da empresa |
| GET/POST `/members`; PATCH `/members/:id`; POST `/invitations` | Administrar membros, papéis, ativação e convite |
| GET/POST `/teams`, `/queues`; PATCH `/teams/:id`, `/queues/:id` | Estrutura, associação de membros e regras operacionais |
| GET/PUT `/business-calendars/:id` | Horário útil e feriados autorizados |
| GET/POST `/channels`; PATCH `/channels/:id` | Listar/cadastrar/ajustar canal; nunca retornar segredo salvo |
| POST `/channels/:id/test`; GET `/channels/:id/health` | Diagnóstico técnico e estado; teste real é ação específica autorizada |
| GET `/channels/:id/capabilities` | Operação, direção, modo, limite e evidência de suporte |
| POST `/meta/onboarding-sessions` | Iniciar conexão vinculada ao tenant/admin e modo |
| POST `/meta/onboarding-sessions/:id/complete` | Receber código/IDs, validar sessão e concluir no backend |
| POST `/channels/:id/activate`, `/channels/:id/reauthorize`, `/channels/:id/disconnect` | Ciclo de vida explícito, com impacto em jobs e histórico |
| GET `/meta/accounts` | Contas de mensageria autorizadas e relação com números |
| GET/POST `/webhooks/meta/:appRef`; POST `/webhooks/evolution/:connectionRef` | Ingressos externos: GET challenge, POST autenticado na fronteira; não são rotas de usuário |

A resposta de `activate` pode continuar pendente. URL externa, token Meta, chave Evolution e segredo do webhook têm finalidades e validações separadas. Rotas de webhook resolvem tenant por ativos previamente registrados; um identificador na URL não é autenticação suficiente.

## Chat, contatos e conteúdo

| Método e caminho | Finalidade |
|---|---|
| GET/POST `/contacts`; GET/PATCH `/contacts/:id` | Cadastro, busca e atualização autorizados |
| POST `/contacts/:id/merge` | União explícita auditada com preflight; sem cruzar tenants |
| GET `/contacts/:id/timeline` | Histórico dos canais permitidos, sempre com origem/número |
| GET/POST `/conversations`; GET `/conversations/:id` | Caixa unificada/filtros e início explícito de contato por canal |
| GET `/conversations/:id/messages`; GET `/conversations/:id/events` | Paginação estável de mensagens e eventos operacionais |
| POST `/conversations/:id/messages` | Envio texto/mídia/template, mesmo canal, política e idempotência |
| GET `/message-requests/:id` | Estado do pedido e resultado conhecido/pendente/incerto |
| POST `/message-requests/:id/retry` | Nova tentativa somente para erro definitivo elegível, nunca UNKNOWN |
| POST `/conversations/:id/claim`, `/transfer`, `/close`, `/reopen` | Atribuição e estado com concorrência/auditoria |
| PUT `/conversations/:id/read-state` | Cursor de leitura local do usuário, não recibo Meta |
| POST `/conversations/:id/notes`; PATCH `/notes/:id` | Notas internas e revisões, sem envio ao WhatsApp |
| GET/POST `/tags`; PUT `/contacts/:id/tags`, `/conversations/:id/tags` | Etiquetas próprias do CRM |
| POST `/media/uploads`; GET `/media/:id`; DELETE `/media/uploads/:id` | Upload/estado/cancelamento antes da associação |
| GET `/media/:id/download` | Autorizar e entregar acesso temporário ao objeto privado |
| GET/POST `/quick-replies`; GET/PATCH `/quick-replies/:id` | Catálogo por escopo, revisão, ativação/desativação |
| POST `/quick-replies/:id/preview` | Resolver variáveis permitidas no contexto; não envia |
| GET/POST `/contacts/:id/consent-events` | Consentimento/retirada e evidência conforme permissão |

Compor nova conversa exige canal explícito e identidade válida; não alternar número em uma conversa existente. Marcar lido internamente não chama endpoint remoto sem capacidade separada homologada.

## Templates, CRM e histórico

| Método e caminho | Finalidade |
|---|---|
| GET/POST `/meta/accounts/:id/templates` | Catálogo por conta e rascunhos/criação interna |
| GET/PATCH `/templates/:id` | Detalhe/rascunho ou edição permitida com nova revisão |
| POST `/templates/:id/submit` | Submissão/remessa de alteração oficial, com idempotência |
| POST `/templates/:id/sample-media` | Preparação da amostra no fluxo de aprovação correto |
| POST `/meta/accounts/:id/templates/sync` | Sincronização paginada e reconciliação |
| POST `/templates/:id/preview`; DELETE `/templates/:id` | Prévia e exclusão do ID/idioma explicitamente selecionado |
| GET `/channels/:id/templates` | Projeção do catálogo da conta daquele canal; não duplica templates |
| GET/POST `/pipelines`; PATCH `/pipelines/:id` | Funis independentes do canal |
| GET/POST `/pipelines/:id/stages`; PATCH/DELETE `/stages/:id` | Etapas/ordem; exclusão com negócios exige política explícita |
| GET/POST `/deals`; GET/PATCH `/deals/:id` | Oportunidades, vínculos e campos |
| POST `/deals/:id/transitions`; GET `/deals/:id/events` | Mudar etapa/resultado com versão, motivo e histórico |
| GET/POST `/tasks`; PATCH `/tasks/:id` | Tarefas, responsável, vencimento e conclusão |
| GET/POST `/custom-fields`; PATCH `/custom-fields/:id` | Definições básicas por tipo e tenant |
| GET/POST `/automation-rules`; PATCH `/automation-rules/:id` | Regras limitadas, versão, escopo e ativação explícita |
| POST `/channels/:id/history-imports`; GET `/history-imports/:id` | Importação oficial elegível e consentida; operação externa sem replay cego |
| POST `/exports`; GET `/exports/:id` | Exportação auditada, assíncrona e com link temporário |
| GET `/reports/overview`; GET `/audit-events` | Indicadores definidos e auditoria filtrada por permissão |

## Eventos Socket.IO

Eventos: `message.created`, `message.status_changed`, `media.updated`, `conversation.updated`, `assignment.changed`, `template.updated`, `deal.updated`, `channel.updated`, `history_import.updated`. Envelope mínimo: `eventId`, `tenantId`, `aggregateId`, `version`, `occurredAt` e referências autorizadas.

Autorizar inscrição e emissão por canal/fila/conversa; expulsar/reavaliar sessões quando permissões mudarem. Sem broadcast global. Deduplicação por eventId e recuperação via REST após reconexão. Conteúdo de mensagem, tokens e URLs privadas não devem ser replicados a salas mais amplas do que a autorização do recurso.
