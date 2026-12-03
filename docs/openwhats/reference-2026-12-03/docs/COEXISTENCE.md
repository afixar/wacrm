> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../../CLAUDE_CONTEXT.md).

# WhatsApp Business no aparelho e OpenWhats

Especificação revisada em 03/12/2026. Requisito adicional para desenvolvimento e homologação; não afirma que a versão instalada da Evolution já entregue Coexistence. Abrange o aplicativo **WhatsApp Business**, quando elegível ao fluxo oficial Meta. Não inclui conexão do WhatsApp Messenger pessoal por sessão web ou Baileys.

## Modalidade por canal

| Modalidade interna | Comportamento esperado |
|---|---|
| `CLOUD_API` | Atendimento pela integração oficial, sem pressupor continuidade do número no aplicativo móvel |
| `COEXISTENCE` | Mesmo número elegível no WhatsApp Business e na Cloud API, com sincronização oficial homologada |

O administrador escolhe a modalidade durante o processo de conexão. O backend verifica os ativos, fluxo e capacidades efetivamente disponíveis. Falha de elegibilidade não autoriza migrar o número, excluir a conta do aplicativo ou ativar outro método automaticamente.

## Onboarding e elegibilidade

Usar o fluxo específico de onboarding de usuários do WhatsApp Business, na versão documentada e compatível com o app Meta e o adaptador. A referência consultada aponta Embedded Signup v4. Aplicar as validações de sessão, origem, permissões e tokens de [META_CONNECTOR.md](META_CONNECTOR.md).

Confirmar elegibilidade do número, conta, aplicativo e parceiro, além das subscriptions necessárias. Concluir as etapas próprias do fluxo; não executar registro de número novo sobre um número que o onboarding de Coexistence já registrou. Informar ao administrador as restrições retornadas e as ações oficiais disponíveis.

Antes de declarar o canal pronto, a matriz de capacidades deve comprovar: recebimento de mensagens, envio oficial, eventos de mensagens originadas no aplicativo, status e, se oferecida ao cliente, sincronização de contatos/histórico. Fixar versão/tag da Evolution, versão Graph e fixtures utilizadas. Proibir uso de sessão web não oficial como substituição de uma capacidade ausente.

Se a Evolution descartar echoes, histórico ou campos necessários, a capacidade correspondente permanece **bloqueada**. O produto não pode anunciar sincronização completa nesse estado. Correção do adaptador ou ingresso complementar diretamente pela Meta exige ADR e nova homologação; não duplicar o envio de mensagens nos dois caminhos.

## Mensagens e origem

O aplicativo e o CRM não criam dois canais para o mesmo número em Coexistence. Seus eventos alimentam o mesmo canal lógico e a mesma conversa corrente desse canal/contato. A caixa de entrada permite filtrar canal/modalidade; não exige caixas distintas por tecnologia. Dois números empresariais são dois canais e mantêm conversas distintas, mesmo quando associados com segurança ao mesmo contato dentro do tenant. Funil e etapa comercial pertencem ao negócio/CRM e são independentes da modalidade de conexão.

Mensagens enviadas pelo aparelho devem aparecer no histórico como originadas no **WhatsApp Business/app**, quando recebidas pelo evento oficial correspondente. Não atribuir essas mensagens a um atendente nominal do OpenWhats sem evidência de identidade que permita essa associação.

Mensagens enviadas pelo CRM guardam usuário/automação responsável. Sua exibição no aplicativo segue o comportamento oficial do fluxo e deve ser validada. Registrar origem (`CRM`, `BUSINESS_APP`, `CUSTOMER`, `HISTORY_IMPORT`), ID externo, escopo do ativo, data do provedor e data de ingestão. Origem e direção são campos distintos.

O echo de mensagem originada no app ou no CRM é confirmação/sincronização; **não é uma instrução de reenvio**. Ele não abre janela de atendimento, não conta como nova mensagem do cliente e não dispara automações de entrada. Correlacionar pelo ID externo e escopo canônico da integração/ativo, considerando o tenant; eventos equivalentes recebidos diretamente da Meta e pela Evolution devem convergir para a mesma mensagem. Não usar o nome do transporte como único critério de deduplicação.

