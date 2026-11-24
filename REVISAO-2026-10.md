# RevisÃ£o de qualidade â€” outubro de 2026 (v1.1.0 â†’ v1.2.0)

## Resumo para o Nei

1. O app roda bem no computador e, sem Supabase, guarda tudo em arquivos na pasta `data/`. Montar e compilar funcionam sem erro.
2. Ler uma histÃ³ria, criar outra no editor (personagem, fundo, fala, nova cena, salvar), os modos criativos e a gamificaÃ§Ã£o (XP, conquistas, desafios) funcionam.
3. No celular estava ruim: no leitor tudo ficava sobreposto e os editores nem cabiam na tela. Agora dÃ¡ para ler e criar pelo celular.
4. TambÃ©m corrigi um erro que aparecia em todas as pÃ¡ginas, coloquei uma tela de "Fim!" no leitor e o salvamento automÃ¡tico parou de criar histÃ³rias vazias.
5. Hoje o site estÃ¡ fora do ar (o Vercel responde 402). DÃ¡ para publicar no GitHub Pages, de graÃ§a, com 1 a 2 dias de trabalho. Mas aÃ­ cada aparelho guarda sÃ³ as prÃ³prias histÃ³rias.

## Como foi testado

- `npm run build` (Next 16.1.6, Turbopack) e `next start` numa cÃ³pia do repositÃ³rio na pasta temporÃ¡ria, sem `.env.local`. Assim, as histÃ³rias de teste nÃ£o caÃ­ram no `data/` do repo.
- Playwright com Chromium headless, em 390Ã—844 (celular, com toque) e 1366Ã—800, cobrindo `/`, `/reader/demo` do comeÃ§o ao fim, `/editor/new` (tÃ­tulo, personagem Alice, fundo, narrador, fala, arrastar sprite, nova cena, salvar), a home depois de salvar, `/create` e `/create/decoration/new` (adicionar item), `/gallery`, `/challenges`, `/events`, `/profile` e `/dashboard`, alÃ©m de rotas inexistentes.
- Antes das correÃ§Ãµes: erro de hidrataÃ§Ã£o React #418 em quase todas as pÃ¡ginas, um `pageerror` em `/create/<modo-invÃ¡lido>/new`, rolagem lateral no celular no editor (581 px), na galeria (411 px) e no modo criativo (662 px), e o seletor de fundo no celular nÃ£o abria para clique.
- Depois das correÃ§Ãµes: nenhum `pageerror`, nenhuma rolagem lateral nas 24 combinaÃ§Ãµes de rota e tela, e o fluxo completo do editor passa nos dois tamanhos. Os Ãºnicos "erros" que sobraram sÃ£o prefetch `_rsc` cancelado ao fechar a aba e o 404 esperado das rotas inexistentes.
- Lint: 21 â†’ 12 problemas (16 â†’ 7 erros). Os 7 que restam sÃ£o regras do React Compiler sobre padrÃµes antigos e nÃ£o afetam o build.
- O projeto nÃ£o tem testes automatizados nem CHANGELOG. O histÃ³rico de versÃµes fica na tabela do README, que foi atualizada.
- Screenshots em `revisao/shots/`, fora do git: os `ANTES-*` mostram como era, os outros mostram o estado atual.

## O que funciona

- Leitor: fundo com transiÃ§Ã£o, sprites animados, narrador, balÃµes estilo HQ (no desktop), legenda, setas, teclado, swipe e estrelas de progresso.
- Editor de histÃ³rias: 10 categorias de sprites, busca, 15 fundos, diÃ¡logos com seletor de personagem, timeline de cenas, salvar (grava `data/stories/<uuid>.json`) e "Ver histÃ³ria".
- Modos criativos (decoraÃ§Ã£o, construÃ§Ã£o, cidade, moda, campo), com galeria de projetos.
- GamificaÃ§Ã£o local (localStorage): XP, nÃ­vel, moedas, conquistas com popup, desafios diÃ¡rios e semanais que se renovam, eventos da semana e perfil.
- Painel do educador (missÃµes e regras de uso).
- Sem Supabase, o `storageAdapter` cai automaticamente no armazenamento em arquivo. O Supabase nÃ£o Ã© obrigatÃ³rio.

## O que estava quebrado e foi corrigido

