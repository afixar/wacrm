> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../../CLAUDE_CONTEXT.md).

# OpenWhats — revisão de completude e funcionalidade

**Data:** 03/12/2026. **Base:** commit `ae7814f65f41e6786cfcc9044d916485d909e64e`. **Tipo de trabalho:** revisão e aperfeiçoamento da engenharia para Claude Code, sem implementação do CRM.

## Parecer

A arquitetura pode atender ao produto solicitado, mas a base anterior não era uma especificação completa e não demonstrava software funcional. Não havia aplicação, migrations, infraestrutura executável ou suíte de testes. A revisão fecha lacunas de produto e cria critérios de aceite; a execução/homologação continua necessária. Não é possível garantir "100% funcional" por instruções de LLM, existência de endpoints ou mocks.

O objetivo verificável passa a ser: **entregar integralmente o escopo definido, com evidência de funcionamento na conta, versão e modalidade prometidas**. Aprovação Meta, elegibilidade, credenciais, limites e disponibilidade externa continuam condicionantes reais.

## O que faltava e como foi tratado

| Tema | Lacuna encontrada na base | Engenharia revisada |
|---|---|---|
| Conector Meta | Formulário de chave/instância, sem onboarding completo | Manual + Embedded Signup, ativos, permissões, estados, revogação, webhooks e diagnóstico |
| Business no aparelho | Não havia modalidade específica | Coexistence oficial com elegibilidade, echoes, proveniência, concorrência e teste próprio |
| Organização do chat | Não deixava explícita relação entre número, contato e pipeline | Caixa única; conversas distintas por número; mesmo número Coexistence no mesmo canal; funil independente |
| Templates | Listar/enviar, sem ciclo administrativo completo | Rascunho, criar/submeter, amostras, estados/rejeição, sincronizar, editar/excluir, idioma e snapshots |
| Mensagens predefinidas | Módulo ausente | Respostas prontas com atalhos, variáveis, anexos, versões e acesso pessoal/equipe/empresa |
| Multimídia | Lista genérica de tipos | Fluxo de voz/gravação, codecs/limites, players, upload seguro, expiração e armazenamento privado |
| Estágios | Kanban sem todas as regras de negócio | Funil/etapa/resultado distintos do atendimento, transições concorrentes, motivos e histórico |
| Históricos | Mensagens e transferência parcialmente descritas | Timeline operacional/comercial, notas, leituras, consentimento, busca/exportação e retenção |
| Segurança do envio | Roadmap deixava janela/opt-out para depois do chat | Política obrigatória antes da primeira saída real e revalidação no worker |
| Identidade atual Meta | Cadastro poderia depender de telefone | Identificadores opacos/BSUID, escopo e telefone opcional |
| Prova de conclusão | Lista de riscos, sem rastreabilidade de produto | Matriz de escopo e casos de aceite com estados separados e evidências |
| Contexto do Claude | Modelos/contratos/entradas e especialistas duplicados | Fontes canônicas, início único e divisão entre implementar e revisar integração |

Documentos afetados e escopo estão em [FEATURE_MATRIX.md](FEATURE_MATRIX.md); os casos de aceite estão em [ACCEPTANCE.md](ACCEPTANCE.md).

## Resposta à questão de pipes e chats

Não é necessário separar o produto ou criar um pipeline por tecnologia. Uma empresa possui uma caixa com os canais autorizados; a operação escolhe suas filas e funis.

- Dois números podem alimentar o mesmo funil de vendas.
- Vendas e suporte podem usar filas diferentes e, quando fizer sentido comercial, funis distintos.
- O mesmo cliente falando com dois números possui duas conversas; o cadastro reúne a visão permitida do relacionamento.
- Responder mantém o número da conversa selecionada; não trocar remetente silenciosamente.
- Mesmo número em Coexistence tem um canal lógico, com origem de cada mensagem app/CRM.
- A visualização unificada não remove isolamento de empresas nem permissões por equipe/fila.

## Integração oficial: o que está documentado e o que falta provar

A Evolution documenta modo oficial e operações de templates. Isso permite manter a escolha como caminho de desenvolvimento. Contudo, a documentação geral e a implementação de uma versão podem divergir; determinados recursos variam por modo. A inspeção estática de referência foi registrada em [PROVIDER_CONTRACT.md](PROVIDER_CONTRACT.md), com links às [fontes primárias](SOURCES.md).

Bloqueadores que devem ser resolvidos antes de declarar prontidão:

1. Escolher tag/commit/digest e verificar capacidades reais de mensagens, templates, BSUID e modo Coexistence.
2. Comprovar proteção e persistência nos dois trechos de webhook, inclusive callbacks de templates, lotes e eventos fora de ordem.
3. Confirmar sincronização paginada de templates e alterações feitas fora do OpenWhats.
4. Provar que mensagens enviadas no aparelho chegam ao histórico sem reenvio ou duplicação; não presumir que suporte Cloud API comum inclua todos os eventos de coexistência.
5. Completar app/conta, permissões e revisão Meta aplicáveis ao uso próprio ou onboarding de terceiros.
6. Se houver lacuna, registrar correção/adaptação ou complemento oficial Meta em ADR. Não alternar transporte automaticamente depois de timeout nem recorrer a sessão web não oficial.

Esses itens não significam que toda instalação Evolution falha. São pontos para verificar na versão efetiva, com evidência e testes reais. Nenhuma conta foi conectada nesta revisão.

## Templates e respostas prontas

O template é um ativo oficial da conta de mensageria; a resposta pronta é um conteúdo interno de atendimento. Ambos têm UI, permissões e histórico, mas só o template aprovado/elegível pode ser usado como tal fora da janela aplicável. O OpenWhats nunca deve anunciar que salvar um atalho equivale a obter aprovação Meta. Gestão completa exige CRUD/submissão/estados/sincronização, e não somente seleção para envio.

## Alcance dos históricos

O OpenWhats deve preservar mensagens e eventos efetivamente recebidos/processados, segundo retenção definida. O arquivo de mídia precisa ser coletado e guardado; uma URL temporária da Meta não é arquivo permanente.

Recuperação anterior à conexão é outra capacidade: Coexistence dispõe de um procedimento oficial com consentimento, elegibilidade e limites. Não prometer todas as conversas, grupos, anexos antigos ou mensagens apagadas. Importação não abre janela nem dispara automações de nova mensagem. Falhas de integração podem produzir lacunas que devem ser visíveis.

## O que foi validado nesta revisão

- Leitura dos 42 arquivos da base e comparação das especificações entre si.
- Pesquisa em documentação oficial Meta, Evolution e TypeORM e inspeção estática de referência do provedor.
- Revisão das relações produto → dados → APIs → gates, incluindo os pedidos posteriores de aparelho Business e caixa unificada.
- As verificações de integridade documental e de empacotamento efetivamente executadas são registradas em [STATUS.md](STATUS.md).

**Não executados:** implantação/execução do CRM, testes de aplicação, envio real, onboarding, aprovação de templates, sincronização de aparelho, importação real ou teste de carga. Os cenários de aceite são uma especificação, não resultados aprovados.

## Próximo passo

Claude Code deve iniciar somente a fase 0 com [PROMPT.md](../PROMPT.md), criar base executável e manter o contrato de capacidades explícito. Avançar por fatias verticais e apresentar evidências reais; uma entrega comercial completa depende do aceite final, não do tamanho do pacote de instruções.
