> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../../CLAUDE_CONTEXT.md).

# Implantação planejada
Dev via Docker Compose, app e worker, MariaDB, Redis e storage local privado; Evolution independente com banco próprio, versão fixada depois do spike. Produção futura em subdomínio próprio, proxy HTTPS, serviços privados, volumes persistentes, usuário sem root e monitoramento. Para AlmaLinux/WHM, inventariar portas, proxy, SELinux, recursos e backups; não alterar Apache/cPanel ou serviços compartilhados automaticamente. Preferir isolamento por VM ou containers se suportado. Documentar comandos reais de instalação/restore após implementação. Não publicar portas DB/Redis/Evolution diretamente na internet. Checklist: secrets, migrations, backup/restore, health, rollback, política Meta, LGPD, revisão humana.


## Gate adicional de integração

Documentar quem recebe primeiro os webhooks, onde assinatura é validada e onde o envelope é persistido antes do ACK. Gateway/adapter corretivo só entra após decisão registrada e teste. Conferir requisitos operacionais/licenciamento da tag Evolution escolhida, armazenamento, privacidade de logs e dependências externas. Health deve distinguir HTTP ativo, token válido, subscription configurada e teste real ponta a ponta.

Antes da liberação preencher metas de volume, latência, retenção, quota de mídia e RPO/RTO. Backup de banco sem objetos não restaura o histórico multimídia. Runbook cobre token revogado, fila atrasada, webhook indisponível, disco cheio, mídia expirada, canal reconectado e envios UNKNOWN. Não executar automaticamente uma mensagem de teste de produção como health check.
