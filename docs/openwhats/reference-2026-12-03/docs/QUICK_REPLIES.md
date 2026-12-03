> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../../CLAUDE_CONTEXT.md).

# Mensagens predefinidas e respostas prontas

Especificação do módulo interno `quick_replies`; implementação pendente. Resposta pronta, template Meta e botão interativo de resposta são conceitos distintos. A resposta pronta insere conteúdo no compositor, e só envia após a ação do atendente ou regra de automação explicitamente configurada.

## Cadastro e permissões

Campos: id, tenant, título, atalho, categoria, texto, variáveis permitidas, lista ordenada de anexos, visibilidade, autor, versão, ativo e datas. Visibilidade: pessoal (dono), equipe (membros autorizados) ou empresa (membros habilitados). Admin/supervisor gerenciam o catálogo comum; atendente gerencia o pessoal e usa o que estiver autorizado. Não permitir publicação de resposta pessoal para toda a empresa sem permissão.

Atalhos como `/saudacao`, `/horario` e `/documentos` funcionam com busca por nome/conteúdo/categoria. Unicidade do atalho é por escopo e dono. Se houver colisão entre pessoal/equipe/empresa, mostrar as opções identificadas; nunca escolher silenciosamente uma mensagem diferente. Desativar preserva versão e histórico. Alterações em anexo/variáveis geram revisão.

## Uso no atendimento

1. Selecionar resposta ou digitar atalho; carregar apenas conteúdo autorizado.
2. Resolver variáveis de uma lista permitida (por exemplo nome do contato, atendente, empresa, referência do negócio). Não executar código, SQL, expressões ou templates arbitrários enviados por usuário.
3. Campo ausente exige preenchimento ou retirada explícita; não enviar `{{variavel}}` nem inventar dados. Se houver mais de um negócio, pedir seleção no compositor.
4. Exibir texto e anexos para revisão. Permitir alteração pontual sem modificar a resposta salva.
5. Na confirmação, registrar snapshot do conteúdo, versão da resposta e autor real; enviar pelo mesmo fluxo de outbox/política das outras mensagens.

Texto + anexos pode gerar múltiplas mensagens do provedor: manter ordem, IDs individuais e agrupamento interno. Falha parcial deve indicar quais itens foram enviados; repetir apenas o item com falha definitiva, sem reenviar os aceitos/incertos. Um atalho nunca autoriza troca de número.

## Janela e automação

Fora da janela válida, bloquear o envio livre originado da resposta pronta e oferecer seleção de um template aprovado compatível. Não converter silenciosamente texto em template. Anexos privados precisam de verificação de acesso a cada envio. Respostas de ausência/boas-vindas automáticas são regras próprias com horário, frequência, autor do sistema e limites; não são disparadas por echoes ou importações históricas.

## Aceite

- AC-11 a AC-13 em [ACCEPTANCE.md](ACCEPTANCE.md).
- Isolamento por tenant e visibilidade, incluindo acesso por ID direto, busca, mídia e uso em job.
- Atalho selecionado insere o texto correto; variável vazia bloqueia a confirmação; edição pontual não altera o catálogo.
- Resposta desativada não pode ser usada por uma aba desatualizada; o conteúdo já enviado permanece no histórico.
- Janela expirada e opt-out impedem envio também quando a mensagem nasceu de um atalho.

Referência da regra externa: [Meta — mensagens de serviço e janela](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/send-messages). O desenho do catálogo e seus controles é uma decisão do OpenWhats.
