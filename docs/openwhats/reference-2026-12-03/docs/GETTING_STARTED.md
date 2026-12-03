> **Referência arquivada — 03/12/2026.** Este conteúdo registra o pacote separado OpenWhats, que ainda não continha uma aplicação. O estado atual do `wacrm` está em [BASELINE.md](../../BASELINE.md). Não executar o bootstrap desta referência neste repositório. Para implementar, seguir [CLAUDE_CONTEXT.md](../../CLAUDE_CONTEXT.md).

# Como iniciar este pacote no Claude Code

O projeto chama-se **OpenWhats**. Este pacote contém documentação e instruções, ainda sem `package.json`, aplicação ou dependências instaláveis. `git clone https://github.com/SEU-USUARIO/wacrm.git` é um exemplo com marcador de usuário e outro nome de projeto; não é o endereço verificado do OpenWhats.

## Opção 1 — arquivos ZIP

Extrair `OpenWhats-engenharia.zip`, abrir a pasta `OpenWhats` no Claude Code e executar dentro do Claude:

```text
/bootstrap-openwhats
```

O Claude deve ler o prompt e entregar somente a fase 0: base executável, configuração, provider fake, ambiente local e gates. Não conectar produção nem enviar mensagens reais nessa etapa.

## Opção 2 — histórico Git completo

Com `OpenWhats.git.bundle` baixado no diretório atual e Git instalado:

```bash
git clone OpenWhats.git.bundle OpenWhats
```

Depois:

```bash
cd OpenWhats
```

Abrir essa pasta no Claude Code. Se a CLI `claude` estiver instalada, pode iniciá-la com `claude`; dentro dela executar `/bootstrap-openwhats`.

A pasta de destino deve ser nova. Se já houver alterações próprias em outro checkout, comparar e integrar em uma branch, sem sobrescrever os arquivos por cima. O bundle é um repositório transportável; sua origem local não é um repositório GitHub publicado.

## Instalação depois da fase 0

O gerenciador definido é **pnpm**. A fase 0 precisa criar `package.json`, configuração de workspace, lockfile e scripts, além de fixar uma versão compatível de runtime/pnpm. Não executar `npm install` nesta base de documentação nem manter lockfiles de npm e pnpm em paralelo.

Somente quando existir lockfile válido, uma nova instalação pode usar:

```bash
pnpm install --frozen-lockfile
```

Build, testes e comandos para iniciar a aplicação devem ser documentados pelo Claude depois que forem implementados e executados. A engenharia lista comandos alvo; não representa sucesso de execução.

## GitHub

O destino anteriormente citado, `afixar/OpenWhats`, não estava acessível pela integração consultada nesta revisão. Não houve criação ou push remoto. Um endereço com `SEU-USUARIO` não resolve esse acesso. Para publicar ou clonar remotamente, usar o endereço real de um repositório existente e autorizado; não inventar sua disponibilidade.

## Próximas fases

Após o gate da fase 0, seguir [ROADMAP.md](ROADMAP.md) com `/implement-phase` ou `/implement-feature`. Manter [STATUS.md](STATUS.md) e [FEATURE_MATRIX.md](FEATURE_MATRIX.md) coerentes com o que foi realmente implementado/testado. O contrato de integração é [PROVIDER_CONTRACT.md](PROVIDER_CONTRACT.md).
