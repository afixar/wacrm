> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../../../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../../../CLAUDE_CONTEXT.md).

# ADR 0001 — Evolution como transporte oficial

Estado: direção de arquitetura definida pelo projeto; liberação da versão concreta depende da homologação. Revisado em 03/12/2026.

O usuário escolheu Evolution para acelerar o projeto. Isolar o transporte por `MessagingProvider`, manter banco próprio do OpenWhats em MariaDB/TypeORM e não ler tabelas Evolution. Usar apenas a integração oficial Meta; não recorrer a sessão web não oficial.

O spike de capacidades começa na fase 0. Testes reais da instalação ficam na fase 2, conforme autorização/ambiente; Coexistence tem aceites adicionais. Fixar versão/commit/digest, licença e configuração. A existência de um endpoint ou uma release não garante cobertura.

Complementação de gestão Meta e correções de incompatibilidade são tratadas no [ADR 0002](0002-meta-management.md). Preservar um caminho de envio escolhido por operação/canal e impedir reenvio automático por outro transporte depois de timeout.

A caixa de entrada e os pipelines não dependem do provedor. Um canal/número mantém sua identidade; a mudança de transporte não cria um novo contato nem elimina histórico.
