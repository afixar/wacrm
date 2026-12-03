# Plano de adoção do OpenWhats

Este plano aplica a engenharia à base existente. Substitui, para este
fork, a sequência de bootstrap do pacote anterior. O produto pretendido
inclui Evolution e compatibilidade com MariaDB por uma camada ORM; a
forma de transição ainda deve ser implementada e comprovada.

## A0 — Consolidar a base executável

Começar pelo commit identificado em [BASELINE.md](BASELINE.md), conferir
`package.json`, lockfile, migrations e configuração de testes. Preparar
um ambiente de estudo com dados sintéticos; executar os scripts existentes
e registrar resultados em [STATUS.md](STATUS.md). Classificar problemas
preexistentes separadamente dos introduzidos pelo incremento.

Não reimplementar login, inbox, templates ou CRM antes de mapear o que
já existe. Produzir ADRs de canais, transporte e persistência com impacto
em telas, APIs, dados, auth, jobs, storage e operação. Testes unitários
existentes não comprovam conexão real nem configuração de um servidor.

**Saída:** baseline reproduzível e backlog com evidências; nenhuma
alteração de stack implícita.

## A1 — Canais, identidades e remetente

O esquema atual possui uma configuração WhatsApp por `account` e uma
conversa por `account/contact`. Modelar `MessagingAccount` para ativos Meta
e `Channel` para cada número; manter `account_id` como empresa. Planejar
backfill de um canal para cada configuração existente.

Vincular conversas e intenções de envio ao canal. Antes de mudar índices,
conferir duplicidades e vínculos; preservar IDs, mensagens e referências
externas. Dois números permitem dois chats com o mesmo contato. Um número
em Coexistence mantém o mesmo canal lógico para mensagens do app e da API.

Ao migrar BSUIDs existentes, determinar o portfólio/WABA de origem. Não
inferir equivalência de IDs entre negócios. O estado atual é consultado em
`wa-identity`, resolução de contatos/conversas e migrations do fork.

Atualizar filtros e permissões de inbox, remetente em automações/envios,
roteamento de webhooks e vínculo de templates. Intenções enfileiradas
precisam de snapshot do ativo/número/geração da conexão; mudar credenciais
não pode redirecionar uma mensagem antiga para outro número.

**Saída:** isolamento demonstrado com duas empresas e dois canais numa
mesma empresa, sem misturar destinatários ou números de saída.

## A2 — Transporte Evolution e conector Meta

Extrair o contrato de transporte a partir das chamadas Meta atuais, com
adapters explícitos. A implementação Meta direta serve como comportamento
de referência durante a transição; definir em ADR se continuará disponível
como adapter ou como suporte a operações de gestão. Um envio usa um
transporte determinado, sem fallback automático após erro/timeout.

Fixar versão/digest da Evolution e versão Graph efetivamente utilizadas.
Verificar os requisitos do
[contrato anterior](reference-2026-12-03/docs/PROVIDER_CONTRACT.md): modo
oficial, BSUID, todos os itens de lote, correlação de status, templates,
mídia, revogação, echoes e sincronização quando disponibilizada. Registrar
capacidade por operação; suporte genérico a WhatsApp não prova todos esses
fluxos. Não copiar endpoints presumidos sem conferir a instalação escolhida.

Separar onboarding/gestão Meta do transporte: manual e Embedded Signup,
estado da sessão, escopo de ativos, cancelamento e reconexão. A assinatura
Meta recebida pelo intermediário não autentica automaticamente o callback
do intermediário para o CRM; cada fronteira exige validação efetiva.

**Saída:** fixtures e integração controlada com evidência de
mensagem/resposta/status; política de envio ativa antes de qualquer teste
com destinatário real. Incapacidades obrigatórias ficam bloqueadas e
visíveis, com alternativa oficial documentada quando necessária.

## A3 — Persistência MariaDB/ORM

Adicionar um ORM não torna o wacrm atual compatível com MariaDB. O fork
usa recursos de Supabase/PostgreSQL além de consultas: Auth, sessões,
RLS, funções SQL/RPC, tempo real, Storage e módulos com busca própria.
Inventariar cada dependência antes de definir o corte de migração.

