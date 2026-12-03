> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../../CLAUDE_CONTEXT.md).

# Históricos, atendimento e CRM

Estado: especificação de comportamento, ainda não implementada nem homologada. Este documento complementa `PRODUCT.md`, `DATA_MODEL.md`, `API.md` e `ACCEPTANCE.md`. Não confirma que a Evolution ou a conta Meta utilizada oferece uma capacidade externa ainda pendente no contrato do provedor.

## 1. Três estados independentes

| Conceito | O que representa | Regra de alteração |
|---|---|---|
| Estado do atendimento | Aguardando, em atendimento ou encerrado; fila e responsável atual. | Ações operacionais autorizadas e eventos de entrada previstos na política de reabertura. |
| Etapa comercial | Posição de um negócio em um funil configurável, como Novo contato, Qualificação ou Proposta. | Ação comercial autorizada ou automação expressamente configurada e auditada. |
| Elegibilidade de envio | Se uma mensagem concreta pode ser enviada naquele momento, considerando janela de atendimento, opt-out, template, permissões e disponibilidade do canal. | Verificação no servidor, inclusive imediatamente antes de despachar o envio. |

Encerrar uma conversa não significa ganhar ou perder um negócio. Mover um negócio de etapa não encerra o atendimento. Nenhuma dessas ações abre ou reinicia a janela de mensagens do WhatsApp.

Um contato pode ter vários negócios e atendimentos ao longo do tempo. A interface deve mostrar qual negócio está sendo alterado, evitando que a ação sobre um negócio modifique todos os demais. Uma conversa tem no máximo um atendimento ativo conforme a regra transacional do modelo; episódios encerrados continuam consultáveis conforme autorização e retenção.

### 1.1 Caixa única, canais e chats

A caixa de atendimento reúne os chats que o usuário tem autorização para consultar e oferece filtros por número/canal, equipe, fila e responsável. O tipo de conexão não cria um funil comercial separado por obrigação técnica.

Um canal representa o número e sua conexão oficial, incluindo instância e modalidade. O chat permanece associado ao contato e ao canal; uma resposta sai pelo mesmo número que atende aquela conversa. Dois números da empresa conversando com o mesmo contato geram dois chats distintos, apresentados no mesmo cadastro quando a identidade estiver correlacionada e o usuário puder acessar ambos. O compositor deve mostrar claramente o número de origem, sem mover mensagens nem trocar o destinatário silenciosamente.

Quando o mesmo número operar por Coexistence oficial, os eventos da API e do WhatsApp Business no aparelho devem compor um chat lógico, após correlação dos identificadores e echoes suportados. Uma mensagem enviada pelo celular não cria um segundo canal nem recebe a autoria de um atendente do OpenWhats sem evidência. Ver `COEXISTENCE.md` para elegibilidade, testes e limites dessa modalidade.

Funis organizam negócios e podem receber leads de vários canais. Filas como Vendas e Suporte organizam a operação de atendimento e podem igualmente atender mais de um número. A relação entre canal, fila e funil deve ser configurável e explícita; possuir acesso a um funil não concede automaticamente acesso a todos os chats que originaram seus negócios.

## 2. Funis e etapas

### 2.1 Configuração

O administrador autorizado deve conseguir criar, renomear, ordenar, ativar e arquivar funis e etapas de sua empresa. Etapas pertencem a um funil e não podem referenciar outro tenant. Definir no contrato interno os campos obrigatórios de cada estágio e as transições permitidas; ausência de regra configurada não pode gerar automações implícitas.

O estado comercial do negócio deve distinguir aberto, ganho e perdido. A etapa é uma posição do processo e não deve ser usada sozinha para deduzir esses estados. Registrar valor e moeda quando informados, responsável, contato, datas e motivo de perda conforme a configuração do funil. Não inventar valores comerciais quando ausentes.

Ao arquivar uma etapa que ainda contém negócios, exigir uma política explícita: manter a etapa legível para os negócios existentes e impedir novos ingressos, ou solicitar transferência autorizada para uma etapa de destino válida. Nunca apagar o histórico ou movimentar silenciosamente os negócios. Excluir um funil não pode apagar contatos, conversas ou mensagens por cascata.

### 2.2 Mudanças e concorrência

Cada movimentação deve validar tenant, papel, acesso ao negócio, pertencimento da etapa ao funil e versão atual do negócio. A atualização do negócio e a gravação do evento comercial devem ocorrer na mesma transação. Duas movimentações concorrentes não podem sobrescrever uma à outra sem detecção: a operação com versão desatualizada retorna conflito e a interface recupera o estado atual.

