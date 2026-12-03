> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../../CLAUDE_CONTEXT.md).

# Contrato canônico Meta / Evolution — revisão 2

Data da revisão documental: 03/12/2026. **Contrato operacional ainda não homologado.** Fonte alternativa com hífen apenas aponta para este arquivo. Não copiar payloads da documentação como se já tivessem sido executados.

## Estado e evidência

- Documentação oficial da Evolution consultada para Cloud API, templates e eventos.
- Código público da tag `2.3.8` usado como referência de inspeção estática; não foi instalada, selecionada ou certificada para o OpenWhats.
- Nenhuma chamada real de onboarding, envio, gestão de template, importação ou Coexistence foi executada.
- Campos de versão/infra definitivos continuam pendentes. Ser release estável/recente não elimina a necessidade de homologação.

Estados de evidência: `DOCUMENTADO`, `CODIGO_INSPECIONADO`, `FIXTURE_VALIDADA`, `TESTE_REAL_APROVADO`, `BLOQUEADO`. Os dois primeiros não equivalem aos dois últimos. Toda capability inclui modo (`CLOUD_API`/`COEXISTENCE`), operação, direção, versão, evidência e data.

## Matriz preliminar

| Operação | Evidência disponível | Falta comprovar no OpenWhats |
|---|---|---|
| Instância oficial com ativos Meta | Guia documenta WHATSAPP-BUSINESS e configuração por token/IDs | Tipos de ID corretos, permissões, subscriptions, credencial e vínculo tenant |
| Embedded Signup | Fluxo documentado pela Meta | Implementação OpenWhats, versão do fluxo, conta/app, troca backend e provisionamento coerente |
| Texto, áudio, imagem, documento e vídeo | Handlers/caminhos de envio presentes no adaptador inspecionado | Toda cadeia por tipo/direção, limite/codec, download, status e persistência |
| Template: criar/listar/editar/excluir | Documentação e serviço de templates na tag inspecionada | CRUD real, ID/idioma, paginação, mídia de amostra, permissões e reconciliação |
| Template: enviar | Método inspecionado usa nome, idioma e componentes | Contrato real: exemplo de send-template na documentação contém estrutura de texto incompatível com esse método |
| Status de template | Caminho de callback identificado | Template criado no Manager, callback protegido, categoria/qualidade e sincronização periódica |
| Mensagem respondida, contato/localização/reação/botões/listas | Métodos identificados em código/documentação | Compatibilidade exata de cada direção/componente antes de expor na UI |
| Leitura, arquivamento, etiquetas locais | Estado de domínio do próprio OpenWhats | Não confundir com endpoints remotos indisponíveis em parte do adaptador inspecionado |
| BSUID/destinatário sem telefone | Documentado atualmente pela Meta; no caminho examinado da tag há normalização numérica de destinatário | Entrada/saída/status preservando identificador opaco; é gate obrigatório da versão efetiva |
| Coexistence: mesmo número no aparelho | Fluxo oficial documentado pela Meta | Suporte de eventos/echoes no caminho efetivo, ambos sentidos, elegibilidade e AC-31/32/33/35 |
| Histórico anterior consentido | Fluxo específico documentado pela Meta | Eventos, progresso, limites, dedup e AC-34 quando oferecido; não é consulta universal de históricos |
| Grupos/chamadas/presença/enquete/edição remota/figurinhas de saída | Cobertura varia por modo; vários métodos da tag oficial examinada não implementam essas operações | Fora da primeira entrega; não usar suporte Baileys como evidência de suporte oficial |

A interface deve distinguir indisponibilidade de uma capacidade opcional de bloqueio de um requisito obrigatório. Não ocultar um requisito solicitado e chamar o produto de completo.

## Observações de inspeção que exigem teste

