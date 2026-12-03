# Baseline verificada — afixar/wacrm

Inspeção estática em 03/12/2026 do commit
[`6dbeb5bf94d4cf01be351272d0d45b64b1a684d4`](https://github.com/afixar/wacrm/commit/6dbeb5bf94d4cf01be351272d0d45b64b1a684d4).
As constatações abaixo descrevem arquivos do repositório. Não representam
teste executado, inspeção de uma implantação ou homologação com a Meta.

## Arquitetura atual e objetivo

| Área | Base existente | Objetivo OpenWhats / efeito na implementação |
| --- | --- | --- |
| Aplicação | Next.js 16.3.8, React 19.2.4, TypeScript | Reutilizar a base; o desenho anterior com NestJS exige decisão de extração, não bootstrap |
| Dependências | `package-lock.json`, Node `>=22.12.0`, `npm@10.9.9` | Usar npm e lockfile existentes; pnpm pertence ao desenho anterior |
| Dados | Supabase/PostgreSQL com migrations SQL | MariaDB/TypeORM exige migração de consultas, tipos e invariantes |
| Serviços de plataforma | Supabase Auth, RLS, Storage, Realtime e RPCs | Mapear cada contrato ao adotar outra persistência; ORM não substitui esses serviços |
| WhatsApp | Meta Graph API direta | Introduzir e homologar o transporte Evolution oficial |
| Isolamento | `account_id`, membros e papéis | Preservar empresa e permissões ao adicionar canais |
| Número de atendimento | Uma configuração WhatsApp por `account` | Vários números/canais dentro da mesma empresa |

Fontes locais: [package.json](../../package.json),
[cliente Supabase](../../src/lib/supabase/client.ts),
[cliente servidor](../../src/lib/supabase/server.ts),
[migração de contas](../../supabase/migrations/017_account_sharing.sql) e
[cliente Meta](../../src/lib/whatsapp/meta-api.ts).

O cliente Meta inspecionado declara Graph API `v21.0`. Esse é um fato sobre
o código, não uma recomendação de versão atual: revalidar suporte e
compatibilidade na implementação. Nenhuma dependência foi instalada ou
atualizada nesta revisão.

## O que foi encontrado e o que falta demonstrar

### 1. Conta, número, caixa e conversa

A [documentação de múltiplas WABAs](../multi-waba.md) descreve várias contas
no mesmo deployment, cada uma com sua configuração WhatsApp. A
[migration 017](../../supabase/migrations/017_account_sharing.sql) impõe
`UNIQUE(account_id)` em `whatsapp_config`; a
[migration 013](../../supabase/migrations/013_whatsapp_config_phone_number_id_unique.sql)
impede compartilhar o mesmo `phone_number_id` entre configurações.

A [migration 036](../../supabase/migrations/036_conversation_contact_dedup.sql)
impõe unicidade de conversa por `(account_id, contact_id)`. Isso difere do
objetivo de um chat por contato/canal. Não foi localizada uma entidade
`channel_id` correspondente ao desenho OpenWhats nos módulos inspecionados.

**Trabalho necessário:** introduzir canais, migrar vínculos, rever índices
e permissões, preservar o número de saída e permitir filtros numa caixa
unificada. Criar contas independentes por número não entrega essa
experiência de empresa com múltiplos canais.

### 2. Conexão Meta e Evolution

Existem [configuração/registro do número](../../src/app/api/whatsapp/config/route.ts),
[diagnóstico](../../src/app/api/whatsapp/health/route.ts),
[envio](../../src/lib/whatsapp/send-message.ts) e
[webhook](../../src/app/api/whatsapp/webhook/route.ts) com Meta direta.
Não foi localizada implementação Evolution nos módulos inspecionados.

**Trabalho necessário:** definir adapter e contrato por versão, mapear
operações que precisam de gestão Meta direta, validar cada fronteira de
eventos e tratar revogação/reconexão. O conector existente não comprova um
fluxo Embedded Signup implementado dentro do produto.

### 3. Business no aparelho e Coexistence

A busca nos módulos de WhatsApp, schema e documentos relevantes não
localizou onboarding específico de Coexistence, tratamento de
`smb_message_echoes` ou sincronização de histórico do aparelho. O
[webhook atual](../../src/app/api/whatsapp/webhook/route.ts) tem caminhos
para templates, mensagens/contatos e status.

**Trabalho necessário:** implementar/verificar o fluxo oficial de
Coexistence, identidade do canal, echoes, origem da mensagem, importação
quando oferecida, reconexão e prevenção de automações duplicadas. Não
declarar funcionamento com o app Business nem recuperação de histórico
antigo a partir da presença da integração Cloud API.

### 4. Gestão de templates

Há código para [submissão](../../src/app/api/whatsapp/templates/submit/route.ts),
[sincronização](../../src/app/api/whatsapp/templates/sync/route.ts),
[edição/exclusão](../../src/app/api/whatsapp/templates/[id]/route.ts) e
[eventos de status, qualidade e componentes](../../src/lib/whatsapp/template-webhook.ts).
O catálogo usa ID Meta, nome e idioma; a
[migration 057](../../supabase/migrations/057_message_templates_account_unique.sql)
define unicidade por conta/nome/idioma.

A submissão inspecionada bloqueia explicitamente a categoria
`Authentication`. O [guia multi-WABA](../multi-waba.md) registra
`META_APP_ID` global e uma limitação de upload de amostras de cabeçalho
quando as contas usam apps Meta diferentes.

**Trabalho necessário:** aproveitar o ciclo existente e validar os
componentes prometidos, restrições, paginação, sincronização externa,
escopo WABA e revalidação antes do envio. Não prometer gestão de todos os
formatos de template com base na existência do editor.

### 5. Mensagens predefinidas

Existem [CRUD de respostas rápidas](../../src/app/api/quick-replies/route.ts),
[edição/exclusão](../../src/app/api/quick-replies/[id]/route.ts) e
[seletor no compositor](../../src/components/inbox/quick-reply-picker.tsx).
O catálogo é compartilhado por conta e suporta tipos `text` e `interactive`,
conforme [migration 035](../../supabase/migrations/035_interactive_messages.sql).

**Trabalho necessário:** mapear escopos pessoal/equipe/empresa, variáveis,
anexos e revisão de rascunho exigidos pelo OpenWhats. A implementação
encontrada não comprova snippets multimídia. Respostas rápidas continuam
distintas de templates aprovados pela Meta.

### 6. Multimídia e gravação de voz

O [compositor](../../src/components/inbox/message-composer.tsx) contém
upload e gravação Ogg/Opus; o [cliente Meta](../../src/lib/whatsapp/meta-api.ts)
tem caminhos de imagem, vídeo, documento e áudio. Existe
[espelhamento de mídia recebida](../../src/lib/whatsapp/mirror-inbound-media.ts),
com falha tratada como best effort.

O desenho de storage atual usa URLs públicas para `chat-media`, como
registrado nas migrations [023](../../supabase/migrations/023_chat_media.sql)
e [039](../../supabase/migrations/039_inbound_media_mirror.sql) e no
[upload de mídia](../../src/lib/storage/upload-media.ts). A
[migration 043](../../supabase/migrations/043_storage_scoped_select.sql)
ajusta políticas SELECT; isso não é uma mudança do bucket para privado.
Esta é uma observação do modelo de armazenamento no código, sem inspeção
de arquivos ou políticas de uma implantação real.

**Trabalho necessário:** transição para mídia privada conforme o requisito
OpenWhats, com preservação de histórico e acesso legítimo pelo provedor.
Comprovar cada tipo/codec/navegador, cancelamento, recuperação, retenção e
autorização de download. Espelhamento best effort não garante, por si só,
que todo anexo permanecerá disponível no histórico.

### 7. Pipelines, etapas e históricos

Há [Kanban e movimentação de negócios](../../src/components/pipelines/pipeline-board.tsx),
[configuração de pipeline](../../src/components/pipelines/pipeline-settings.tsx)
e [histórico de mensagens](../../src/components/inbox/message-thread.tsx).
Pipeline/negócio e conversa já são entidades distintas. Também existem
notas de contato e registros de execução de automações/flows.

A movimentação inspecionada atualiza `deals.stage_id`. Não foi localizada
uma trilha imutável completa de mudanças de etapa, atribuições e
encerramentos que satisfaça, por si só, a timeline solicitada.

**Trabalho necessário:** definir eventos e autoria, tratar concorrência,
transferência, fechamento/reabertura, busca e exportação. Histórico interno
do CRM e importação de conversas do aparelho são entregas diferentes.

### 8. Identidade e deduplicação

O fork já possui [resolução de identidade](../../src/lib/whatsapp/wa-identity.ts)
para telefone/BSUID e contatos sem telefone, além de
[resolução de conversa](../../src/lib/whatsapp/resolve-conversation.ts).
Migrations [040](../../supabase/migrations/040_contact_business_scoped_user_id.sql),
[037](../../supabase/migrations/037_webhook_broadcast_reliability.sql) e
[054](../../supabase/migrations/054_webhook_status_integrity.sql) tratam
unicidade de identidade/mensagem e status recebidos fora da ordem esperada.

**Trabalho necessário:** preservar esses recursos ao introduzir canais e
escopo de portfólio/WABA. Conferir correlação de aliases, destinatários
opacos e índices em todos os modos prometidos. Não recriar uma solução que
exija telefone onde a base já admite sua ausência.

### 9. Durabilidade e política de saída

No caminho inspecionado, o [webhook](../../src/app/api/whatsapp/webhook/route.ts)
agenda processamento com `after()` após preparar a resposta HTTP; não foi
localizada persistência durável do envelope antes desse reconhecimento.
O [envio comum](../../src/lib/whatsapp/send-message.ts) chama a Meta antes
de persistir a mensagem local, sem outbox transacional nessa trajetória.
Essas observações descrevem a ordem das operações; não são resultados de
um ensaio de falha.

**Trabalho necessário:** demonstrar recuperação de falhas, durabilidade,
tratamento de resultado incerto e revalidação de políticas em todos os
caminhos de envio. Deduplicação de registros não resolve sozinha a perda
de um evento ou a confirmação externa seguida de falha no banco.

### 10. Testes e entrega

O [package.json](../../package.json) oferece lint, typecheck, Vitest e
build. Há testes de rotas/helpers e workflows de
[CI](../../.github/workflows/ci.yml) e
[migrations](../../.github/workflows/migrations.yml).

**Estado desta revisão:** não executados. Presença de arquivos de teste
não equivale a aprovação. Os 40 cenários de aceite do OpenWhats continuam
pendentes de execução rastreável no ambiente e no modo correspondentes.

## Consequência para o Claude

Há uma base relevante para reutilizar. As maiores adaptações são
multicanal, transição de persistência/serviços, adapter Evolution,
Coexistence, histórico de atividades, mídia privada e durabilidade.
Siga [ADOPTION_PLAN.md](ADOPTION_PLAN.md) e mantenha o código atual como
ponto de partida; a referência antiga descreve o objetivo e seus critérios.