| # | Problema | CorreÃ§Ã£o (arquivo:linha) |
|---|----------|--------------------------|
| 1 | Erro de hidrataÃ§Ã£o React #418 em todas as pÃ¡ginas depois de ler ou criar algo. O `GameProvider` lia o `localStorage` jÃ¡ no primeiro render. | Estado neutro no servidor e carregamento do progresso sÃ³ depois de montar. A gravaÃ§Ã£o sÃ³ comeÃ§a depois de carregar, para nÃ£o apagar o progresso salvo. `src/lib/GameContext.tsx:111`, `:122`, `:170` |
| 2 | `/create/<modo-inexistente>/new` quebrava a pÃ¡gina (`Cannot read properties of undefined (reading 'includes')`). | Aviso amigÃ¡vel "Esse modo de criaÃ§Ã£o nÃ£o existe" com botÃ£o para `/create`. `src/app/create/[mode]/[id]/page.tsx:97` |
| 3 | Leitor sem fim: na Ãºltima cena o botÃ£o "Toque para continuar" nÃ£o fazia nada. | Tela "Fim! â­" com "Ler de novo" e "InÃ­cio". `src/components/Reader/SceneView.tsx:50`, `:247` |
| 4 | Leitor no celular: sprites com `35vh` (~295 px) dentro de uma cena de ~219 px, cobrindo tudo. | `maxHeight: min(35vh, 30vw)`. No desktop nada muda. `src/components/Reader/SpriteLayer.tsx:71` |
| 5 | Leitor no celular: narrador, dois balÃµes, legenda e tÃ­tulo ficavam sobrepostos. | No celular as falas aparecem sÃ³ na legenda (os balÃµes continuam no `sm+`), e o tÃ­tulo de abertura foi para o centro. `src/components/Reader/DialogueBox.tsx:120`, `SceneView.tsx:162` |
| 6 | A legenda trocava a cada 600 ms e o primeiro toque revelava todas as falas de uma vez, entÃ£o a crianÃ§a nÃ£o conseguia ler. | Fala seguinte a cada 2,2 s, e cada toque mostra a prÃ³xima fala. `src/components/Reader/DialogueBox.tsx:215`, `:222` |
| 7 | O botÃ£o "Toque para continuar" ficava em cima da legenda. | A Ã¡rea de toque ficou mais alta, com o botÃ£o acima da legenda. `src/components/Reader/DialogueBox.tsx:306` |
| 8 | Editor de histÃ³rias e modo criativo inutilizÃ¡veis no celular: 3 colunas em 390 px, rolagem lateral e o modal de fundo fora da tela. | Layout empilhado abaixo de `md` (canvas primeiro, painÃ©is depois), toolbar com quebra de linha e modais com largura mÃ¡xima. `src/components/Editor/SceneEditor.tsx:333`, `SpritePanel.tsx:76`, `BackgroundSelector.tsx:36`, `src/components/Creative/CreativeEditor.tsx:206`, `ItemPalette.tsx:110`, `ItemControls.tsx:14` |
| 9 | Arrastar sprites ou itens sÃ³ funcionava com mouse. | Eventos de mouse trocados por pointer events, com `touchAction: none`. `src/components/Editor/SceneEditor.tsx:343`, `:376`, `src/components/Creative/CreativeCanvas.tsx:97`, `:136` |
| 10 | No modo criativo sÃ³ dava para adicionar item arrastando (HTML5 drag, que nÃ£o existe no toque). | Tocar ou clicar no item da paleta coloca o item no centro. `src/components/Creative/ItemPalette.tsx:146`, `CreativeEditor.tsx:208` |
| 11 | BotÃµes de remover (âœ• do sprite, da cena e da fala) sÃ³ apareciam com hover, invisÃ­veis no toque. | `pointer-coarse:opacity-100`. `src/components/Editor/SceneEditor.tsx:398`, `Timeline.tsx:41`, `DialogueEditor.tsx:102` |
| 12 | O auto-save gravava a cada 30 s mesmo sem mudanÃ§a: sÃ³ abrir `/editor/new` jÃ¡ criava uma "Nova HistÃ³ria" vazia. | SÃ³ salva se o conteÃºdo mudou. `src/components/Editor/SceneEditor.tsx:85`, `src/components/Creative/CreativeEditor.tsx:72` |
| 13 | Popups de conquista cobriam o botÃ£o Salvar no topo. | Popups movidos para baixo. `src/components/Gamification/AchievementPopup.tsx:25` |
| 14 | Filtros da galeria estouravam a largura no celular. | `flex-wrap`. `src/app/gallery/page.tsx:81` |
| 15 | Estrelas de cenas nÃ£o visitadas quase invisÃ­veis no fundo escuro. | Opacidade de 0,4 para 0,7. `src/components/Reader/SceneView.tsx:332` |
| 16 | Lint: `useSupabase()` disparava rules-of-hooks (8 erros), mais um `prefer-const`. | Renomeado para `hasSupabase()`. `src/lib/storageAdapter.ts:42`, `src/lib/parseStory.ts:60` |

VersÃ£o: `1.1.0 â†’ 1.2.0` em `package.json`, `package-lock.json` (estava 0.1.0) e no README.

