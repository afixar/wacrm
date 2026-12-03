> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../../CLAUDE_CONTEXT.md).

# Arquitetura — OpenWhats

Monólito modular TypeScript com worker assíncrono. Frontend Next.js; backend NestJS; TypeORM/MariaDB; Redis/BullMQ; Socket.IO; storage privado local ou S3 compatível. Evolution permanece o transporte pretendido em modo oficial, com banco próprio. Não consultar suas tabelas diretamente. A gestão Meta pode usar adaptador próprio conforme cobertura comprovada e [ADR 0002](adr/0002-meta-management.md).

## Organização funcional

Uma caixa de entrada por empresa, filtrada por permissões. Canal identifica o número/ativo comercial, sua conta, instância, provedor e modalidade `CLOUD_API` ou `COEXISTENCE`. Coexistence não cria outro canal para o mesmo número. Dois números preservam conversas separadas mesmo quando ligados ao mesmo contato. Pipelines pertencem à empresa e ao processo comercial, sem vínculo obrigatório com a tecnologia do canal.

O envio usa o canal da conversa; mudar a tela/filtro/tenant ativo não muda o canal de um job já criado. Se o operador quiser iniciar contato por outro número, selecionar explicitamente outro canal autorizado e criar/usar a conversa correspondente. Timeline do contato agrega apenas eventos para os quais o usuário continua autorizado.

## Interfaces e responsabilidades

| Fronteira | Responsabilidade |
|---|---|
| `MessagingProvider` | Texto/mídia/template, destinatário opaco, normalização de mensagens e status, capacidades e resultados incertos |
| `MetaOnboardingProvider` | Sessão de conexão, autorização/ativos, credenciais, subscriptions e estado operacional |
| `TemplateManagementProvider` | Catálogo por conta de mensageria, CRUD, amostra, estados, sincronização paginada |
| `MediaStorage` | Objetos privados, derivados, retenção e acesso temporário |
| `SendPolicy` | RBAC, tenant/canal, janela, destinatário, consentimento, template, mídia pronta e quotas |
| `ConversationService` | Estado operacional, fila, atribuição, leitura por usuário e eventos |
| `CrmService` | Contatos/identidades, negócios, funis, etapas, tarefas e histórico comercial |

Esses nomes são contratos internos propostos, não endpoints externos. Capacidade declarada precisa da versão, evidência e estado de homologação. Se uma operação obrigatória não for atendida, bloquear sua liberação e registrar a lacuna; não fazer fallback automático para outro envio.

## Entrada

Meta → ingresso que valida assinatura no corpo original → persistência durável conforme desenho homologado → Evolution quando aplicável → ingresso OpenWhats autenticado → inbox → worker → transação de domínio + outbox → notificação Socket.IO. O caminho exato e o proprietário de cada tipo de evento ficam no contrato do provedor. Se a Evolution receber diretamente, comprovar que ela ou o proxy valida/autentica e não perde elementos do lote antes do OpenWhats.

Eventos administrativos podem seguir diretamente da Meta ao adaptador de gestão, mas precisam da mesma identidade de conta/canal e de deduplicação. Persistir cada elemento dos lotes; não processar só o primeiro. Não depender de que as garantias de inbox do OpenWhats recuperem mensagens que o intermediário descartou.

## Saída

REST autenticado → `SendPolicy` → mensagem/outbox em transação → worker revalida política, generation e ativo/número de origem do pedido → provider selecionado → aceite/status → persistência e eventos. Reconexão incompatível bloqueia o job; outro número cria outro canal. Resolver aliases PHONE/BSUID comprovados para o contato canônico antes de localizar a conversa corrente. A fila Redis é mecanismo de execução; a intenção durável fica no banco e é reenfileirada por dispatcher. Timeout após possível aceite gera `UNKNOWN`/reconciliação; não repetir por outro adaptador.

Eventos do aplicativo Business são observações de saída, não novas solicitações de envio. Imports e echoes não abrem janela, não contam como novo inbound e não disparam automações de entrada.

## Dados e tempo

IDs internos gerados na aplicação; IDs externos opacos, sem converter BSUID em telefone. UTC em persistência e timezone do tenant na apresentação/calendário. MariaDB é o banco obrigatório; MySQL/PostgreSQL só podem ser anunciados após migrations e testes nesses motores. `synchronize=false`; migrations versionadas; índice e FK com tenant nas relações de negócio. Não depender de RLS de PostgreSQL no desenho MariaDB.

Estado da janela é ligado à identidade destinatária no canal e aos eventos oficiais elegíveis, independente de atendimento/negócio. Data de ingestão de histórico não substitui data do evento. Recibos remotos, leitura local por usuário e status comercial são projeções distintas.

## Estrutura alvo

- `apps/web/`: interface, acesso, inbox, canais, templates e CRM.
- `apps/api/`: módulos de domínio e REST `/api/v1`.
- `apps/worker/`: outbox/inbox, mídia, sincronização e jobs programados.
- `packages/contracts/`: DTOs/eventos públicos; não tipos brutos da Evolution na UI.
- `packages/config/`: configuração validada e capacidades.
- `infra/`: ambiente local, CI, backup/restore e proxy quando implementados.
- `fixtures/`: exemplos sintéticos/sanitizados por versão e modo.

A estrutura acima ainda não está implementada. Socket.IO notifica alterações persistidas, não é fonte da verdade. Após reconexão, recuperar por REST/cursor e tratar lacunas de eventos.

## Decisões

Stack e banco seguem a escolha do projeto. O [ADR 0001](adr/0001-provider.md) registra Evolution como direção de transporte sujeita ao contrato; o [ADR 0002](adr/0002-meta-management.md) registra a complementação oficial de gestão em avaliação. Novas decisões devem declarar `proposto`, `aceito` ou `substituído` e sua evidência. Segurança/tenancy/inbox-outbox/storage privado são requisitos do projeto, não ADRs fictícios já aprovados.