Envios simultâneos pelo aplicativo e pelo CRM podem ser duas mensagens legítimas com IDs diferentes; não descartá-las só por terem o mesmo texto. Preservar ambas, ordenar de maneira estável e avisar o atendente quando detectar atividade externa relevante. Locks e atribuição de atendimentos do CRM não bloqueiam automaticamente o uso do aplicativo. Não alegar exclusividade de atendimento no aparelho.

As regras de envio via Cloud API continuam aplicáveis ao CRM. O envio pelo aparelho não serve para contornar uma janela expirada no backend. Reavaliar janela, permissões, opt-out e capacidades antes de despachar cada job.

## Histórico anterior e sincronização inicial

Histórico anterior depende de consentimento, elegibilidade e execução do procedimento oficial. Oferecer escolha explícita e indicar andamento, falhas, cobertura e data inicial realmente recuperada. Recusar consentimento não deve produzir uma confirmação fictícia de importação.

Como referência de planejamento, a documentação consultada descreve até **180 dias de mensagens individuais**, com tratamento separado da mídia histórica recente, citado em **14 dias**, e condições de sincronização após onboarding. Esses limites devem ser reconfirmados na versão/conta e não constituem promessa universal de recuperação. Não prometer grupos, todos os anexos antigos ou conversas apagadas.

Persistir o estado da solicitação e identificadores de sincronização; processar fases/lotes assincronamente, com deduplicação e retomada conforme a API permitir. Mostrar mídia indisponível de forma explícita. Não repetir uma operação externa de execução única depois de timeout sem verificar seu resultado.

Mensagens importadas preservam data e origem histórica. Não abrem janela, não criam notificações de nova conversa em massa, não reexecutam distribuição, SLA atual, automações de entrada ou campanhas. Uma mensagem já recebida pelo fluxo em tempo real não deve ser duplicada pela importação.

## Desconexão e perda de acesso

Reagir aos eventos oficiais de revogação/offboarding e falhas de permissão. Suspender novos envios e indicar reautorização necessária. Desconectar o canal no OpenWhats não apaga o histórico já armazenado nem autoriza excluir a conta móvel. Retenção e exclusão de dados seguem políticas próprias do CRM.

Reautorizar exige conferir o mesmo tenant, ativos e número antes de retomar. Não presumir que uma reconexão recuperará todos os eventos perdidos; informar a lacuna quando não houver mecanismo homologado de recuperação.

## Critérios de aceite

1. Número de teste elegível conclui onboarding específico e mantém o aplicativo utilizável; número inelegível mostra bloqueio sem migração ou exclusão automática.
2. Mensagem enviada no WhatsApp Business chega ao cliente e aparece uma vez no CRM, identificada como origem móvel sem inventar um autor nominal.
3. Mensagem enviada no CRM chega ao cliente e sincroniza conforme o comportamento oficial homologado; echoes não provocam reenvio nem nova janela.
4. Eventos duplicados, fora de ordem e vindos de dois transportes convergem pelo ID/escopo no mesmo canal/conversa; envios simultâneos distintos pelo app e CRM são preservados. Dois números mantêm conversas distintas sem duplicar indevidamente o contato.
5. Histórico consentido registra cobertura real e andamento; conteúdo importado não dispara janela, distribuição, notificações ou automações de nova mensagem.
6. Sem consentimento, com mídia histórica indisponível ou com evento não suportado pelo adaptador, a interface informa a limitação e não declara sincronização completa.
7. Revogação suspende envios, conserva o histórico do CRM e exige revalidação dos ativos na reconexão.
8. Contrato contém versão, fixtures e evidências de teste real autorizado para os dois sentidos e para importação quando oferecida. Mock ou suporte genérico a Cloud API não contam como homologação de Coexistence.

## Referências primárias consultadas

- [Onboarding de usuários do WhatsApp Business / Coexistence](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/onboarding-business-app-users)
- [Embedded Signup v4](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/version-4)
- [Eventos e subscriptions de webhook](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/overview)
- [Mensagens de serviço e janela](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/send-messages)
