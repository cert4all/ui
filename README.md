# @cert4all/ui

Componentes React compartilhados do portfólio Cert4All: o **kit da v2**
(as cinco famílias de tela, `@cert4all/ui/kit`; guia em `src/kit/LEIA-ME.md`) e o "shell"
visual da tela de login (cartão com identidade de marca: barra de cor,
logo/iniciais, título, tagline, rodapé). Extraído do `TenantLogin.tsx` do
Cert4all em 2026-07-26.

O que o pacote exporta (`package.json` → `exports`):

| Entrada | O que é |
|---|---|
| `@cert4all/ui` | `AuthPageBackground`, `TenantAuthCard`, `TenantAuthSplit`, `readableInkOn` (e os tipos das props) |
| `@cert4all/ui/shell.css` | o estilo das telas de entrada |
| `@cert4all/ui/kit` | o kit da v2 (`Moldura`, `ListView`, `Kanban`, `Formulario`, `Dialogo`… a lista é `src/kit/index.ts`) |
| `@cert4all/ui/kit.css` | o estilo do kit inteiro, com a moldura |
| `@cert4all/ui/kit/{base,kit,familias,moldura}.css` | as folhas uma a uma, para o produto com moldura própria |

O código é proprietário (`LICENSE`, `"license": "UNLICENSED"`), embora o repositório no GitHub seja público.

## O que este pacote NÃO é

Não inclui `Input`/`Button`/campos de formulário — cada produto usa os seus
(Cert4all e Togue usam shadcn/ui, Stonen não usa shadcn nenhum). O
formulário em si (campos, botões de SSO, botão de submit) é passado como
`children` — inteira responsabilidade do produto.

Não busca dados (branding do tenant, sessão, etc.) — isso é responsabilidade
do produto. O componente é só apresentacional.

Não inclui as telas de "carregando" ou "tenant suspenso/não encontrado" —
essas não carregam identidade de marca de tenant nenhuma, cada produto
mantém essa marcação localmente (usando `AuthPageBackground` só para o
fundo, se quiser consistência de página).

## Como consumir

Não há registro npm. O jeito em uso (conferido em 2026-12-09) é o **tarball no repo do
consumidor**, com o commit no nome:

```bash
# aqui, na main já promovida
npm pack                                   # gera cert4all-ui-0.1.0.tgz
# no consumidor: copie para a pasta vendor/ dele com o commit no nome e aponte o package.json
#   "@cert4all/ui": "file:vendor/cert4all-ui-0.1.0-<commit>.tgz"
# depois: npm install, e apague o .tgz antigo
```

O `npm ci` do consumidor fica offline e a versão do kit é a do arquivo: mudança aqui **não**
chega a ninguém sozinha. A dependência Git (`npm install github:cert4all/ui`), que era o
mecanismo original, só sobrou no Togue; os outros saíram dela porque o lockfile passava a
resolver por `git+ssh` e travava o `npm ci` de quem não tinha a chave (pendência O14 do Stonen).

**Telas de entrada (`shell.css`).** A folha usa as variáveis `--background`, `--card`,
`--primary`, `--border`, `--radius`, `--destructive` e `--muted-foreground`. Elas vinham do
`@cert4all/design-tokens`, que hoje nenhum produto instala: cada produto define essas
variáveis no próprio CSS, antes de importar a folha.

```css
/* as variáveis acima, do próprio produto (ou "@cert4all/design-tokens/tokens.css") */
@import "@cert4all/ui/shell.css";
@import "tailwindcss"; /* se o produto usar Tailwind */
```

**Kit da v2.** `import … from "@cert4all/ui/kit"` e `@cert4all/ui/kit.css`; os tokens são
`--v2-*`, do próprio kit. O guia é `src/kit/LEIA-ME.md`.

No componente de login:

```tsx
import { AuthPageBackground, TenantAuthCard } from "@cert4all/ui";

<AuthPageBackground>
  <TenantAuthCard
    companyName={tenant.companyName}
    logoUrl={tenant.logoUrl}
    tagline={tenant.tagline}
    primaryColor={tenant.primaryColor ?? "#2F3437"}
    error={error}
    footer={supportBlock}
    pageFooter={<p>© {year} {tenant.companyName}</p>}
  >
    {/* formulário próprio do produto */}
  </TenantAuthCard>
</AuthPageBackground>
```

Sem etapa de build — enviado como código-fonte `.tsx`/`.css` puro, igual ao
`design-tokens`. Funciona porque todo consumidor atual roda Vite + TypeScript.

## Por que não dentro do `design-tokens`

O `design-tokens` tem um não-objetivo explícito registrado no próprio
README dele ("não é biblioteca de componentes React"), decidido de propósito
pra continuar consumível por qualquer stack sem herdar React como
dependência. Este pacote é uma camada separada por cima, para os produtos
que efetivamente compartilham React + a mesma estrutura de tela.

## Nota técnica: `react` como devDependency

`react`/`@types/react` estão em `devDependencies` (não `dependencies`) só
para o TypeScript conseguir resolver os tipos ao desenvolver este pacote
isoladamente ou ao consumi-lo localmente via `file:` (que gera symlink —
a resolução de módulos segue o caminho real, fora do `node_modules` do
consumidor). Por serem `devDependencies`, nenhum consumidor real (por tarball
ou por git dependency, sem symlink) instala uma cópia própria de `react` — a
resolução cai naturalmente no `react` do próprio produto consumidor, sem
risco de duas cópias de React coexistindo. Desde o kit (31/10/2026), `react`,
`react-dom` e `lucide-react` estão também em `peerDependencies`: o produto
precisa ter os três.

## Dois layouts, e o produto escolhe

