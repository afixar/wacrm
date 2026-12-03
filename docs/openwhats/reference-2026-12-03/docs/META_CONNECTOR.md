> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../../CLAUDE_CONTEXT.md).

# Conector oficial Meta

Especificação revisada em 03/12/2026. Este documento define comportamento a implementar; não comprova integração, credenciais, aprovação da Meta ou homologação da Evolution.

## Escopo e responsabilidades

O transporte de mensagens permanece na Evolution API, exclusivamente em modo oficial Cloud API. O OpenWhats administra a conexão, autorizações, identidade das empresas, histórico e regras de atendimento. Cada recurso deve constar na matriz de capacidades de `PROVIDER_CONTRACT.md`, com versão e evidência.

Há dois modos oficiais de conexão:

| Modo | Uso previsto | Entrega exigida |
|---|---|---|
| Configuração manual administrativa | Instalação própria/estudo com ativos Meta já disponíveis | Validar IDs, acesso aos ativos, token apropriado, instância oficial, subscriptions e saúde |
| Embedded Signup | Cliente conecta seus ativos Meta a partir do OpenWhats | Executar onboarding, trocar código no backend, configurar ativos/subscriptions e concluir diagnóstico |

Os modos compartilham o mesmo processo de validação. Preencher um token ou concluir o login não torna o canal operacional. API key da Evolution, token Meta, segredo do app e segredo do webhook são credenciais distintas.

Separadamente do método de configuração, cada canal declara sua modalidade operacional: `CLOUD_API` ou `COEXISTENCE`. A segunda permite manter o WhatsApp Business no aparelho com o mesmo número, quando elegível e homologado, pelo fluxo oficial específico descrito em [COEXISTENCE.md](COEXISTENCE.md). Não é conexão de WhatsApp pessoal, sessão WhatsApp Web nem fallback Baileys. A modalidade não pode ser ativada apenas trocando um campo no cadastro.

## Fluxo de conexão

1. Administrador autorizado inicia uma sessão vinculada ao usuário, tenant e canal pretendido. A sessão possui expiração, proteção contra repetição e correlação de uso único.
2. No modo manual, o backend valida os identificadores e a autorização sobre os ativos. Nunca aceitar somente a declaração do navegador de que uma conta pertence à empresa.
3. No Embedded Signup, usar a configuração e SDK documentados para a versão selecionada. A documentação consultada aponta v4; confirmar compatibilidade da instalação, do app e do adaptador antes de implementar. Não reutilizar exemplos legados sem conferir a versão.
4. Validar origem e formato dos eventos do SDK, correlacionar a sessão e trocar o código por token no servidor. Não transmitir tokens salvos ao frontend nem gravar códigos/segredos em logs, URLs de aplicação ou telemetria.
5. Resolver os ativos autorizados e armazenar suas relações: portfólio empresarial, conta de mensageria/WABA, número e identificadores adicionais documentados. Confirmar acesso e unicidade do vínculo interno por tenant.
6. Concluir as etapas de registro aplicáveis ao fluxo, assinatura dos webhooks e vínculo à instância oficial da Evolution. Coexistence tem requisitos próprios e não deve executar automaticamente o mesmo registro de um número novo.
7. Verificar permissões, restrições e necessidade de faturamento configurado na Meta. O painel informa o requisito pendente; o OpenWhats não aprova o app, libera contas ou promete gratuidade.
8. Executar diagnóstico técnico. Testes com mensagens reais somente em ambiente/números de teste autorizados. Exibir data, resultado e alcance do último diagnóstico, sem chamar uma simples consulta de saúde de teste ponta a ponta.

Para onboarding de terceiros, documentar o papel da AFIXAR/app na Meta, App Review e Advanced Access necessários. A documentação do fluxo Cloud API relaciona `whatsapp_business_management` e `whatsapp_business_messaging`; permissões adicionais dependem das operações selecionadas. O token adequado também depende de uso próprio ou de onboarding de clientes. Não usar token temporário de teste como credencial de produção.

## Estados e operação

Estados internos propostos: `DISCONNECTED`, `AUTHORIZING`, `SETUP_PENDING`, `READY`, `DEGRADED`, `REAUTH_REQUIRED`, `RESTRICTED`. Cada pendência tem código, mensagem sanitizada, data e ação permitida ao administrador.

`READY` exige evidências de credencial válida, acesso aos ativos corretos, permissões necessárias, instância oficial, subscriptions configuradas e requisitos externos conhecidos satisfeitos. A homologação ponta a ponta é um registro adicional, com resultado e data.

