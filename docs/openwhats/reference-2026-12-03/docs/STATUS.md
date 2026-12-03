> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../../CLAUDE_CONTEXT.md).

# Estado real do projeto

Atualizado em 03/12/2026 (America/Sao_Paulo). Revisão 2 da engenharia. Fase de implementação: **0 — não iniciada**.

| Frente | Estado comprovado |
|---|---|
| Especificação inicial | Base recuperada do commit ae7814f65f41e6786cfcc9044d916485d909e64e |
| Revisão de produto/arquitetura | Concluída documentalmente; caixa única, canais, funis e requisitos ampliados registrados |
| Pesquisa Meta/Evolution | Fontes oficiais consultadas e inspeção estática de referência; ver PROVIDER_CONTRACT e SOURCES |
| Implementação do CRM | Não iniciada; não há aplicação executável, migrations nem suíte de aplicação |
| Integração real oficial | Não configurada nem testada |
| Business no aparelho/Coexistence | Especificado; elegibilidade e suporte da instalação precisam de homologação |
| Gestão de templates | Especificada; CRUD/submissão/envio reais não executados |
| Testes funcionais | 40 cenários definidos, todos PENDENTE; nenhum resultado de aplicação aprovado |
| Implantação | Nenhuma; não houve mudança em servidor ou envio real |
| Publicação GitHub | afixar/OpenWhats não acessível pela integração consultada (404); sem atualização remota nesta revisão |

## Alterações da revisão

Consolidação de DATA_MODEL/PROVIDER_CONTRACT e prompt inicial; especialistas de integração com papéis distintos. Ampliação de produto, contratos internos e modelo de dados para Meta onboarding, templates completos, respostas prontas, mídia/voz, histórico e Coexistence. Funis independentes dos canais; respostas saem pelo mesmo número; conta Meta e número têm vínculos explícitos.

Revisão independente identificou e corrigiu: aliases PHONE/BSUID comprovados devem resolver contato canônico antes de abrir conversa; pedidos de envio mantêm generation/ativo de origem; interface não inventa telefone para destinatário opaco. Casos adicionais cobrem identidade, mudança de canal e todos os elementos de lote.

## Verificações deste pacote

- Confirmados 42 arquivos na base e ausência de código/aplicação executável.
- Documentos lidos e comparados; fontes primárias e observações do fornecedor registradas.
- Nenhuma credencial real foi incluída; ambiente de exemplo permanece fake e recursos externos desativados por padrão.
- Integridade documental executada: 54 arquivos UTF-8, links internos resolvidos, sem marcadores de conflito; YAML de agentes/regras/skills validado.
- AC-01 a AC-40 são únicos/sequenciais e permanecem PENDENTE.
- Os 42 arquivos do ZIP original foram comparados byte a byte ao commit base do bundle: idênticos.
- `git diff --check` executado sem erros. Verificação final dos arquivos Git/ZIP acompanha o empacotamento de entrega; não equivale a teste de aplicação.

## Pendências que impedem declarar o produto funcional

Selecionar e fixar runtime/dependências, tag/digest Evolution e versões Graph/onboarding. Comprovar capacidades obrigatórias: BSUID, lotes/eventos fora de ordem, autenticação de ambos os saltos, templates externos/paginados e Coexistence. Decidir complemento oficial ou correções necessárias por ADR. Disponibilizar conta/app/números elegíveis de teste, permissões e autorização da rodada real.

Para implantação: definir retenção, metas de carga/latência, RPO/RTO, domínio, segredos, política operacional e licença. Não inferir que aprovação Meta, estabilidade ou preços estão garantidos por esta especificação.

## Próxima ação

Abrir a raiz no Claude Code e executar o fluxo de PROMPT.md: /bootstrap-openwhats, somente fase 0. Criar incrementos pequenos e preencher este estado com arquivos/commit, comandos/resultados reais, falhas, pendências e próximo passo. Homologação real nunca é substituída por mock ou leitura da documentação.