O pacote expõe **duas** telas de entrada. Elas não se substituem — coexistem, e
trocar de uma para a outra é trocar o `import`.

| | `TenantAuthCard` | `TenantAuthSplit` |
|---|---|---|
| Forma | cartão de 28rem centrado | metade marca, metade formulário |
| Marca do tenant | barra de 8px no topo | meio ecrã, gradiente da cor dela |
| Precisa de `AuthPageBackground` | sim, por fora | não, ele já é a página |

`TenantAuthSplit` foi acrescentado em 2026-09-17 (primeiro consumidor: Cert4all).
`TenantAuthCard` **não** mudou nessa data — Togue, Huga e Stonen continuam com a
aparência que tinham.

### ⚠️ A tinta do painel é medida, não escolhida

A cor primária vem do cadastro e é a EMPRESA que a escolhe. Ela pode ser clara.
`TenantAuthSplit` calcula a tinta (`readableInkOn`, exportada) pela razão de
contraste da WCAG e usa a de maior contraste — branco `#FFFFFF` ou petróleo
`#10222A`.

Consequência para quem consome: **não pinte texto seu de branco fixo sobre a cor
do tenant**. Use `readableInkOn(cor)`. O botão de submit do Cert4all dava 1,7:1
num tenant de marca amarela exatamente por isso.

O gradiente do painel também se afasta da tinta, nunca em direção a ela — um
gradiente que sempre escurece parece seguro e não é: com tinta escura, escurecer
o pé do painel derruba o contraste onde fica o bloco de suporte.

### E o logo segue a mesma medida

`logoOnDarkUrl` é a variante do logo para superfície **escura**. Quem escolhe
entre ela e `logoUrl` é a mesma medida de contraste que escolhe a tinta: se o
texto precisa ser branco, o painel é escuro, e é ali que a variante serve. Sem
`logoOnDarkUrl`, cai em `logoUrl` — tenant com um logo só continua como antes.

⚠️ **O nome é `logoOnDark`, não `darkLogo`.** "Dark logo" pode ser lido como "o
logo de cor escura", e foi exatamente essa ambiguidade que deixou o campo
equivalente do banco (`darkLogoUrl`) parado, resolvido e nunca desenhado. O nome
da prop diz ONDE o logo vai, não como ele é.

Cobertura: `server/tests/login-do-cliente-contraste.test.ts`, no repositório do
Cert4all — inclui o controle positivo (reprova a implementação de branco fixo).

```tsx
import { TenantAuthSplit, readableInkOn } from "@cert4all/ui";

<TenantAuthSplit
  companyName={tenant.companyName}
  logoUrl={tenant.logoUrl}
  tagline={tenant.tagline}
  logoOnDarkUrl={tenant.darkLogoUrl}
  primaryColor={tenant.primaryColor}
  formEyebrow="Bem-vindo de volta"
  formTitle="Acessar o portal"
  error={error}
  asideFooter={blocoDeSuporte}
  pageFooter={<p>© {year} {tenant.companyName}</p>}
>
  {/* formulário próprio do produto */}
</TenantAuthSplit>
```

## Consumidores

Conferido em 2026-12-09 no `package.json` da `origin/main` de cada repo de `~/projetos`. O kit
não mudou de código desde `d97c530` (16/11); os commits seguintes são só de licença.

| Produto | Como depende | O que usa |
|---|---|---|
| **Cert4all** | `file:packages/vendor/cert4all-ui-0.1.0-d97c530.tgz` | `TenantAuthSplit` (`PlatformLogin`), `TenantAuthCard` (`AssinarIris`), `shell.css` e o kit (`Moldura` no backoffice e nas telas da v2) |
| **Stonen** (`apps/web`) | `file:../../vendor/cert4all-ui-0.1.0-d97c530.tgz` | só o kit, pela porta `src/features/v2/kit.ts`. A tela de entrada foi copiada para dentro do Stonen em 2026-09-22 e não vem mais daqui |
| **Daphnis** | `file:vendor/cert4all-ui-0.1.0-d97c530.tgz` | `TenantAuthSplit`, `shell.css` e o kit |
| **Hugi** (`web/ui`; na casca, "Huga") | `file:vendor/cert4all-ui-0.1.0-d97c530.tgz` | `TenantAuthSplit` e o kit (`Moldura`), pela porta `web/ui/src/kit.ts` |
| **Íris** (`app`) | `file:vendor/cert4all-ui-0.1.0-372fa7d.tgz` — **atrás**: é o kit de 31/10, sem a correção do indicador com `href` (`8ff3319`) | `TenantAuthSplit`, `shell.css` e o kit |
| **Togue** | `github:cert4all/ui`, sem ref | `TenantAuthCard` e `shell.css` |

O repo `huga` (o produto antigo de provas, aposentado em 2026-12-08) ainda declara
`github:cert4all/ui`; não conta como consumidor vivo.

⚠️ O Togue aponta para `github:cert4all/ui` **sem ref**, ou seja, para o default branch:
mudança aqui chega nele no `npm install` seguinte. Por isso o layout novo foi componente
NOVO (`TenantAuthSplit`), e não uma troca de aparência do `TenantAuthCard`. Nos produtos de
tarball, a atualização é manual (seção "Como consumir").

## Desenvolvimento

```bash
npm ci
npm test        # vitest; inclui a trava dos exports e a do CSS válido
```

Os guardas do `pre-commit` (`.githooks/`): arquivo grande, caminho de saída e licença
(`scripts/check-licenca.sh`). Depois de mudar o kit, rode a trava "a tela não rola" do Stonen e
do Cert4All antes de atualizar o tarball neles (`src/kit/LEIA-ME.md`).