Revogação ou perda de acesso bloqueia novos envios e suspende jobs ainda não enviados. Reautorização valida novamente os ativos antes de retomar. Outro número exige novo canal, preservando o anterior; não substituir o remetente de conversas existentes. Cada pedido guarda `channel_generation` e os ativos de origem; mudança incompatível bloqueia despacho até reconciliação explícita. Jobs com resultado de envio incerto continuam em reconciliação; não podem ser reenviados cegamente. Desconectar um canal não apaga o histórico do CRM. Revogar subscriptions ou acessos externos deve atingir apenas os ativos dessa integração e ser uma ação administrativa explícita.

## Duas fronteiras de webhook

| Trecho | Requisito de confiança |
|---|---|
| Meta → endpoint de ingresso | HTTPS, desafio de verificação e validação de `X-Hub-Signature-256` sobre os bytes originais, com o segredo correto do app |
| Evolution → OpenWhats | Autenticação documentada e testada para a versão; se necessária, proteção em gateway privado/mTLS/proxy autenticado e credencial dedicada |

Se a Evolution receber e transformar eventos Meta, confirmar onde ocorre a validação original. Não validar a assinatura Meta contra um corpo transformado nem confiar em um header encaminhado sem prova da fronteira anterior. Ausência de proteção comprovada é bloqueador de ativação pública.

Definir um caminho canônico para cada família: mensagens/status, templates, conta e eventos opcionais de histórico. Se dois caminhos transportarem o mesmo evento, usar correlação e deduplicação persistente compartilhadas. Resolver tenant pelo vínculo de ativos mantido no servidor, nunca por um `tenant_id` recebido. Persistir antes do ACK; processar assincronamente; tratar duplicidade, eventos fora de ordem, formatos desconhecidos e limites de payload. Manter recuperação/reconciliação sem presumir uma API geral para reconsultar webhooks antigos.

## Modelo de contas e identidades

A documentação Meta descreve uma transição de contas e mantém compatibilidade de IDs em etapas. Registrar versão Graph, modo de onboarding e identificadores retornados; não presumir que todo ambiente já exige endpoints novos. Manter as diferenças no adaptador. Templates e subscriptions devem ser associados à conta de mensageria correspondente, com relação explícita aos canais autorizados.

Identidade de contato deve aceitar telefone opcional e identificadores externos opacos, incluindo BSUID quando recebido. Guardar o escopo empresarial/portfólio e tenant; username é dado de apresentação mutável, não chave estável. Não unir contatos de empresas distintas nem assumir que um BSUID serve em qualquer portfólio. Homologar entrada, saída e status sem telefone no adaptador Evolution; se a instalação não suportar essa capacidade, registrar o bloqueio real no contrato.

## Critérios de aceite

1. Conta de teste conectada por configuração manual alcança estado coerente; token válido sem acesso ao ativo ou com subscription ausente permanece pendente e não envia.
2. Embedded Signup valida sessão/origem e troca o código somente no backend; cancelamento, replay, código expirado e troca de tenant são rejeitados sem exposição de credenciais.
3. Eventos com assinatura/autenticação inválida são rejeitados em cada fronteira; um evento válido duplicado gera apenas um resultado de negócio.
4. Revogar o token interrompe novos envios; reautorizar outra conta por engano não substitui silenciosamente os vínculos existentes.
5. O mesmo usuário de duas empresas não consegue cruzar tokens, canais, subscriptions, sockets ou jobs entre tenants.
6. Mensagem e status sintéticos com BSUID e sem telefone são persistidos/correlacionados; envio real dessa identidade só recebe selo de homologação após teste autorizado no provedor escolhido.
7. Diagnóstico distingue configuração, recebimento e envio; falhas de faturamento, acesso, restrição e conexão aparecem de forma acionável.
8. O contrato registra versões, capacidades e resultado do teste ponta a ponta. Documentação ou mock aprovado não são reportados como integração real concluída.

## Referências primárias consultadas

- [Embedded Signup](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/overview)
- [Implementação do Embedded Signup](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/implementation)
- [Embedded Signup v4](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/version-4)
- [Tipos de token](https://developers.facebook.com/documentation/business-messaging/whatsapp/access-tokens)
- [Criação e validação do endpoint de webhook](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/create-webhook-endpoint)
- [Evolução do modelo de contas](https://developers.facebook.com/documentation/business-messaging/whatsapp/account-model-evolution/)
- [Business-scoped user IDs](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-scoped-user-ids)
- [Coexistence](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/onboarding-business-app-users)
