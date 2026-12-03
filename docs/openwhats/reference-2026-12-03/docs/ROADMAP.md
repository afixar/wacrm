> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../../CLAUDE_CONTEXT.md).

# Roadmap e gates revisados

Cada fase entrega fatias funcionais, documentação e evidências. A revisão documental não é implementação. Não iniciar a fase seguinte quando seu pré-requisito obrigatório estiver bloqueado. A referência única de capacidades é [PROVIDER_CONTRACT.md](PROVIDER_CONTRACT.md), e a de produto é [FEATURE_MATRIX.md](FEATURE_MATRIX.md).

| Fase | Entrega | Gate obrigatório |
|---|---|---|
| 0 | Base monorepo, TypeScript, configuração, health, fake providers, CI, MariaDB/Redis local; spike documental do provedor | Versões selecionadas, riscos/contrato inicial registrados; instalação limpa e scripts realmente executados. Não exige conexão real |
| 1 | Auth, tenants, membros/equipes/filas, modelo básico de conta/canal/identidade, banco/migrations | Isolamento real MariaDB, permissão REST/socket/job, revogação, unicidade de conversa e política de envio testada offline |
| 2 | Conector manual + Embedded Signup, seleção oficial de modo, eventos autenticados/inbox-outbox e fatia mínima texto/template | Conta oficial de teste; validar ambos os saltos, todos itens de lote, IDs opacos/BSUID, mensagem→resposta→status; janela/consent/RBAC antes do primeiro envio real |
| 3 | Inbox unificada, texto/multimídia/voz, respostas prontas, leitura por atendente, reconexão | Tipos obrigatórios ponta a ponta, chat vinculado ao canal, permissão em mídia/atalhos, dois números sem mistura, falhas/incerteza |
| 4 | Gestão integral de templates, sincronização externa, filas/atribuição/SLA e automações limitadas | Criar/submeter/rejeitar/corrigir/editar/excluir/sincronizar; nenhuma saída inválida após mudança de estado; corrida de atribuição e ausência sem loops |
| 5 | CRM/etapas/tarefas/campos básicos, timeline e relatórios; homologação completa Coexistence | Pipelines independentes dos canais; histórico antes/depois; app e CRM no mesmo número conforme elegibilidade; importação somente quando oferecida e comprovada |
| 6 | Homologação da versão, observabilidade, carga, retenção/exportação, backup/restore e aceite | Todos os casos obrigatórios aprovados e evidências reais registradas; nenhum bloqueador crítico; limitações por conta/modo explicitadas |

## Sequência do estudo

Fase 0 não implementa todos os módulos vazios. Entrega apenas workspace pnpm, dependências compatíveis fixadas, lint/typecheck/test/build, health e mocks que reproduzam as interfaces necessárias. Compose local limita portas ao loopback e usa health checks. Sem secret real. Comprovar comandos antes de anunciá-los no README.

O spike documental começa na fase 0 para evitar projetar sobre capacidade inexistente. O contrato continua aberto até a homologação da fase 2; não há mais instrução conflitante de "só verificar no M0" versus "só verificar na fase 2". Nesta revisão houve leitura documental/estática preliminar, sem seleção/homologação da instalação.

Política de envio, consentimento/opt-out e janela são requisitos prévios da fase 2. O editor completo de templates vir depois não permite mensagens livres indevidas antes dele; a fatia inicial pode usar um template aprovado conhecido, ainda controlado pelo servidor.

## Duas modalidades oficiais

`CLOUD_API` e `COEXISTENCE` compartilham domínio/UI, mas têm evidências separadas. Coexistence foi solicitada e não pode desaparecer do escopo se a versão escolhida da Evolution não atender. Nesse caso registrar bloqueio e alternativa oficial em ADR, antes de afirmar entrega completa. A operação de um número inelegível não deve ser forçada; o produto informa a restrição.

Preparar os contratos e o modelo de echoes/identidade desde as fases 0–2; a fase 5 fecha a homologação específica do aplicativo. Não adiar uma incapacidade estrutural descoberta para o fim do projeto.

## Base de testes e decisões para implantação

Estudo: duas empresas fictícias, três atendentes por empresa, pelo menos dois canais no mesmo tenant e um canal de outro tenant. Simular mesmo contato em dois números, conversa no app/CRM e mensagens sem telefone. Homologação real usa conta/números de teste autorizados e número Business elegível para coexistência.

Antes da liberação definir volume de atendentes/mensagens/anexos, limites de armazenamento, metas de latência, RPO/RTO e retenção. Não inventar SLA, preço Meta ou certificação de compatibilidade. ERP, cobrança e outros canais permanecem evolução posterior.