Registrar etapa anterior e nova, autor, origem manual ou automação, instante e motivo quando exigido. Mudanças no nome de uma etapa não devem reescrever os eventos passados; manter uma representação histórica suficiente para explicar o que ocorreu. Correções posteriores são novos eventos vinculados ao original.

## 3. Timeline do contato e do atendimento

A timeline é uma visão de eventos autorizados, não uma cópia indiscriminada de logs técnicos. Deve permitir filtrar por atendimento, canal, negócio, período, tipo de evento e responsável. Acesso ao contato não concede automaticamente acesso a todos os canais, filas, negócios ou mensagens associados.

| Grupo | Eventos que precisam permanecer compreensíveis |
|---|---|
| Mensagens | Entrada e saída, tipo, autoria, referência de resposta quando disponível, anexos, falhas e estados remotos efetivamente recebidos. |
| Atendimento | Abertura, entrada em fila, atribuição, transferência, encerramento, motivo e reabertura. |
| Comercial | Criação de negócio, mudança de etapa ou responsável, ganho, perda, valor alterado e tarefas concluídas ou vencidas quando essa função existir. |
| Colaboração | Notas internas, etiquetas e alterações relevantes de cadastro, com permissões próprias. |
| Consentimento | Registro ou atualização de evidência, escopo, origem e revogação; opt-out aplicado e eventual regularização autorizada. |
| Integração relevante | Indisponibilidade que afetou um envio ou sincronização, com mensagem compreensível e referência técnica, sem expor segredos. |

Cada evento de negócio deve ter identificador, tenant, entidade afetada, tipo, ator ou sistema responsável, origem, instante do fato e instante de gravação, além de correlação quando aplicável. Campos específicos guardam apenas o necessário para reconstruir a ação. Tokens, credenciais, URLs assinadas vencíveis e dados completos de autenticação não pertencem à timeline.

Usar paginação estável e desempate por identificador. Eventos externos podem chegar atrasados: preservar o instante informado pelo provedor e o instante de recebimento, sinalizar a origem e evitar reordenamentos que ocultem uma falha ou dupliquem mensagens. Atualizações de status são vinculadas à mensagem; não devem criar novas mensagens na lista.

Notas internas permanecem internas em qualquer fluxo, inclusive atalhos, exportação e eventos em tempo real. Uma edição autorizada da nota pode ser registrada como nova revisão. Nenhuma ação de colaboração deve transmitir conteúdo ao WhatsApp sem passar pelo fluxo de envio correspondente.

## 4. Leitura local e recibo do WhatsApp

São informações distintas:

- **Leitura local:** indica até qual mensagem um usuário do OpenWhats consultou naquela conversa. Deve ser persistida por usuário e conversa, permitindo contadores de não lidas consistentes entre sessões. Abrir uma conversa por outro atendente não marca automaticamente todas as mensagens como lidas para a equipe inteira.
- **Recibo remoto:** representa estados de entrega ou leitura recebidos do provedor para mensagens enviadas. Só deve ser mostrado quando o evento real correspondente foi recebido e validado. Ausência de evento não significa falha nem leitura confirmada.

Se houver comando para enviar confirmação de leitura ao WhatsApp, ele precisa de capacidade documentada, política explícita e autorização. A navegação interna não deve produzir esse efeito externo por acidente. A interface precisa identificar os dois conceitos com rótulos diferentes.

## 5. Encerramento, reabertura e janela

Encerrar um atendimento preserva mensagens, anexos e eventos. A reabertura deve criar um evento e manter a relação com o episódio anterior, sem copiar mensagens ou apagar responsabilidade passada. Transferências alteram o responsável atual e acrescentam histórico; não alteram a autoria de mensagens já enviadas.

A referência temporal usada pela política de mensagens deve permanecer associada à identidade do destinatário e ao canal, com a origem do evento que a sustenta. Ela não pode ser reinicializada por criar outra conversa, transferir, mover etapa, importar registros ou editar contato. Eventos históricos importados e mensagens recebidas em tempo real precisam de origem distinguível e tratamento de elegibilidade validado no contrato do provedor.

A regra de envio é obrigatória desde o primeiro envio real. Validar no pedido e novamente no worker, pois uma mensagem enfileirada pode sair da janela ou perder elegibilidade antes de ser enviada. Uma mensagem livre ou resposta rápida local não se transforma em template aprovado por estar salva no CRM. O envio de template também depende da elegibilidade do modelo, do destinatário, do canal e das regras aplicáveis.

