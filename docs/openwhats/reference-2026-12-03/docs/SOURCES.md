> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../../CLAUDE_CONTEXT.md).

# Fontes oficiais da revisão

Consultadas em 03/12/2026. Fontes externas explicam capacidades e restrições; não comprovam que o OpenWhats já esteja implementado ou que a instalação escolhida seja compatível. Conferir novamente e fixar versões no spike antes de programar contra exemplos.

## Meta

| ID | Fonte primária | Uso na engenharia |
|---|---|---|
| M01 | [Embedded Signup — overview](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/overview) | Onboarding dentro do produto e permissões |
| M02 | [Embedded Signup — implementation](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/implementation) | SDK, código, correlação de sessão e ativos |
| M03 | [Embedded Signup v4](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/version-4) | Versão documental e migração de fluxo; confirmar instalação |
| M04 | [Access tokens](https://developers.facebook.com/documentation/business-messaging/whatsapp/access-tokens) | Credenciais conforme tipo de integração |
| M05 | [Template fundamentals](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/overview) | Componentes, idiomas, parâmetros e escopo de conta |
| M06 | [Template API](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-account/message-template-api) | CRUD, consulta de status e alcance da exclusão |
| M07 | [Template review](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-review) | Submissão, aprovação/rejeição e correção |
| M08 | [Service messages](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/send-messages) | Tipos de mensagem e janela de atendimento |
| M09 | [WhatsApp Business app / Coexistence](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/onboarding-business-app-users) | Mesmo número app/API, requisitos e histórico condicionado |
| M10 | [Webhooks overview](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/overview) | Mensagens/status, templates, conta e histórico |
| M11 | [Create a webhook endpoint](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/create-webhook-endpoint) | Challenge, assinatura HMAC, lotes e reentrega |
| M12 | [Business-scoped user IDs](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-scoped-user-ids) | Destinatários opacos, escopo e telefone opcional |
| M13 | [Account model evolution](https://developers.facebook.com/documentation/business-messaging/whatsapp/account-model-evolution/) | Transição do modelo de contas; não inventar migração de IDs |
| M14 | [Media](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-phone-numbers/media) | Upload/download, expiração e limites por formato |
| M15 | [Audio messages](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/audio-messages) | Diferença entre áudio/voz, formato e codec |
| M16 | [Document messages](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/document-messages) | Tipos suportados e tratamento de arquivos |

A documentação de contas pode apresentar diferentes estágios de transição entre páginas. Registrar a versão/conta efetiva e preservar compatibilidade documentada; não aplicar migração obrigatória por inferência. Campos novos/desconhecidos não podem causar perda do evento.

## Evolution

| ID | Fonte primária | Uso na engenharia |
|---|---|---|
| E01 | [Cloud API oficial](https://docs.evolutionfoundation.com.br/evolution-api/integrations/cloudapi) | Configuração do modo WHATSAPP-BUSINESS |
| E02 | [Create Template](https://docs.evolutionfoundation.com.br/evolution-api/create-template) | Capacidade documentada de criação |
| E03 | [Edit Template](https://docs.evolutionfoundation.com.br/evolution-api/edit-template) | Capacidade documentada de edição |
| E04 | [Send Template](https://docs.evolutionfoundation.com.br/evolution-api/send-template-message) | Rota documentada; exemplo precisa ser confrontado ao contrato real |
| E05 | [Releases](https://github.com/evolution-foundation/evolution-api/releases) | Mudanças/versões, sem homologação automática |
| E06 | [Business adapter — tag 2.3.8](https://github.com/evolution-foundation/evolution-api/blob/2.3.8/src/api/integrations/channel/meta/whatsapp.business.service.ts) | Inspeção estática de operações, IDs, lotes e limitações por modo |
| E07 | [Template service — tag 2.3.8](https://github.com/evolution-foundation/evolution-api/blob/2.3.8/src/api/services/template.service.ts) | Inspeção estática de CRUD e paginação |
| E08 | [Meta router — tag 2.3.8](https://github.com/evolution-foundation/evolution-api/blob/2.3.8/src/api/integrations/channel/meta/meta.router.ts) | Verificação do ingresso; proteção global ainda precisa ser homologada |
| E09 | [Meta controller — tag 2.3.8](https://github.com/evolution-foundation/evolution-api/blob/2.3.8/src/api/integrations/channel/meta/meta.controller.ts) | Caminhos de templates/eventos |
| E10 | [Webhook controller — tag 2.3.8](https://github.com/evolution-foundation/evolution-api/blob/2.3.8/src/api/integrations/event/webhook/webhook.controller.ts) | Inspeção de callback e autenticação |

A tag 2.3.8 foi uma referência de inspeção, não uma versão escolhida ou certificada. Uma documentação que reúne operações de vários modos não prova paridade no modo oficial. O registro do contrato detalha as observações e os testes faltantes.

## Stack e contexto Claude

- [TypeORM — MariaDB/MySQL](https://typeorm.io/docs/drivers/mysql/): suporte de driver; não significa migrations e SQL automaticamente portáveis.
- [Anthropic — instruções, skills e subagentes](https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more): organização do contexto do agente. A eficácia destas instruções depende de execução e revisão; o pacote não foi executado no Claude Code nesta revisão.

## Fontes internas

Base auditada: commit `ae7814f65f41e6786cfcc9044d916485d909e64e`, 42 arquivos de engenharia. Foram lidos produto, arquitetura, dados, API, integração, roadmap, segurança, testes, estado, agentes/regras/skills e entradas do Claude. A existência de documentação é evidência apenas de especificação.
