> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../../CLAUDE_CONTEXT.md).

# Templates oficiais e mensagens predefinidas

Especificação revisada em 03/12/2026. Requisitos a implementar e homologar; não representa um módulo já funcional. As operações Meta devem seguir a versão registrada em `PROVIDER_CONTRACT.md`.

## Separação dos recursos

| Recurso | Responsabilidade | Regra de uso |
|---|---|---|
| Template oficial | Conta de mensageria Meta, com gestão pelo OpenWhats | Sujeito à revisão, status e políticas da Meta |
| Resposta pronta | Biblioteca interna do CRM | Preenche texto/anexo no compositor; segue as regras normais de envio |
| Botão de resposta rápida | Componente de uma mensagem interativa/template | Exibe uma opção ao destinatário; não é a biblioteca interna do atendente |

Salvar uma resposta pronta não a transforma em template aprovado. Fora da janela aplicável, texto livre salvo continua bloqueado. Não prometer sincronização automática das respostas rápidas existentes no aplicativo WhatsApp Business.

## Arquitetura e escopo de conta

Manter a Evolution como transporte de mensagens. Para administrar templates, utilizar as operações da Evolution quando forem comprovadas na versão escolhida. Se a cobertura administrativa for insuficiente, registrar ADR para um adaptador complementar da API oficial Meta. Não pressupor ausência de recursos da Evolution nem recorrer a integração não oficial.

Separar contratos internos de transporte e gestão: `MessagingProvider.sendTemplate` e `TemplateManagementProvider` para listar, obter, criar, editar, excluir, enviar amostra e normalizar atualizações. Esses nomes são interfaces propostas do OpenWhats, não endpoints externos confirmados.

Templates pertencem à conta de mensageria correspondente, relacionada aos números/canais autorizados. Identidade persistida: tenant, conta, ID externo, nome e idioma; não usar somente nome como chave. Permissões separadas: visualizar, usar, administrar e excluir. Listagem paginada e sincronização não podem copiar templates de outro tenant.

## Ciclo completo de gestão

1. **Rascunho:** criar título interno, nome Meta, categoria, idioma, formato de parâmetros e componentes. Mostrar prévia e validar limites conforme versão/capacidade, sem prometer aceitação pela Meta.
2. **Conteúdo:** editar corpo, cabeçalho, rodapé e botões suportados. Variáveis têm tipo, origem permitida e exemplo sintético. Bloquear variável ausente ou fora de ordem; não avaliar expressões arbitrárias fornecidas pelo usuário.
3. **Amostras:** para cabeçalho de mídia, executar o fluxo de upload de amostra exigido pela API Meta e guardar o handle aplicável. Distinguir amostra de revisão, arquivo local e mídia efetivamente enviada. Não reutilizar um identificador de outro fluxo por semelhança de nome.
4. **Submissão:** administrador revisa a prévia e envia. Persistir a operação, resposta e ID externo com idempotência interna. Timeout depois de possível criação exige reconciliação, evitando templates duplicados.
5. **Acompanhamento:** sincronizar status, categoria, componentes, motivo de rejeição e qualidade disponíveis. Usar webhooks assinados e reconciliação periódica paginada, incluindo mudanças feitas no WhatsApp Manager. Exibir última sincronização e erro sanitizado.
6. **Correção/edição:** habilitar apenas operações elegíveis no estado e versão atuais. Edição pode provocar nova revisão; nunca manter indicação local de aprovado sem conferir o resultado. Expor motivo de rejeição e caminho de correção; quando recurso de contestação não estiver homologado na API, apresentar acesso ao Manager.
7. **Exclusão:** informar conta, nome, idioma e alcance exato. A API pode excluir todos os idiomas por nome ou uma versão específica por ID e parâmetros exigidos. Não confundir arquivar localmente com excluir na Meta. Bloquear novas automações/envios associados e preservar snapshots históricos.

