> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../../CLAUDE_CONTEXT.md).

# Multimídia — contrato de produto e homologação

Implementação pendente. Cada tipo prometido precisa funcionar em recebimento, envio, persistência, visualização e controle de acesso. Uma rota do fornecedor existir não comprova a cadeia inteira.

## Matriz de escopo

| Tipo | Experiência exigida | Verificação específica |
|---|---|---|
| Imagem | Selecionar/colar, prévia, legenda quando permitida, ampliar e baixar | MIME real, dimensões, transparência e limite efetivo |
| Documento | Upload, nome seguro, tamanho, download; prévia PDF quando viável | Tipos homologados; outros arquivos não são anunciados como suportados |
| Áudio | Anexar, tocar, pausar, duração e download | Container/codec, compatibilidade com navegadores e dispositivos |
| Voz gravada | Solicitar microfone, gravar, parar, ouvir, descartar e enviar | Formato realmente emitido por cada navegador; conversão controlada para voz quando necessária |
| Vídeo | Upload, player, prévia, legenda e download | Codec/duração/dimensões/tamanho; falha legível se não reproduzível |
| Contato/localização/reação/botão/lista | Renderização estruturada e envio apenas quando homologados | Capacidade independente por tipo, direção e versão |
| Figurinha ou tipo desconhecido | Receber sem quebrar o chat; exibir quando seguro, caso contrário placeholder | Não prometer envio só por conseguir receber |

Referência documental consultada em 03/12/2026: Meta publica limites de 5 MB para imagens suportadas, 16 MB para áudio/vídeo e 100 MB para documentos suportados; voz usa Ogg/Opus. Os limites operacionais devem ser o menor entre Meta, Evolution, proxy, armazenamento e política do tenant. Confirmar a versão e os formatos na homologação; não colocar valores dispersos no frontend. Fontes: [Media](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-phone-numbers/media), [Audio](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/audio-messages), [Documents](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/document-messages).

## Entrada e armazenamento

Persistir o evento e a referência de mídia antes do processamento pesado. Worker baixa com credencial no servidor, autentica o destino e verifica tamanho, MIME real/checksum e conteúdo suspeito. URLs e IDs do fornecedor expiram; não usá-los como armazenamento definitivo. Guardar o arquivo em storage privado e ligar ao tenant/mensagem. Se expirar antes da coleta, preservar o evento com estado `unavailable`, motivo e possibilidade real de recuperação, sem link quebrado ou alegação de arquivo salvo.

Estados do ativo: `pending`, `uploading`, `scanning`, `converting`, `ready`, `quarantined`, `failed`, `expired`, `deleted`. Estes são estados internos, não status de entrega WhatsApp. Não permitir download/preview de arquivo em quarentena. Miniaturas e derivados também pertencem ao tenant e à mesma política de retenção.

## Saída

Upload com progresso e cancelamento até a submissão; validação novamente no backend. Não confiar na extensão enviada pelo navegador. Prévia após processamento e ação explícita de enviar. Associar ativos temporários a uma sessão/autoria autorizada antes de vinculá-los à mensagem. Coletar arquivos órfãos sem apagar os que estão ligados a envios em andamento.

Amostra de mídia para aprovação de template e arquivo de chat são fluxos distintos; seguir [TEMPLATES.md](TEMPLATES.md). Caso a Evolution exija URL para buscar mídia, usar endpoint temporário autenticado ou URL assinada de curta validade, rede privada quando possível e sem tokens no log. Nunca transformar todo o bucket em público.

## Voz, conversão e compatibilidade

Gravação exige contexto seguro e autorização de microfone; recusa não impede usar o chat. Testar Chrome/Edge desktop, Chrome Android e Safari iOS nas versões adotadas. Conversão roda em worker isolado, sem shell com valores de usuário, com limite de CPU/tempo/tamanho; preservar referência ao original conforme retenção. Não tratar arquivo WebM/AAC produzido pelo navegador como Ogg só mudando extensão.

Transcrição automática no OpenWhats não está no escopo. Status `played` só aparece se o provedor emitir e o adaptador o conservar; nunca inferir que o destinatário ouviu pelo player local. Fallback deve ser explícito para tipo realmente suportado, sem reenviar após resultado incerto.

## Segurança e aceite

- Download autorizado no backend, URL temporária, Content-Disposition seguro e prevenção de XSS/MIME sniffing.
- SSRF: permitir apenas hosts e portas aprovados, validar resolução IP/redirects e bloquear destinos internos não autorizados; exceções privadas do provedor devem ser registradas e limitadas.
- AC-14 a AC-17: arquivos válidos e inválidos, limites, microfone negado, conversão, mídia expirada, falha de rede, isolamento e reprodução real nos navegadores alvo.
- Testar integração oficial real com cada tipo obrigatório, tanto em Cloud API quanto na modalidade Coexistence habilitada.
