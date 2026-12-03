> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../../CLAUDE_CONTEXT.md).

# Integração oficial — transporte e gestão

Ler [PROVIDER_CONTRACT.md](PROVIDER_CONTRACT.md), [META_CONNECTOR.md](META_CONNECTOR.md), [TEMPLATES.md](TEMPLATES.md) e [COEXISTENCE.md](COEXISTENCE.md). O contrato documentado ainda não é homologação. Evolution permanece o transporte pretendido; complementação oficial de gestão fica sujeita à decisão do [ADR 0002](adr/0002-meta-management.md).

## Contratos internos propostos

| Interface | Operações conceituais |
|---|---|
| `MessagingProvider` | capabilities, validateConnection, getHealth, sendText, sendMedia, sendTemplate, fetchMedia, normalizeWebhook |
| `MetaOnboardingProvider` | startSession, completeSession, validateAssets, configureSubscriptions, diagnose, reauthorize, disconnect |
| `TemplateManagementProvider` | listPage, get, create, submitRevision, edit, delete, uploadSample, sync, normalizeTemplateEvent |

Não são nomes/rotas externas confirmadas. Alguns passos podem compor uma mesma chamada remota; o adaptador deve seguir o contrato comprovado. Operação administrativa ou de leitura não implica permissão para enviar. `capabilities` descreve modo, direção e versão, com evidência de homologação e motivo de bloqueio.

Resultado de saída distingue aceite com ID externo, falha definitiva, falha recuperável comprovada e resultado incerto. IDs são opacos; um destinatário pode ser PHONE ou BSUID com seu escopo autorizado. Fake providers devem reproduzir essas variantes, inclusive UNKNOWN, lote, echo, template pausado e mídia expirada.

## Entrada

1. Validar a origem na fronteira real: Meta exige challenge e assinatura do POST no corpo original. Se Evolution for o ingresso, comprovar proteção própria ou proxy; se for o gateway OpenWhats, validar e persistir antes de encaminhar. Tráfego interno não pode permitir contornar o ingresso autenticado.
2. Autenticar também Evolution→OpenWhats, incluindo o callback usado por templates; não verificar assinatura Meta sobre JSON transformado nem confiar em tenant vindo do payload.
3. Persistir envelope/itens duravelmente antes de ACK, com limites de recursos e retenção. O processamento de um lote deve percorrer todos os entries/changes/messages/status. Mapear cada item à conta/canal/tenant corretos no servidor.
4. Normalizar e deduplicar por identidade externa canônica/escopo/evento. Resolver aliases PHONE/BSUID comprovados para contato canônico antes de reservar a conversa ativa. Mesma pessoa por dois aliases não abre dois atendimentos; identidades sem prova não são unidas.
5. Transação aplica contato/conversa/mensagem/evento e outbox. Status pode chegar antes da mensagem; guardar e correlacionar depois, sem descartar silenciosamente ou rebaixar estado já confirmado.
6. Worker coleta mídia com limites e segurança; notifica a UI apenas por salas autorizadas. Eventos desconhecidos são preservados/quarentenados com métrica, sem derrubar outros itens.

O OpenWhats não pode recuperar algo que o intermediário descartou antes de sua inbox. A homologação conta itens da fronteira Meta até o banco, incluindo lote, crash e replay. A decisão de usar ingresso complementar é explícita; cada família de eventos tem dono e correlação documentados.

## Saída

No pedido e novamente no worker, validar: identidade/tenant, membro e permissões atuais, canal pronto, número/ativo e `channel_generation` imutáveis do pedido, destinatário e escopo, opt-out/consentimento, janela, elegibilidade e versão do template, mídia pronta, limites e quotas.

Pedido e intenção de outbox são transacionais; o dispatcher publica na fila. Não manter HTTP externo dentro de transação longa. `202` não significa entregue. Retry usa backoff/jitter apenas quando o contrato prova segurança de repetição. Timeout depois de possível aceite fica UNKNOWN e exige reconciliação; jamais reenviar por outro provedor automaticamente.

Trocar de tenant no navegador não altera o tenant do job. Reautorizar mesmo canal não autoriza usar outro número; ativo incompatível bloqueia pedidos antigos e exige novo canal. Guardar tentativa e snapshot do conteúdo revisado. Se um template foi editado/pausado depois do pedido, não enviar outra versão silenciosamente.

Mensagens livres dependem da janela vigente; templates aprovados continuam sujeitos à política, capacidade e destinatário. Conferir as regras Meta da versão sem confundir janela com preço. O produto não implementa chamadas nesta entrega; não inventar eventos de chamada para liberar uma janela.

## Coexistence e históricos

O mesmo número em Coexistence tem um canal. Evento de mensagem enviada no aplicativo/eco atualiza histórico, não cria pedido de saída. Preservar origem móvel sem inventar autor. Duplicidade entre caminhos converge pelo ID/escopo da mensagem, e não pelo nome do transporte.

Importação consentida usa job próprio e proveniência. Não tratar data de ingestão como nova mensagem do cliente; import/echo não abre janela, não cria respostas automáticas e não duplica contato por falta de telefone. Sincronização e disponibilidade histórica são capacidades separadas, condicionadas aos critérios de COEXISTENCE.

## Templates e mídia

Gestão por conta de mensageria com catálogo paginado, revisões e atualizações externas; enviar pelo canal escolhido sem duplicar cadastro remoto por número. Callback, polling/reconciliação e origem de cada evento precisam de autenticação e dedup.

Mídia passa por MIME real, limites, quarentena, conversão quando necessária e storage privado. URLs externas curtas não são armazenamento permanente. Mídia de amostra para template tem fluxo distinto de upload normal. Detalhes em MEDIA e TEMPLATES.

## Observabilidade e gate

Logs redigidos em todas as camadas; métricas de recebidos/persistidos/processados, backlog, eventos não reconhecidos, jobs UNKNOWN, falhas por canal e atraso de sincronização. Falha relevante aparece na UI com motivo seguro. Replay de DLQ é rastreado e idempotente; nunca equivale a autorizar reenvio externo indiscriminado.

Antes de testes reais, fechar versão e contrato, garantir política ativa e usar conta/números autorizados. Não liberar o modo correspondente enquanto os requisitos obrigatórios permanecerem bloqueados. Testes fake/fixtures e testes reais são evidências diferentes.