| Dependência atual | Trabalho necessário para o objetivo MariaDB |
| --- | --- |
| Consultas Supabase e tabelas Postgres | Repositórios, entidades ORM, migrations MariaDB e tipos equivalentes |
| RLS e uso de service role | Autorização de empresa/papel em todos os acessos, inclusive jobs e mídia |
| Auth e sessões Supabase | Decidir integração preservada ou substituição; mapear usuários e revogação |
| Funções SQL/RPC e índices parciais | Reimplementar invariantes, concorrência e unicidade no banco escolhido |
| Realtime | Definir mecanismo e autorização por assinatura; conservar comportamento da UI |
| Storage e URLs | Separar metadados/objetos, autorização, expiração e restauração |
| Busca/IA existente | Mapear full-text/vetores e decidir compatibilidade sem apagar funcionalidades |

Manter a escolha TypeORM/MariaDB como alvo de desenho e verificar versões
antes de introduzir dependências. Definir se haverá extração de backend
NestJS ou manutenção de rotas Next.js na transição; a stack do documento
anterior não impõe uma reescrita imediata.

Planejar exportação, conversão e reconciliação com contagens, checksums
quando pertinentes, IDs, timestamps/fusos, collation, arquivos e relações.
Ensaiar backup/restore e rollback em dados de estudo. Evitar dual-write
sem estratégia de reconciliação. O banco interno da Evolution é outro
componente e não deve ser confundido com a persistência do CRM.

**Saída:** fatia vertical testada em MariaDB real, incluindo concorrência
e isolamento; só ampliar a alegação de compatibilidade conforme a cobertura.

## A4 — Completar os recursos de atendimento

Reutilizar a base de templates, respostas prontas, multimídia e pipelines.
Mapear cada requisito da
[matriz de recursos](reference-2026-12-03/docs/FEATURE_MATRIX.md) para
arquivo/rota/teste do wacrm e registrar lacunas. Prioridades:

- Templates: operações locais e remotas, componentes suportados,
  sincronização externa, paginação, idiomas, estados/qualidade e catálogo
  compartilhado no escopo correto ao introduzir vários canais.
- Respostas prontas: escopos pessoal/equipe/empresa, variáveis, anexos,
  revisão no compositor e aplicação da política de envio.
- Mídia: acesso privado, migração das referências atuais, tipos e formatos,
  voz em navegadores alvo e armazenamento durável. Conferir permissões
  tanto na interface quanto em acesso direto.
- Atendimento/CRM: atribuição e filas, encerramento/reabertura, histórico
  de estágio com autoria, conflitos de edição, notas e busca/exportação.
  A existência de um Kanban não comprova a timeline completa solicitada.
- Confiabilidade: inbox/outbox duráveis, processamento em lote,
  deduplicação, status fora de ordem e tratamento de resultado incerto.
  Aplicar a política comum também a campanhas, automações e IA existentes.

**Saída:** jornadas revisáveis, com casos de erro e autorização testados.

## A5 — Coexistence e aceite

Conduzir o fluxo oficial em conta/número elegíveis de teste. Cobrir
onboarding, app e CRM no mesmo número, echoes, importação disponível e
consentida, mídia, estados de desconexão e reautorização. Não prometer
todo o histórico anterior nem suporte universal a qualquer conta.

Usar os [40 cenários de aceite](reference-2026-12-03/docs/ACCEPTANCE.md)
como catálogo de requisitos. Adaptar precondições ao caminho arquitetural
registrado, preservando o resultado exigido e a rastreabilidade. Na fase
de transição, execução em PostgreSQL não comprova MariaDB; execução com
Meta direta não comprova Evolution; mocks não comprovam o canal oficial.

Abrir um relatório por rodada com commit, versões, ambiente, modo,
casos executados, resultado observado, falhas, limitações e evidências
sanitizadas. Liberação depende dos requisitos obrigatórios do escopo
concluídos e da operação validada. A revisão documental não é uma
certificação de solução 100% funcional.
