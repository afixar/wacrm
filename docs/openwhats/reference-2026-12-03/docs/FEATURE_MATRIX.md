> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../../CLAUDE_CONTEXT.md).

# Matriz de escopo e evidências

Revisão 2, 03/12/2026. **Todos os recursos abaixo estão especificados, mas ainda não implementados nem testados na aplicação.** Estado inicial de implementação, teste local e homologação: `PENDENTE`. Esta tabela não é uma pontuação de completude.

Para cada requisito registrar, ao implementar: commit, tela/rota, teste automatizado, resultado/data e evidência externa quando aplicável. Fonte documental ou inspeção de código do fornecedor não substitui execução do OpenWhats.

| ID | Requisito | Documento principal | Aceite de referência |
|---|---|---|---|
| ACC-01 | Auth, membros, papéis, filas/equipes e isolamento | SECURITY, DATA_MODEL, API | AC-24–30 e critérios da fase 1 |
| CON-01 | Conexão manual oficial e vínculo correto de ativos | META_CONNECTOR | AC-01–05 |
| CON-02 | Conectar cliente pelo Embedded Signup dentro do produto | META_CONNECTOR | AC-01–05 |
| CON-03 | Revogação, reautorização, diagnóstico e proteção dos eventos | META_CONNECTOR, PROVIDER_CONTRACT | AC-01–05, AC-24–30 |
| CON-04 | Destinatário/identidade opaca, BSUID e telefone opcional | DATA_MODEL, PROVIDER_CONTRACT | AC-38 |
| TPL-01 | Criar/submeter template com idioma/categoria/componentes/amostras | TEMPLATES | AC-06–10 |
| TPL-02 | Status/rejeição/qualidade, editar/excluir e sincronizar catálogo | TEMPLATES | AC-06–10 |
| TPL-03 | Enviar template elegível, parâmetros e snapshot correto | TEMPLATES, INTEGRATION | AC-06–10 |
| QRP-01 | Respostas prontas por usuário/equipe/empresa e atalhos | QUICK_REPLIES | AC-11–13 |
| QRP-02 | Variáveis/anexos, prévia, revisão e política de envio | QUICK_REPLIES | AC-11–13 |
| MED-01 | Imagem/documento/áudio/vídeo nos dois sentidos | MEDIA | AC-14–17 |
| MED-02 | Gravação de voz, conversão controlada e reprodução | MEDIA | AC-14–17 |
| MED-03 | Arquivos privados, expiração, limites, quarentena e retenção | MEDIA, SECURITY | AC-14–17, AC-24–30 |
| CRM-01 | Caixa única, filtros, leitura local e chats separados por canal | PRODUCT, HISTORY_AND_CRM | AC-18–23 e AC-36–37 |
| CRM-02 | Fila/atribuição/transferência/encerramento/reabertura e SLA | HISTORY_AND_CRM | AC-18–23 |
| CRM-03 | Pipelines/etapas independentes do canal, ganho/perda e tarefas | HISTORY_AND_CRM, DATA_MODEL | AC-18–23 e AC-36–37 |
| HIS-01 | Timeline de mensagens/atendimentos/notas/etapas e autoria | HISTORY_AND_CRM | AC-18–23 |
| HIS-02 | Busca/exportação autorizadas, retenção e restore | HISTORY_AND_CRM, SECURITY | AC-18–23, AC-24–30 |
| REL-01 | Inbox/outbox, todos elementos do lote, ordem invertida, origem imutável e incerteza | INTEGRATION, PROVIDER_CONTRACT | AC-24–30, AC-39–40 |
| REL-02 | Regras de janela/consentimento antes de toda saída real | INTEGRATION, TEMPLATES | AC-01–17, AC-24–30 |
| COX-01 | Mesmo número no Business/aparelho e no OpenWhats via fluxo oficial | COEXISTENCE | AC-31–35 |
| COX-02 | Echo/atividade móvel sem duplicidade ou autor inventado | COEXISTENCE | AC-31–35 |
| COX-03 | Sincronização histórica quando elegível, consentida e oferecida | COEXISTENCE, HISTORY_AND_CRM | AC-31–35 |
| OPS-01 | Indicadores, saúde, alertas, recuperação e runbook de operação | DEPLOYMENT, TESTING | AC-24–30 e fase 6 |

Os nomes curtos na coluna de documento correspondem a arquivos `.md` dentro de `docs/`. O catálogo completo está em [SOURCES.md](SOURCES.md) para fontes externas e no [llms.txt](../llms.txt) para contexto interno.

## Como declarar conclusão

- **Especificado:** regras, telas, dados e critérios escritos.
- **Implementado:** código/entidades/migrations existem e foram revisados.
- **Testado localmente:** casos realmente executados, resultados e ambiente registrados.
- **Homologado no provedor:** fluxo real oficial foi executado na versão e modalidade declaradas, com evidência sanitizada.
- **Aceito para uso:** requisitos obrigatórios, operação e condições externas foram verificados para o ambiente da entrega.

A entrega completa exige os requisitos internos e a integração efetiva nos modos prometidos. Coexistence depende da conta ser elegível; não há garantia para qualquer número. Se a conta não for elegível, isso é uma condição reportada, não um teste aprovado do modo. A importação de histórico anterior nunca significa recuperação universal de todas as conversas/anexos. Tipos extras de mensagem são declarados individualmente em capabilities.

## Fora da primeira entrega

Sessão WhatsApp Web/Baileys, chamadas, grupos, catálogos/pagamentos, Flows, campanhas em massa, IA autônoma, billing SaaS e integração ERP real. Estes itens não podem aparecer como entregues nem ser adicionados implicitamente para contornar uma limitação do modo oficial.
