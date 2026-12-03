> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../../CLAUDE_CONTEXT.md).

# Produto e UX — escopo revisado

Revisão 2, 03/12/2026. Especificação para implementar, sem aplicação pronta. A matriz de escopo está em [FEATURE_MATRIX.md](FEATURE_MATRIX.md); os cenários estão em [ACCEPTANCE.md](ACCEPTANCE.md).

## Objetivo e organização do atendimento

CRM multiempresa de atendimento WhatsApp oficial, com conexão configurada dentro do OpenWhats. Uma caixa de entrada reúne os canais autorizados da empresa. Filtros por número, fila, equipe, responsável, etiquetas, não lidas, estado do atendimento e etapa do negócio. Nunca reunir empresas diferentes na mesma consulta de conteúdo.

| Conceito | Regra de produto |
|---|---|
| Empresa (tenant) | Fronteira de dados, membros, permissões e configurações |
| Conta Meta | Ativos e autorização de uma empresa; uma conta pode atender mais de um número |
| Canal | Número/identificador comercial + instância + modalidade oficial; credenciais só no backend |
| Contato | Cadastro interno da pessoa, com uma ou mais identidades verificadas no tenant |
| Conversa | Atendimento de um contato por um canal; resposta sai pelo número daquela conversa |
| Fila | Organização operacional e regras de atribuição; uma equipe pode atender várias filas |
| Pipeline/funil | Processo comercial independente de canal, número, fila ou modalidade de conexão |
| Negócio | Oportunidade comercial com etapa, responsável e histórico próprios |

Dois números diferentes geram conversas distintas, ainda que pertençam ao mesmo contato. Na visão do contato, mostrar histórico autorizado de todos os canais com identificação do número. Não unir pessoas por nome, nem expor mensagens de uma fila proibida por meio da timeline agregada. A criação de negócio é explícita ou por regra idempotente, nunca uma duplicação automática a cada mensagem.

No mesmo número em Coexistence, mensagens do aplicativo Business e do OpenWhats pertencem ao mesmo canal lógico; a origem é registrada. A interação no aparelho não cria um segundo funil nem um segundo canal. Ver [COEXISTENCE.md](COEXISTENCE.md).

## Recursos obrigatórios do escopo

1. **Acesso e administração:** login/logout, recuperação de senha segura, convite/ativação e desativação de membro, tenant ativo, permissões admin/supervisor/atendente, equipe/fila e auditoria. Operador de plataforma não recebe acesso implícito ao conteúdo. SMTP/transporte de convite é configurável e simulado no estudo; não enviar convites reais automaticamente.
2. **Conector oficial:** configuração administrativa para estudo e Embedded Signup para conectar clientes dentro do produto; acompanhamento de permissões, conta/número, saúde, credenciais revogadas e reconexão. A modalidade Coexistence tem homologação própria, condicionada à elegibilidade da conta.
3. **Chat:** texto, resposta a uma mensagem quando suportada, emoji, indicador de envio, erros compreensíveis e histórico paginado; preservação de rascunho local com limpeza ao sair da conta; busca autorizada. Estados locais de leitura/arquivamento não devem fingir sincronização com o WhatsApp.
4. **Multimídia:** receber/enviar imagem, documento, áudio e vídeo; gravação de voz no navegador, ouvir antes de enviar, player, prévia, legenda quando permitida, upload/cancelamento e download autorizado. Tipos adicionais são capacidades verificadas, conforme [MEDIA.md](MEDIA.md).
5. **Templates:** gestão de rascunho, criação/submissão, idiomas, categorias, variáveis, amostras, prévia, estados, rejeição, edição/exclusão conforme política e sincronização com a conta Meta; uso no compositor. Ver [TEMPLATES.md](TEMPLATES.md).
6. **Respostas prontas:** cadastro, pastas/categorias, atalhos, texto/anexos, variáveis e visibilidade pessoal/equipe/empresa, com revisão antes de enviar. Ver [QUICK_REPLIES.md](QUICK_REPLIES.md).
7. **Operação:** assumir, transferir, encaminhar à fila, encerrar/reabrir, round-robin com disponibilidade e limite de atendimentos, horário comercial/ausência configurável. Resposta automática usa a mesma política de envio e evita loops/duplicidades. SLA usa calendário/timezone definido.
8. **CRM:** contatos, etiquetas, notas internas, campos personalizados básicos, pipelines/etapas configuráveis, negócios, ganho/perda e motivo, responsável, tarefas e vencimento. Estado comercial separado do estado de atendimento e da janela Meta.
9. **Históricos:** timeline de mensagens, mídia, notas, trocas de responsável/fila, encerramentos, mudanças de etapa e consentimento, com autoria/origem/data. Busca, exportação controlada, retenção e restauração. Histórico anterior do aparelho somente conforme fluxo oficial elegível.
10. **Indicadores:** volume, primeira resposta humana, resolução, fila e SLA; definição explícita dos denominadores, horário útil, retomadas e mensagens originadas no aparelho. Nenhuma atribuição fictícia de mensagens móveis a atendentes individuais.

## Política obrigatória antes do primeiro envio real

Permissão, vínculo tenant/canal/contato, estado da conexão, destinatário, consentimento/opt-out, janela e elegibilidade de template devem ser verificados no servidor e novamente no worker imediatamente antes do envio. Envio livre depende da janela válida. Resposta pronta não é template aprovado. Fechar/reabrir chat, mover etapa, receber echo do aparelho ou importar mensagens antigas não renovam a janela.

## Interface

Desktop: lista de atendimentos, conversa e painel do contato/negócio. Mobile: navegação entre essas visões. Mostrar sempre número/canal de origem, identidade disponível do destinatário e responsável no cabeçalho, sem fabricar telefone para um contato identificado apenas por BSUID. Ações acessíveis por teclado, foco visível, contraste, estados carregando/vazio/erro/offline e reconexão. Notas internas são visualmente diferentes e jamais seguem para o cliente. Uma alteração concorrente deve mostrar conflito e preservar o rascunho do atendente.

## Delimitação

A conclusão do estudo/fase 0 não equivale à entrega deste escopo. Chamadas, grupos, catálogos/pagamentos, Flows, campanhas em massa, IA autônoma e ERP real não estão incluídos na primeira entrega. Não afirmar que a Meta não oferece esses recursos; apenas não foram contratados/homologados aqui. Coexistence está solicitada e deve permanecer visível como pendência até ser comprovada. Funcionalidade obrigatória ausente não pode ser escondida na UI e marcada como concluída.
