# Estado do OpenWhats neste fork

Atualizado em 03/12/2026, America/Sao_Paulo.

| Frente | Estado desta revisão |
| --- | --- |
| Base inspecionada | `afixar/wacrm`, commit `6dbeb5bf94d4cf01be351272d0d45b64b1a684d4` |
| Aplicação existente | Código Next.js/Supabase/Meta encontrado; ver [BASELINE.md](BASELINE.md) |
| Engenharia anterior | 54 arquivos preservados como referência, com proveniência e instruções históricas neutralizadas |
| Instruções Claude | Contexto ativo, índice, prompt e plano de adoção preparados para este fork |
| Alteração de runtime | Nenhuma neste incremento documental |
| Instalação e testes da aplicação nesta revisão | Não executados; não há resultado de build, lint, typecheck ou teste local a declarar |
| Ambiente Supabase/servidor | Não configurado nem inspecionado nesta revisão |
| Evolution/MariaDB | Objetivos documentados; não integrados por esta alteração |
| Vários números na mesma conta | Exige modelagem e adaptação identificadas na baseline |
| Coexistence | Requisito preservado; onboarding, echoes e histórico precisam de implementação/validação |
| Homologação Meta/Evolution | Nenhuma sessão real, mensagem de teste ou credencial utilizada nesta revisão |
| Aceite OpenWhats | AC-01 a AC-40 continuam pendentes de evidência para este fork |

## Verificação documental

Escopo de revisão: leitura do código e dos contratos, links locais dos
novos documentos, integridade da referência, preservação dos arquivos
existentes fora da documentação e `git diff --check`. O resultado final
desses checks deve acompanhar a descrição do pull request. Um workflow
de CI eventualmente disparado pelo GitHub é uma execução separada e só
pode ser declarado aprovado após consulta ao seu resultado.

## Próxima ação

Executar A0 de [ADOPTION_PLAN.md](ADOPTION_PLAN.md), usando o
[prompt inicial](PROMPT.md). A arquitetura atual é o ponto de partida;
o requisito MariaDB/ORM e a integração Evolution continuam no backlog.
As primeiras mudanças funcionais devem ter escopo delimitado e evidências
que permitam preservar o que já funciona no fork.

## Modelo de registro dos próximos incrementos

```text
Data e responsável:
Commit/base e branch:
Objetivo e requisitos:
Arquivos/rotas/migrations:
Implementação encontrada ou alterada:
Comandos executados e resultados:
Evidência de integração oficial (se houver):
Falhas e limitações:
Cenários de aceite comprovados:
Próximo incremento:
```
