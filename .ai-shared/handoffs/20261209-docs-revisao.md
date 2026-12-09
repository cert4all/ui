# Handoff: revisão geral de documentação (09/12)

- Data: 2026-12-09
- Agente: Claude Code (Fable 5.2), subagente da revisão geral de documentação do portfólio
- Branch: `work/docs-revisao-20261209` (worktree `.claude/worktrees/docs-revisao-20261209`), commit local, **sem push**
- Claim: sem claim (o repositório não usa)

## Por quê

O owner pediu a revisão de toda a documentação de `~/projetos`. Aqui, o `README.md` foi conferido contra os `exports`
do `package.json` e contra o `package.json` da `origin/main` de cada produto.

## O que mudou

- `README.md`, "Como consumir": dizia `npm install github:cert4all/ui` e importar `@cert4all/design-tokens/tokens.css`.
  Cinco dos seis consumidores usam tarball em `vendor/` (`cert4all-ui-0.1.0-<commit>.tgz`); só o Togue segue na
  dependência Git. Nenhum produto instala o `design-tokens`.
- `README.md`, "Consumidores": listava Cert4all (git), Togue, Huga e Stonen. Hoje: Cert4all, Stonen, Daphnis, Hugi e
  Íris por tarball, Togue por Git; o repo `huga` está aposentado. A Íris está no tarball `372fa7d`, atrás do `d97c530`.
- `README.md`: tabela das entradas do pacote (`exports`), `peerDependencies`, seção "Desenvolvimento".
- `src/kit/LEIA-ME.md`: "usado pelo Stonen e pelo Cert4All" passou a listar os cinco produtos.

## Verificação

- `npm ci && npm test`: 15 arquivos, 81 testes, todos passaram.
- `bash scripts/check-licenca.sh`: passou.

## Próximo passo

Owner: promover a branch. Fora deste repo: a Íris pode atualizar o tarball para `d97c530` (decisão de lá).