## O que continua pendente

**Alta**
- O site estÃ¡ fora do ar (Vercel 402, Pages 404). Ã‰ preciso decidir onde publicar (ver avaliaÃ§Ã£o abaixo).
- HÃ¡ sÃ³ uma histÃ³ria de exemplo (`data/stories/demo.md`). Para crianÃ§as, faltam 3 a 5 histÃ³rias prontas, curtas e de temas variados.
- NÃ£o hÃ¡ autenticaÃ§Ã£o nem moderaÃ§Ã£o. Qualquer pessoa com acesso Ã  URL pode apagar ou alterar histÃ³rias pela API (`DELETE /api/stories/[id]`). Isso Ã© aceitÃ¡vel em uso local, nÃ£o em pÃºblico.

**MÃ©dia**
- No editor do celular, o sprite tem tamanho fixo (120 px) num canvas de ~210 px de altura e passa da borda de cima. Seria preciso dimensionar em relaÃ§Ã£o ao canvas.
- No celular as falas aparecem sÃ³ na legenda. Uma opÃ§Ã£o de "balÃµes no celular" com fonte maior ajudaria quem tem tablet.
- NÃ£o hÃ¡ desfazer (undo) no editor.
- O `router.replace` depois do primeiro save remonta o editor e recarrega a histÃ³ria da API. Funciona, mas pisca.
- A gamificaÃ§Ã£o Ã© por navegador (localStorage). O painel do educador nÃ£o enxerga o progresso das crianÃ§as.

**Baixa**
- Restam 7 erros de lint do React Compiler (setState em effect no `SpriteLayer`/`AchievementPopup`, ref lida no render em `SceneEditor`, `Date.now()` no render em `ChallengeCard`) e 5 warnings.
- Textos sem acento ("Historia", "Inicio", "Voce"). Vale uma passada de revisÃ£o de texto.
- `@supabase/supabase-js` continua como dependÃªncia mesmo quando nÃ£o Ã© usado.
- `doc/RELATORIO_V1.1.md` e o `PLANO_EXPANSAO.md` estÃ£o desatualizados em relaÃ§Ã£o ao cÃ³digo.

## AvaliaÃ§Ã£o: publicar no GitHub Pages como site estÃ¡tico

**Ã‰ viÃ¡vel. EsforÃ§o mÃ©dio: 1 a 2 dias de trabalho.** NÃ£o foi implementado.

O que precisa mudar:
1. `next.config.ts`: `output: 'export'`, `basePath: '/animabooksf'` e `images.unoptimized: true`, porque o `next/image` nÃ£o otimiza sem servidor.
2. As 7 rotas de `src/app/api/*` e o `force-dynamic` nÃ£o existem em export estÃ¡tico. Seria preciso criar um adaptador cliente (`localStorage`/IndexedDB) com a mesma interface do `storageAdapter.ts` (`listStories`, `getStory`, `saveStory`, `deleteStory`, `listProjects`â€¦), que jÃ¡ estÃ¡ isolado. SÃ£o 8 arquivos com `fetch(`.
3. A histÃ³ria de exemplo e as listas de assets (`/api/assets`, `/api/creative-assets`, que hoje leem pastas do disco) viram JSON estÃ¡tico gerado no build: um script lÃª `public/` e `data/stories/*.md` e grava `public/data/*.json`.
4. As rotas dinÃ¢micas `[storyId]`, `[id]` e `[mode]/[id]` precisam de `generateStaticParams` para as fixas (`demo`, `new`, os 5 modos). HistÃ³rias criadas pelo usuÃ¡rio passam a abrir por `?id=` ou hash (`/reader/?id=...`).
5. HÃ¡ cerca de 30 caminhos literais `/sprites/`, `/backgrounds/`, `/assets/` e `/api/` no `src` que quebram sob `/animabooksf/` sem um helper de prefixo (`withBase()`). Essa Ã© a maior parte do trabalho braÃ§al.
6. Workflow do Pages (Actions) ou build para `docs/`. Lembrete: o push de workflow pela conta `linnoff88-dev` vai por SSH.

Limites depois da migraÃ§Ã£o:
- Cada aparelho e navegador guarda sÃ³ as suas histÃ³rias. NÃ£o hÃ¡ compartilhamento entre crianÃ§as nem turma, e limpar o navegador apaga tudo. Exportar e importar `.json` seria um paliativo barato.
- O painel do educador nÃ£o agrega o progresso dos alunos.
- O `localStorage` aguenta poucos MB. Para histÃ³rias sÃ³ com referÃªncias a SVG, dÃ¡ folga.
- Para ter compartilhamento de verdade, voltar a um backend (o Supabase jÃ¡ estÃ¡ preparado em `src/lib/storage.ts` + `supabase-schema.sql`) ou usar Vercel ou outra hospedagem com servidor.

