> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../../CLAUDE_CONTEXT.md).

# Modelo lógico canônico

Especificação a converter em entidades/migrations; nenhuma entidade está implementada. `DATA.md` é apenas referência a este arquivo. Nomes em snake_case são propostas internas, não objetos da Meta.

## Invariantes

- Dados de negócio têm `tenant_id NOT NULL`; chaves e referências incluem tenant quando aplicável. `users` é identidade global de login, e `memberships` define acesso a cada tenant. Jobs, exportações e eventos carregam tenant validado no servidor.
- Telefone é opcional no contato. Identidade externa é string opaca, tipada e escopada ao portfólio/conta apropriado; BSUID não é um telefone nem pode ser compartilhado entre empresas. Não juntar contatos automaticamente só por nome ou username.
- Instância/canal não são contato. Um contato pode ter conversas em números distintos; um número Coexistence tem um canal lógico, com origem app/CRM nas mensagens.
- Modelo da conta Meta está em transição: registrar IDs e tipo retornados pela versão, preservar compatibilidade `waba_id`/Messaging account e não inventar transformação de IDs.
- Entidades têm id, timestamps e version quando mutáveis. Use strings/inteiros/decimais portáveis e tipos verificados no MariaDB; `utf8mb4`, UTC, `synchronize=false` e migrations append-only.

## Acesso e configuração

| Entidade | Conteúdo e constraints essenciais |
|---|---|
| tenants | Nome, slug único, timezone, estado e políticas |
| users / memberships | Login/hash e vínculo unique tenant+user, papel, ativo; owner de negócio deve ser membro do tenant |
| auth_sessions / account_tokens | Refresh rotativo com hash, revogação, expiração; convites/recuperação de uso único com hash e propósito |
| teams / team_members | Equipe organizacional e membros; visibilidade de respostas prontas e acessos |
| queues / queue_members | Fila operacional, membros elegíveis, disponibilidade, carga/limites, versão para atribuição concorrente |
| business_calendars | Timezone, horários/feriados por tenant/fila; parametriza SLA e ausência |
| provider_connections | Endpoint aprovado, tipo, versão/tag/digest, secret_ref, estado e capacidades homologadas |
| meta_accounts | Tenant, business_portfolio_id, messaging_account_id/waba_id compatível, whatsapp_account_id opcional, app_ref, estado |
| meta_credentials | Referência criptografada, escopos, fingerprint não sensível, expiração conhecida e última validação; sem token em resposta API |
| onboarding_sessions | Tenant+admin, nonce hash, configuração/flow, expiração, resultado; código de autorização não persiste em texto claro |
| channels | Tenant, meta_account, provider_connection, instance_ref, phone_number_id, display_number, modo CLOUD_API/COEXISTENCE, estado, generation |
| channel_capabilities | Canal/versão/operação/direção, documented/tested/blocked, evidência, motivo e data |

Vínculo de ativo comercial deve impedir conexão indevida entre tenants. Não impor unicidade global de uma conta compartilhável sem investigar o modelo autorizado; todo compartilhamento requer mapeamento explícito e teste. O roteamento de um número/instância para um tenant não pode ser ambíguo.

## Atendimento e identidade

| Entidade | Conteúdo e constraints essenciais |
|---|---|
| contacts | Nome, campos de cadastro e phone_e164 opcional; arquivamento e regras de merge auditado |
| contact_identities | Contact, kind (PHONE/BSUID/PROVIDER), valor opaco, identity_scope; unique tenant+scope+kind+value |
| channel_contacts | Canal+contato canônico, identidades verificadas associadas, última interação oficial elegível, `service_window_expires_at`, fonte/evento; unique tenant+channel+canonical_contact_id |
| conversations | Canal+contato/identidade, fila, responsável, status operacional, opened/closed, unread projection, version |
| active_conversation_slots | Unique tenant+channel+canonical_contact_id, conversation_id; trava portável para uma conversa corrente por contato/canal |
| conversation_events | Evento operacional de fila/atribuição/estado, autor ou origem, antes/depois mínimo, data, correlation_id |
| conversation_read_states | Unique tenant+conversation+user, cursor monotônico e versão; leitura interna não é recibo Meta |
| messages | Conversa/canal, direction, origin (CRM/BUSINESS_APP/CUSTOMER/HISTORY_IMPORT/SYSTEM), tipo, conteúdo, external_id nullable, status, occurred_at/received_at, actor nullable, reply_to_external_id, import_ref |
| message_requests / send_attempts | Intento imutável, client_request_id unique tenant+channel, payload_hash, channel_generation, origem/phone_number_id/meta_account snapshot, estado, provider selecionado, tentativas e resultado incerto |
| message_status_events | Eventos remotos com external_id, status, timestamp, raw_status, event_key; aceita chegar antes da mensagem |
| media_assets / message_attachments | Objeto privado, MIME/tamanho/checksum, estado de scan/conversão, derivados, retention_until, refs de provedor e origem |
| notes / tags / contact_tags / conversation_tags | Notas internas editáveis por permissão com revisão, etiquetas próprias do CRM |
| consent_events | Canal/identidade/escopo, finalidade, evidência, concedido/retirado, fonte e instante; a política decide aplicabilidade |

