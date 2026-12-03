> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../../CLAUDE_CONTEXT.md).

# Segurança, LGPD e operação
- Auth: Argon2id para senhas, sessão curta e refresh rotativo revogável, cookies Secure/HttpOnly/SameSite quando aplicável, CSRF para operações autenticadas por cookie. Rate limit login e API; MFA planejado.
- RBAC + tenant scope em REST, sockets, jobs, exportação, storage; testar IDOR e usuários removidos. Admin plataforma não recebe acesso automático ao conteúdo.
- Criptografia autenticada de secrets com chave externa ao banco, versionamento/rotação; mascarar logs, erros, telemetria. HTTPS; Evolution/Redis/DB privados; segredos em gerenciador ou env protegido.
- Endpoint Evolution não é URL arbitrária de usuário: allowlist administrativa de hosts/portas, proteção SSRF e egress restrito. Sem TLS desabilitado. CSP, CORS restrito, escaping de mensagens, uploads com limites e malware scan.
- Dados fictícios por padrão. Definir finalidade, base legal, retenção por tenant, exclusão/exportação, acesso mínimo, subprocessadores e resposta a incidentes antes de produção. Não assumir conformidade LGPD automática.
- Logs estruturados com requestId/jobId, sem corpo de chat/token; métricas fila, atraso, falhas, status e saúde. Alertas e DLQ com replay autorizado.
- Backups criptografados de DB e objetos, cópia externa, teste de restore, RPO/RTO definidos antes do go-live. Deploy reversível; migrations compatíveis com versão anterior quando possível. Não executar em servidor existente sem autorização e inventário.
- Dependências e imagens fixadas em versão/digest, lockfile, auditoria de vulnerabilidades e licenças. Revisar termos Meta/Evolution. Não usar dados reais para teste.


## Complementos da revisão 2

- Proteger separadamente Meta→ingresso e Evolution→OpenWhats, inclusive callbacks de templates. O verify_token do GET não autentica o POST. Validar HMAC nos bytes originais, comparação segura e app correto; verificar proteção global do provedor antes da exposição pública.
- Onboarding: sessão curta vinculada ao admin/tenant, origem exata permitida, schema do callback, correlação e uso único do código. Não aceitar domínios por comparação de sufixo ingênua; confirmar propriedade/acesso aos ativos no servidor.
- Redigir logs também na Evolution/proxy, não somente no OpenWhats. Backups, callbacks, DLQ e payloads de erros não podem divulgar tokens ou conversas.
- Acesso à timeline agregada verifica cada canal/fila. Resposta pronta pessoal, template de outra conta e mídia derivada seguem autorização na busca, prévia, download e despacho do job.
- BSUID e identificadores externos preservam escopo e formato. Uniões de contato são explícitas/auditadas e nunca cruzam tenants. Proteger convites/recuperação com hash de token, uso único, expiração, rate limit e respostas neutras.
- Coexistence exige origem comprovada dos echoes; não atribuir autor de CRM sem evidência. Locks de atendimento não impedem que alguém use o aplicativo móvel; mostrar essa limitação ao operador quando relevante.
- Retenção apaga conteúdo e derivados conforme política, mantendo apenas trilhas mínimas permitidas. Histórico não significa armazenamento infinito. Restore deve reaplicar revogações/exclusões posteriores ao backup conforme runbook.
