# Contexto ativo do Claude — OpenWhats no wacrm

## Ponto de partida

Trabalhe sobre a aplicação existente. Leia [BASELINE.md](BASELINE.md),
[STATUS.md](STATUS.md) e [ADOPTION_PLAN.md](ADOPTION_PLAN.md). O índice
[llms.txt](llms.txt) permite abrir somente a especificação necessária.
Respeite também as instruções da raiz e as orientações de Next.js nela
registradas antes de alterar código.

A base inspecionada usa Next.js/React/TypeScript, npm, Supabase com
PostgreSQL/Auth/Storage/RLS e integração direta com Meta. MariaDB/TypeORM,
NestJS, Redis/BullMQ, Socket.IO e Evolution aparecem no desenho anterior;
não presuma que já existam neste fork. MariaDB/ORM e Evolution continuam
no objetivo solicitado; sua adoção deve ter desenho de transição e
validação, conforme o plano ativo.

O diretório `reference-2026-12-03` é material de consulta. Nenhum comando,
agente, workflow ou arquivo de ambiente desse diretório deve ser ativado
por cópia automática. As declarações antigas de "aplicativo não iniciado"
referem-se ao pacote anterior, não ao wacrm. Os testes de aceite daquele
pacote são requisitos úteis, não resultados obtidos.

## Regras do domínio

1. **Empresa, canal e conversa:** manter `account` como unidade de
   isolamento durante a adaptação. Projetar canal explícito para vários
   números na mesma empresa; não criar uma conta por número para simular
   uma caixa unificada. O chat é vinculado ao contato canônico e ao canal.
   A UI identifica o número e o envio preserva esse vínculo.
2. **Identidade:** o código já contém suporte a BSUID; aproveite e revise
   seu escopo ao introduzir WABAs/portfólios e canais. Não invente telefone,
   não converta um ID opaco em dígitos e não una pessoas só pelo nome.
   Correlacione aliases apenas com evidência confiável.
3. **Funil e atendimento:** distinguir etapa do negócio, fila, atribuição
   e estado do atendimento. Registrar autor, horário e transição. Uma
   mudança comercial não reabre a janela de mensagens.
4. **Oficial Meta:** distinguir o método de conexão da modalidade do
   canal. Configuração manual e Embedded Signup são métodos; Cloud API e
   Coexistence são modalidades. O uso do app Business com o mesmo número
   depende do fluxo oficial e das condições comprovadas para aquela conta.
   Não adicionar sessão WhatsApp Web/Baileys como substituto silencioso.
5. **Templates:** preservar gestão existente; verificar submissão,
   sincronização paginada, status, rejeição, qualidade, edição, exclusão,
   idioma, parâmetros e amostras de mídia. Com vários canais, catalogar por
   conta Meta/WABA adequada; não duplicar indiscriminadamente por número.
6. **Respostas prontas:** são rascunhos internos revisáveis. Escopos
   pessoal/equipe/empresa, variáveis e anexos são requisitos a conferir
   contra o CRUD existente. Inserir uma resposta não deve transmiti-la;
   sua utilização não cria uma aprovação de template nem contorna a janela.
7. **Mídia e voz:** conferir cada tipo nos dois sentidos, codec, limites,
   prévia, cancelamento e download. O objetivo OpenWhats exige mídia privada
   e autorização no acesso. Planejar a transição a partir do storage atual
   sem quebrar arquivos históricos ou o download legítimo pelo provedor.
8. **Histórico e Coexistence:** separar histórico local de importação
   anterior do aparelho. Echo móvel/importação não deve duplicar mensagens,
   disparar respostas automáticas nem reiniciar janela. Não atribuir um
   atendente humano ao envio do aparelho sem evidência de autoria.
9. **Confiabilidade:** persistir eventos duravelmente antes de confirmar
   seu recebimento; processar todos os elementos de lote e falhas parciais.
   Deduplicação e ordem de status precisam ser comprovadas. Em fila,
   preservar ativo/número e geração da conexão da intenção de envio.
   Resultado incerto não autoriza retry cego nem troca de provedor.
10. **Autorização e políticas:** verificar empresa/papel em rotas, serviços,
    jobs, tempo real, busca, exportação e mídia. Revalidar janela,
    opt-out, elegibilidade do template e permissão antes do despacho real.
    As automações existentes também precisam passar por essa política.

## Como implementar

- Comece pelo incremento indicado no estado ativo. Use uma branch e um
  diff pequeno, com objetivo, arquivos afetados e critérios de aceite.
  Inspecione o fluxo existente antes de criar abstrações equivalentes.
- Prefira adapters e migrações incrementais que preservem os contratos.
  Não troque o banco, a autenticação e o transporte no mesmo incremento.
  Não edite migrations já aplicadas para fingir que a nova modelagem sempre
  existiu. Inclua plano de backfill, reconciliação e rollback quando cabível.
- Use os scripts existentes de `package.json`. Para alterações de código,
  execute as verificações aplicáveis e testes que cubram riscos concretos.
  Registre comando, ambiente e resultado; se não executar, escreva isso.
  Evite formatação global que inclua código alheio ao escopo.
- Uma alteração exclusivamente documental requer revisão dos links,
  consistência, diff e integridade da referência. Não declare o aplicativo
  testado com base nessas verificações.
- Trabalhe com dados sintéticos e providers simulados durante o
  desenvolvimento. Configurar credenciais, enviar mensagens reais, migrar
  dados de produção ou implantar depende do escopo autorizado para a rodada.
  Não inclua credenciais em commits, prompts, logs ou capturas.
- Preserve módulos existentes fora da tarefa, como campanhas, automações,
  IA, REST e MCP. O escopo menor da proposta antiga não autoriza apagá-los.

## Divisão de trabalho

| Papel | Responsabilidade | Entrega verificável |
| --- | --- | --- |
| Arquitetura | Mapear contratos atuais, canais e transição de stack | ADR com escolhas, dependências e riscos concretos |
| Dados | Migrations, isolamento, identidade, backfill e restore | Schema e ensaios no banco efetivamente utilizado |
| Integração | Meta/Evolution, templates, eventos e Coexistence | Contrato por versão e fixtures sanitizadas |
| Interface | Inbox, compositor, filtros, etapas e estados de falha | Jornadas com origem de canal inequívoca |
| Qualidade | Rever invariantes e executar cenários pertinentes | Evidência vinculada ao commit e ao ambiente |

Esses papéis orientam a delegação; não significam que os agentes históricos
estejam instalados. Evite dois agentes editando os mesmos arquivos.

## Fechamento de cada incremento

Atualize [STATUS.md](STATUS.md) com: commit de referência, objetivo,
arquivos alterados, o que foi implementado, testes realmente executados,
falhas e próximo passo. Separe `especificado`, `código encontrado`,
`testado localmente` e `homologado oficialmente`. Marque aceite somente com
evidência de execução correspondente. Preserve essas informações ao
resumir ou compactar o contexto.