## 6. Persistência, pesquisa e exportação

O banco do OpenWhats deve ser a fonte dos históricos que ele recebeu e processou. Não consultar tabelas internas da Evolution para montar o histórico de atendimento. A indisponibilidade do provedor não deve eliminar a consulta aos registros já persistidos, embora possa impedir novas mensagens ou recuperar mídia ainda não armazenada.

Busca por texto, contato, número, atendente, etiqueta e período deve aplicar permissões antes de retornar resultados, trechos, contagens ou sugestões. Paginação estável, limites e índices devem ser validados em MariaDB. Caso seja adotado um índice de pesquisa separado, exclusão, revogação de acesso e isolamento por tenant precisam alcançar esse índice também.

Exportações devem identificar seu escopo e ser executadas com autorização própria. Exportar uma conversa não implica exportar notas restritas, todas as conversas do contato ou dados de outros tenants. Jobs de exportação revalidam a autorização ao iniciar e antes da entrega; o arquivo fica privado e tem prazo de disponibilidade. Neutralizar conteúdo ativo em formatos que o permitam, como fórmulas em CSV. Registrar quem solicitou, filtros utilizados e resultado, sem copiar o conteúdo integral para logs.

## 7. Retenção, exclusão e restauração

Histórico durável não significa retenção infinita. A política deve definir períodos, responsabilidades e tratamento separado para mensagens, anexos, payloads brutos, exportações, auditoria e backups. Os prazos finais ainda precisam ser configurados e aceitos; o sistema não deve inventá-los. Regras de preservação aplicáveis devem ser tratadas antes da exclusão.

Uma exclusão autorizada deve contemplar banco, objetos, miniaturas, índice de busca, cache e exportações mantidas pelo sistema. Backups seguem seu ciclo de retenção e controle de acesso. Eventos que precisam continuar existentes podem exigir minimização ou anonimização, sem manter o conteúdo excluído escondido em metadados. Registrar o resultado e as exceções justificadas.

O teste de restauração deve recuperar banco e objetos compatíveis entre si, vínculos entre mensagens e anexos, históricos de etapa e responsabilidade e controles de acesso. Chaves necessárias para descriptografia devem ter recuperação controlada. Após restauração, impedir que outbox ou jobs antigos reenviem mensagens já despachadas; reconciliação precede reativação do transporte. Medir tempo de recuperação e perda de dados observada em relação às metas definidas.

## 8. Histórico anterior e Coexistence

A modalidade oficial de uso simultâneo com o WhatsApp Business no aparelho é especificada em `COEXISTENCE.md`. Seu suporte no OpenWhats é condicionado à conta e à integração serem elegíveis e homologadas. Não há fallback para sessão WhatsApp Web, Baileys ou conexão não oficial.

O requisito garantível por implementação própria é preservar o histórico que o OpenWhats passou a receber e processar corretamente. A simples conexão de um número não prova acesso a todas as mensagens antigas do aplicativo WhatsApp Business.

Qualquer importação anterior deve ser uma capacidade separada, condicionada à elegibilidade da conta, ao fluxo oficial adotado, às permissões, à disponibilidade no provedor e a teste real. Se um fluxo oficial de Coexistence oferecer sincronização histórica para aquela conta, documentar período disponível, tipos de conteúdo, anexos, progresso, falhas e limites. Confirmar também que a versão escolhida da Evolution expõe o necessário, ou registrar a integração adicional aprovada.

Registros importados devem informar origem e escopo do lote, preservar os identificadores externos disponíveis, evitar duplicação com eventos em tempo real e não acionar respostas automáticas ou reiniciar a janela sem fundamento nas regras oficiais. A tela precisa dizer claramente “histórico disponível desde...” e informar lacunas conhecidas. Um fluxo indisponível ou inelegível deve aparecer como limitação, nunca como importação concluída.

## 9. Aceite e rastreabilidade

Os cenários AC-18 a AC-23 de `ACCEPTANCE.md` verificam diretamente os históricos e estados; AC-24 a AC-30 verificam confiabilidade, isolamento e recuperação; AC-31 a AC-35 cobrem Coexistence; AC-36 e AC-37 cobrem caixa, canais e funis. AC-38 a AC-40 cobrem identidade opaca, remetente imutável e lotes. Cada requisito continua pendente até existir código, teste executado e evidência correspondente. Este documento não autoriza acesso a produção, envio real ou migração de dados de clientes.