Estados locais de rascunho/submissão são distintos dos estados externos. Guardar o valor externo e o normalizado; tratar novos valores sem falha do consumidor. Exibir, conforme recebidos, pendência, aprovação, rejeição, pausa, desabilitação, recurso, arquivamento e exclusão. Limites, qualidade e categoria são fatos sincronizados; não há garantia de aprovação ou de entrega por estar aprovado.

## Composição e envio

O atendente escolhe conta/canal, template elegível e idioma, preenche parâmetros e vê a prévia renderizada. O backend valida dados, vínculo do destinatário, consentimento/opt-out, capacidade do canal e restrições vigentes.

Na criação do pedido, guardar um snapshot imutável do nome/ID, idioma, componentes, parâmetros renderizados, versão local, referência de mídia e autor. Atualizar ou excluir o cadastro posteriormente não deve reescrever a mensagem histórica. Proteger os dados do snapshot como conteúdo de conversa e aplicar a política de retenção.

O worker deve revalidar **imediatamente antes do envio** o estado do canal, permissões, opt-out, estado/versão do template, parâmetros e janela pertinente. Janela expirada não autoriza converter silenciosamente uma resposta pronta em template. Template suspenso ou alterado após enfileiramento deve bloquear o job com motivo acionável; não enviar conteúdo diferente do revisado. Preservar estado `UNKNOWN` em timeout ambíguo e reconciliar sem retry cego.

Confirmar a regra de janela pela documentação e pelos eventos efetivamente suportados. Mensagens importadas de histórico não contam como nova interação. Reabrir atendimento, trocar etapa ou enviar template não deve, por si só, abrir uma janela livre no CRM. Não confundir a janela de atendimento com as regras de preço.

## Biblioteca de respostas prontas

O contrato canônico está em [QUICK_REPLIES.md](QUICK_REPLIES.md). Resposta pronta preenche um compositor revisável; o atendente decide enviar e as mesmas regras de janela, mídia e acesso continuam válidas. Os campos do catálogo, conflitos de atalhos e permissões são definidos somente naquele documento.

## Critérios de aceite

1. Criar rascunho com idioma, parâmetros e mídia de exemplo; submissão gera registro externo e a tela acompanha aprovação/rejeição sem marcação manual fictícia.
2. Template alterado ou pausado no Manager é reconciliado; job enfileirado antes da mudança não envia conteúdo inválido ou desatualizado.
3. Editar respeita elegibilidade; excluir apenas um idioma preserva os demais quando solicitado, e exclusão por nome exige mostrar seu alcance real.
4. Nome igual em outra conta/tenant não causa colisão; usuário sem permissão administrativa pode usar somente templates autorizados, sem editá-los.
5. Prévia e snapshot preservam parâmetros/idioma da mensagem enviada; alteração posterior do template não modifica histórico.
6. Resposta pronta com atalho/anexo funciona dentro da janela; fora dela, continua bloqueada e não é anunciada como template aprovado.
7. Webhook repetido e consulta de reconciliação não criam duplicidade; erro de permissão, limite e timeout de submissão resultam em estado recuperável e auditado.
8. Teste ponta a ponta autorizado cobre criar, sincronizar, enviar, editar e excluir, com evidências da versão/capacidades. Se alguma operação não estiver comprovada, o módulo não recebe o aceite de gestão completa.

## Referências primárias consultadas

- [Fundamentos dos templates](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/overview)
- [API de criação, consulta, edição e exclusão](https://developers.facebook.com/documentation/business-messaging/whatsapp/reference/whatsapp-business-account/message-template-api)
- [Revisão e rejeição](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-review)
- [Webhooks de templates e conta](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/overview)
- [Mensagens de serviço e janela de atendimento](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/send-messages)
- [Evolução das contas e escopo dos templates](https://developers.facebook.com/documentation/business-messaging/whatsapp/account-model-evolution/)