## Ideias de melhoria para crianÃ§as e educadores (8)

1. **NarraÃ§Ã£o em voz alta**: botÃ£o ðŸ”Š que lÃª narrador e falas com `speechSynthesis` do navegador (pt-BR, grÃ¡tis, offline). Ajuda muito quem ainda nÃ£o lÃª (3 a 6 anos).
2. **Destaque da palavra lida** (karaokÃª) na legenda, junto com a narraÃ§Ã£o, para treinar leitura.
3. **Pergunta no fim da histÃ³ria**: o editor permite cadastrar 1 a 3 perguntas de mÃºltipla escolha, que aparecem na tela "Fim!" e dÃ£o XP. Vira atividade de interpretaÃ§Ã£o de texto.
4. **Pacote de histÃ³rias prontas** por faixa etÃ¡ria (3â€“5, 6â€“8, 9â€“12), jÃ¡ que o app abre com uma sÃ³.
5. **Exportar e importar histÃ³ria (.json) e "imprimir como livrinho"** (PDF com uma cena por pÃ¡gina), para o educador levar para a sala sem servidor.
6. **Modo turma no painel do educador**: cÃ³digo de turma e lista de histÃ³rias criadas pelos alunos (exige backend; dÃ¡ para comeÃ§ar sÃ³ com exportar e importar).
7. **Gravar a prÃ³pria voz** na fala do personagem (MediaRecorder), guardada junto com a histÃ³ria, para a crianÃ§a narrar a prÃ³pria histÃ³ria.
8. **Fonte e tamanho acessÃ­veis**: opÃ§Ã£o de letra maior e fonte bastÃ£o (caixa alta) no leitor, para alfabetizaÃ§Ã£o inicial.

## AtualizaÃ§Ã£o 19/10/2026 â€” publicado no GitHub Pages (v1.3.0)

A avaliaÃ§Ã£o acima foi implementada. O app estÃ¡ em https://linnoff88-dev.github.io/ e o guia continua em `/guia/`.

O que mudou:
- `next.config.ts`: `output: 'export'`, `basePath` vindo de `NEXT_PUBLIC_BASE_PATH` (vazio no local, `/animabooksf` no Pages), `trailingSlash`, imagens sem otimizaÃ§Ã£o.
- As 6 rotas de `src/app/api/*` saÃ­ram. `storageAdapter.ts` roda no navegador: `localStorage` por padrÃ£o (chaves `animabook:stories` e `animabook:projects`), Supabase se as variÃ¡veis entrarem no build.
- `scripts/gera-catalogo.mjs` (roda antes do `dev` e do `build`) grava `public/data/catalogo.json` com sprites, fundos, itens dos 5 modos e as histÃ³rias prontas de `data/stories/*.md`.
- Rotas com `?id=`: `/reader/?id=`, `/editor/?id=` (sem id = nova), `/view/?id=`, `/create/<modo>/?id=` (5 modos gerados no build). HistÃ³rias prontas nÃ£o tÃªm lixeira; editar uma salva a cÃ³pia no aparelho.
- `src/lib/base.ts` (`withBase`) prefixa as imagens e o `window.open` da prÃ©via.
- Tela inicial: "Exportar cÃ³pia" e "Importar cÃ³pia" (.json; junta com o que jÃ¡ existe, o mais novo vence).
- `public/sprites/veiculo_bicicleta.svg` tinha o atributo `rx` repetido e o navegador recusava o arquivo: corrigido.
- Workflow do Pages: `npm ci` + build com prefixo + `guia/` e `capa/` copiados para `out/`.
- Guia: botÃ£o "Abrir o app", texto de instalaÃ§Ã£o/armazenamento atualizado e grade sem rolagem lateral no desktop (`minmax(0,1fr)`).

Teste (build com prefixo, servido em `/animabooksf/` local, Playwright, 390Ã—844 com toque e 1366Ã—800): home com histÃ³ria pronta, leitor atÃ© "Fim!", editor nova â†’ salvar â†’ recarregar, histÃ³ria na estante, modo decoraÃ§Ã£o â†’ salvar, galeria, visualizar, exportar â†’ apagar â†’ importar, e as pÃ¡ginas create, challenges, events, profile, dashboard, leitor com id inexistente, create/city e guia. Sem rolagem lateral, sem imagem quebrada, sem `pageerror` e sem resposta 4xx.

Limites que continuam: cada navegador guarda sÃ³ as prÃ³prias criaÃ§Ãµes (sem turma nem compartilhamento); o painel do educador nÃ£o junta o progresso dos alunos; limpar os dados do navegador apaga tudo que nÃ£o foi exportado.