`external_id` pode não existir antes do aceite. Garantir unicidade quando presente por tenant+canal+namespace+external_id; validar semântica de NULL no motor escolhido. Não deduplicar mensagens pelo texto. O mesmo wamid em echo e retorno de envio deve atualizar a mesma mensagem. Import sem ID confiável precisa chave de proveniência, sem colidir com tráfego vivo.

Resolver aliases PHONE/BSUID comprovados para o contato canônico antes de adquirir o slot. Identidades não comprovadas continuam separadas. Merge de contatos exige transação, revalidação de escopos e resolução explícita de dois atendimentos ativos: preservar vínculos/eventos e escolher o atendimento corrente sem apagar mensagens. Não abrir dois chats porque um evento usa telefone e outro usa BSUID da mesma pessoa já correlacionada.

O canal não muda silenciosamente de número/ativo. Outro número exige novo canal; reconexão incrementa generation conforme ciclo de credencial/instância. O worker compara generation e ativos do pedido com o canal atual e bloqueia divergência até reconciliação; não envia pedidos históricos pelo novo remetente.

Não usar uma fila de mensagens como única fonte da janela. Se houver uma conversa encerrada, a próxima não pode esquecer o último evento válido do canal/identidade. A projeção de status não regride por evento atrasado; eventos brutos são preservados por retenção definida. `UNKNOWN` é incerteza local, não um status da Meta.

## Templates e conteúdo reutilizável

| Entidade | Conteúdo e constraints essenciais |
|---|---|
| templates | Tenant+meta_account, provider_template_id nullable, name, language, categoria remota, status remoto, qualidade, rejection_reason, sync_at |
| template_revisions | Rascunho/version, componentes/parâmetros/exemplos, media_sample_refs, autor, submission_request_id e resposta sanitizada |
| template_events | Mudança remota/local de status/categoria/componentes, fonte, data, dedup; preservar valor remoto não reconhecido |
| quick_replies | Título, atalho, categoria, texto, visibilidade/dono, ativo, versão; unicidade por escopo e dono |
| quick_reply_assets / revisions | Anexos e revisões do conteúdo; autor/data; snapshot no envio não depende do catálogo atual |
| automation_rules | Evento, condições/horário, ação, ativo, frequência, versão; somente ações explícitas do escopo |

Templates pertencem à conta de mensageria. Números da mesma conta usam o mesmo catálogo por referência; não replicar recursos remotos por canal. Rascunho local e estado remoto são campos diferentes. Mensagem enviada guarda conteúdo/versão/parâmetros efetivamente usados, com política de retenção de conteúdo.

## CRM e histórico

| Entidade | Conteúdo e constraints essenciais |
|---|---|
| pipelines / stages | Processo, nome, ordem, ativo; stage referencia pipeline no mesmo tenant |
| deals | Contato, pipeline/stage, owner, amount decimal/currency, outcome OPEN/WON/LOST, loss_reason, version |
| deal_conversations | Relações explícitas com conversas; criação idempotente de oportunidade |
| deal_events | Criação/alteração/etapa/resultado/responsável, ator, antes/depois mínimo e tempo |
| tasks | Contato/negócio opcional, responsável membro, vencimento, estado, conclusão e version |
| custom_field_definitions / values | Campos básicos de contato/negócio (texto, número, data, seleção); validação de tipo e escopo |
| history_imports / imported_items | Modo, consentimento, período, job/cursor, proveniência, estado e dedup |
| export_jobs / retention_actions | Solicitante, escopo autorizado, snapshot de permissões revalidado, expiração, conclusão e auditoria |
| audit_logs | Ações administrativas e eventos de acesso sensível; metadados redigidos, nunca o chat inteiro |

Timeline é uma projeção dos eventos de domínio e mensagens, com paginação estável `(occurred_at, id)`. Não copiar todo o conteúdo para audit_logs. Exclusão/retenção alcança conteúdo, mídia, derivados, índices e exportações; trilhas mínimas seguem política definida, sem promessa de armazenamento eterno.

## Entrega confiável

`webhook_inbox`: escopo de conta/canal, event_key, origem/autenticidade, envelope protegido, recebimento, estado e tentativas; unique escopo+event_key. Envelope em lote gera itens individuais rastreáveis. `outbox`: event_id, aggregate, operação, payload interno, next_attempt_at, tentativa, estado e lease. Jobs de mídia/import/automação só trabalham com referências verificadas, não tokens serializados em fila.

Índices: tenant+canal+estado+last_message_at; tenant+responsável+estado; tenant+conversation+occurred_at+id; tenant+pipeline+stage; identidade externa por escopo; fila de outbox por estado/next_attempt_at. Migrations devem comprovar constraints compostas, concorrência, consultas paginadas e ausência de cruzamento de tenants no MariaDB real.