1. **Payloads e documentação:** o exemplo público de envio de template mostra campos de texto; o método inspecionado trabalha com template. A página de edição e o DTO também precisam ser confrontados. Fixar contratos por tag, nunca pela aparência da documentação gerada.
2. **Fronteira Meta:** a rota GET examinada verifica o token de challenge; o POST examinado não mostra HMAC na própria rota. Verificar middlewares/proxy da implantação. Se proteção global não existir, corrigir antes de exposição pública. GET validado não comprova autenticidade de POST.
3. **Callbacks de template:** o controlador examinado consulta um template previamente registrado e usa um callback próprio, distinto do fluxo geral de webhook. Comprovar autenticação também nesse caminho e atualização de templates criados externamente. Não presumir herança dos headers/JWT da configuração geral.
4. **Lotes e ordem:** há acessos ao primeiro entry/change/message e tratamento que depende de registros anteriores. Exercitar todos os itens, status antes da mensagem e mensagens de contas diferentes no lote; verificar o comportamento efetivo antes do ingresso do CRM.
5. **Paginação e logs:** o serviço de templates inspecionado não comprova varredura automática de todas as páginas. Conferir paginação, templates externos e redigir logs também no intermediário.
6. **Identidade e coexistência:** a inspeção não comprovou preservação integral de BSUID, echoes e histórico desse fluxo. A instalação efetiva pode ter correções; exigir evidência sem generalizar a limitação da tag para toda a Evolution ou para a Meta.

Estas observações são de revisão estática localizada, não resultados de pentest ou defeitos reproduzidos em uma implantação. Referências de código/URLs estão em [SOURCES.md](SOURCES.md), E06–E10.

## Registro a preencher no spike e na homologação

| Campo | Valor atual |
|---|---|
| Evolution tag, commit e imagem/digest escolhidos | PENDENTE |
| Modo oficial, conta/app e ambiente de teste | PENDENTE |
| Graph API e Embedded Signup adotados | PENDENTE; verificar documentação vigente, sem exemplos legados |
| Licença, ativação e dependências operacionais da versão | PENDENTE |
| Dono/ingresso canônico de cada família de evento | PENDENTE |
| Proteção Meta→ingresso e Evolution→OpenWhats, inclusive templates | PENDENTE |
| Metas de timeout/limites/retry e resultado incerto | PENDENTE de contrato executado |
| Suporte real a BSUID e todos os itens de lote | PENDENTE, bloqueador de liberação |
| Suporte a Coexistence/echoes | PENDENTE, bloqueador da modalidade |
| Estratégia de histórico consentido | PENDENTE; só anunciar quando homologada |

Para cada operação registrar método/rota **externa confirmada**, headers sem valor secreto, request/response sanitizados, schema, códigos/erros, capacidade de retry/reconciliação, paginação, fixtures e teste real. Não confundir as rotas propostas em API.md com rotas da Evolution/Meta.

## Bloqueadores e saída do gate

A seleção documental começa na fase 0. A primeira homologação ocorre na fase 2, com política de envio ativa; Coexistence fecha aceites próprios antes da promessa de uso no aparelho. Gate bloqueia se: evento não é autenticado, parte do lote/ID necessário é perdida, capacidade obrigatória é ausente, template externo não é gerenciável/sincronizável ou remetente muda após reconexão.

Resolver por versão corrigida, ajuste controlado no adaptador/ingresso ou complemento oficial com ADR. Não efetuar fallback de envio depois de timeout, não manter duas rotas ativas para a mesma saída e não mudar para conexão não oficial. Evidências finais mapeiam AC-01 a AC-40 e os recursos da matriz.

## Fontes principais

- [Evolution — modo oficial](https://docs.evolutionfoundation.com.br/evolution-api/integrations/cloudapi)
- [Evolution — criar template](https://docs.evolutionfoundation.com.br/evolution-api/create-template)
- [Evolution — editar template](https://docs.evolutionfoundation.com.br/evolution-api/edit-template)
- [Evolution — enviar template](https://docs.evolutionfoundation.com.br/evolution-api/send-template-message)
- [Evolution — releases](https://github.com/evolution-foundation/evolution-api/releases)
- [Meta — BSUID](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-scoped-user-ids)
- [Meta — Coexistence](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/onboarding-business-app-users)
