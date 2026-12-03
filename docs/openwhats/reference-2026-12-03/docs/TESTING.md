> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../../CLAUDE_CONTEXT.md).

# Estratégia de testes e evidências

Esta é uma especificação; ainda não há suíte executável. Casos de produto estão em [ACCEPTANCE.md](ACCEPTANCE.md), e escopo em [FEATURE_MATRIX.md](FEATURE_MATRIX.md). Executar somente após implementar a fase correspondente.

## Camadas

| Camada | O que demonstra |
|---|---|
| Unitária | Políticas de janela, template, variáveis, estados, quotas, cursores e transições |
| Integração local | MariaDB real, migrations/constraints/locks, transações, inbox/outbox, Redis e storage |
| Contrato com fixtures | Normalização por versão/mode, BSUID, lotes, templates, echoes e erros; não prova acesso real |
| E2E local | Navegador+backend+DB com fake provider; autorização, fluxos, reconexão e falhas |
| Homologação oficial | Conta/números autorizados, versão fixada, operações reais e evidências sanitizadas |
| Operação | Carga acordada, alertas, restore, retenção e comportamento na falha de dependências |

Mocks não provam isolamento do banco, autenticidade do webhook remoto nem suporte Coexistence. Uma rota com 200 não prova recebimento pelo cliente. Não marcar testes pendentes como aprovados.

## Base mínima

Duas empresas, usuário membro das duas, outros membros de apenas uma, três atendentes por empresa, equipes/filas diferentes. Dois números no mesmo tenant, um número no outro. Contato relacionado aos dois números com conversas distintas; PHONE/BSUID comprovados do mesmo contato geram um único atendimento corrente por canal; contato sem telefone com identidade opaca; membro revogado durante sessão; duas abas com tenants diferentes.

Template com mesmo nome/idioma em contas diferentes, template multilíngue, template criado fora do CRM, resposta pronta pessoal/equipe/empresa com conflito de atalho. Mídia válida/inválida/expirada, mensagem sem tipo conhecido, evento em lote, echo e importação.

## Riscos que exigem teste

- Isolamento por REST, socket, busca, timeline, template, atalho, job, mídia e exportação. Membro removido perde acesso durante a sessão.
- Policy gate no momento do pedido e do envio: janela fecha na fila, opt-out chega depois, template é pausado/editado, token revogado ou canal reconectado a outro ativo. Recusa não pode ser contornada pelo worker.
- Webhook duplicado, lote com múltiplas contas/changes/messages/status e evento fora de ordem. Rejeitar assinatura inválida, processar todos os itens válidos e persistir antes de ACK.
- Crash depois de commit e antes de publicação na fila; depois de envio possível e antes de resposta. Efeitos internos idempotentes; saída incerta não é reenviada cegamente.
- Assumir/transferir/transicionar etapa concorrentemente; versão antiga recebe conflito e não apaga histórico. Um contato em dois canais não recebe resposta pelo número errado.
- Modelo de estados: fechar atendimento não ganha/perde negócio; reabrir não abre janela; ler no CRM não inventa recibo remoto; arquivo removido não faz sumir o evento de retenção.
- Coexistence: app/CRM, echoes repetidos, eventos por caminhos diferentes, autor desconhecido, imports sem automação/janela e falhas de elegibilidade. Comprovar sincronização real nos sentidos anunciados.
- Upload suspeito, MIME/codec incorreto, microfone negado, conversão sem recursos, SSRF/redirect, arquivo enorme, expiração e mídia de outro tenant.
- Templates: paginação completa, mudanças externas, falhas de edição/exclusão e escopo de idioma, snapshots preservados e submissão com timeout incerto.

## Matriz de execução

MariaDB obrigatório na CI. MySQL/PostgreSQL não são certificados sem suíte equivalente em cada motor. Fixar versões de Node, pnpm, TypeORM, DB, Redis, Evolution, Graph API e navegadores quando adotadas. Teste de mídia/voz: Chrome/Edge desktop, Chrome Android e Safari iOS nas versões acordadas.

CI não envia mensagens reais. Homologação real usa ambiente/números de teste autorizados; não depende de dados de clientes. Para reprovar/aprovar integração externa, registrar modalidade, capacidade e evidência concreta (IDs sanitizados, request/response sem token e estados observados). Não gravar texto de conversa pessoal em logs.

## Registro e definição de pronto

Para cada requisito: commit, comandos, ambiente, resultado, duração quando relevante e limitações. Casos bloqueados incluem motivo/responsável/próxima ação. `/review-release` deve confrontar resultados com matriz, não apenas executar build.

A fase 6 requer zero bloqueador crítico, restauração demonstrada de banco+mídia e verificação do escopo prometido. Não ampliar testes sem risco concreto; não criar testes triviais que apenas repetem a implementação. Uma revisão de documentação não altera os campos de execução de testes da aplicação.
