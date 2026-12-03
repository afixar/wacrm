# Primeiro trabalho no Claude

Use o texto abaixo com a raiz do `afixar/wacrm` aberta. É uma tarefa de
continuação da aplicação existente; não execute o bootstrap da referência.

```text
Continue o OpenWhats neste fork wacrm.

Leia AGENTS.md, CLAUDE.md, docs/openwhats/BASELINE.md,
docs/openwhats/STATUS.md e docs/openwhats/ADOPTION_PLAN.md.
Use docs/openwhats/llms.txt para localizar especificações adicionais.

Execute o incremento A0: confirme a base real, os scripts, as migrations
e as dependências de Supabase. Prepare e valide o ambiente de estudo com
dados sintéticos, registre os comandos executados e diferencie falhas
preexistentes de novas falhas. Se uma dependência não estiver disponível,
registre o bloqueio exato e avance nos itens independentes.

Prepare os ADRs e o backlog para:
1. Vários canais/números por empresa, chat por contato/canal e funis
   independentes; migração da configuração e das conversas existentes.
2. Evolution em modo oficial, conector Meta, templates e Coexistence,
   preservando a origem de cada envio e o suporte a identidades sem telefone.
3. MariaDB/TypeORM, incluindo consultas, RLS/Auth, RPC, tempo real, storage,
   busca, preservação de dados e rollback.

Inspecione o código antes de declarar uma lacuna; já há funcionalidades
de templates, respostas prontas, mídia, CRM e BSUID. Use a matriz de
aceite para avaliar o que falta e não marque nada homologado sem execução.

Nesta tarefa, não substitua a aplicação por monorepo, não migre banco
nem transporte e não execute envios reais ou deploy. Entregue a baseline
reproduzível, os ADRs, as evidências e a próxima fatia de implementação.
Atualize docs/openwhats/STATUS.md ao concluir.
```
