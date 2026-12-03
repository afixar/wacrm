> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../../../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../../../CLAUDE_CONTEXT.md).

# ADR 0002 — Gestão Meta complementar e cobertura de capacidades

**Estado:** proposta de implementação a fechar no spike. Não autoriza nova integração em produção nem troca automática de transporte. **Data:** 03/12/2026.

## Problema

O produto requer onboarding Meta dentro do OpenWhats, ciclo completo de templates, identidades atuais, mensagens/multimídia e Coexistence. Suporte genérico à Cloud API pela Evolution não comprova todas essas capacidades na versão/modo instalados. A revisão encontrou pontos de contrato a validar, descritos em PROVIDER_CONTRACT.

## Direção proposta

Manter Evolution como transporte oficial pretendido, isolado por `MessagingProvider`. Separar `MetaOnboardingProvider` e `TemplateManagementProvider`. Usar operações Evolution quando comprovadas. Para lacuna administrativa confirmada, admitir implementação complementar da API oficial Meta no backend, preservando o domínio/UI e as mesmas políticas de segurança.

A seleção concreta de adaptador ocorre por capacidade/versão e é explícita na configuração. Se a lacuna afetar mensagens, BSUID, assinatura ou Coexistence, primeiro avaliar versão corrigida ou ajuste controlado. Qualquer alteração do caminho de transporte/ingresso deve ter decisão registrada, responsável operacional e teste correspondente. Não afirmar que todo problema pode ser resolvido por simples configuração.

## Restrições

- Uma operação de saída usa um caminho canônico. Falha/timeout não desencadeia envio por outro adaptador.
- Callbacks eventualmente duplicados convergem por ID/escopo; tokens não vão ao frontend; cada fronteira é autenticada.
- Não mudar para Baileys/sessão web não oficial para contornar uma limitação.
- Mesmo número Coexistence conserva um canal; número novo exige outro canal. Snapshot de generation/ativo protege o remetente dos jobs.
- Credenciais/permissões mínimas, escopo por tenant e capacidade observável. A compleição de uma tela não substitui cobertura do backend/provedor.

## Consequências e critério de decisão

Ganha-se independência de cobertura administrativa; aumenta a manutenção de contratos, subscriptions e credenciais. Antes de aceitar a proposta concreta, preencher capacidades/rotas/versões, testes de segurança e prova ponta a ponta nos modos desejados. Se o complemento não for necessário, registrar cobertura Evolution comprovada e não implementar redundância.

A decisão de implementação deve indicar recursos atendidos por cada adaptador, proprietário dos eventos e estratégia de falhas. Funcionalidade não comprovada permanece pendente; não reduzir silenciosamente o escopo para declarar completude.
