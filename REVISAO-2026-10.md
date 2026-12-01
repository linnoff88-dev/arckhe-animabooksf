ï»¿# RevisêÂ£o de qualidade ê¢â¬â outubro de 2026 (v1.1.0 ê¢â â v1.2.0)

## Resumo para o Nei

1. O app roda bem no computador e, sem Supabase, guarda tudo em arquivos na pasta `data/`. Montar e compilar funcionam sem erro.
2. Ler uma histêÂ³ria, criar outra no editor (personagem, fundo, fala, nova cena, salvar), os modos criativos e a gamificaêÂ§êÂ£o (XP, conquistas, desafios) funcionam.
3. No celular estava ruim: no leitor tudo ficava sobreposto e os editores nem cabiam na tela. Agora dêÂ¡ para ler e criar pelo celular.
4. TambêÂ©m corrigi um erro que aparecia em todas as pêÂ¡ginas, coloquei uma tela de "Fim!" no leitor e o salvamento automêÂ¡tico parou de criar histêÂ³rias vazias.
5. Hoje o site estêÂ¡ fora do ar (o Vercel responde 402). DêÂ¡ para publicar no GitHub Pages, de graêÂ§a, com 1 a 2 dias de trabalho. Mas aêÂ­ cada aparelho guarda sêÂ³ as prêÂ³prias histêÂ³rias.

## Como foi testado

- `npm run build` (Next 16.1.6, Turbopack) e `next start` numa cêÂ³pia do repositêÂ³rio na pasta temporêÂ¡ria, sem `.env.local`. Assim, as histêÂ³rias de teste nêÂ£o caêÂ­ram no `data/` do repo.
- Playwright com Chromium headless, em 390êâ844 (celular, com toque) e 1366êâ800, cobrindo `/`, `/reader/demo` do comeêÂ§o ao fim, `/editor/new` (têÂ­tulo, personagem Alice, fundo, narrador, fala, arrastar sprite, nova cena, salvar), a home depois de salvar, `/create` e `/create/decoration/new` (adicionar item), `/gallery`, `/challenges`, `/events`, `/profile` e `/dashboard`, alêÂ©m de rotas inexistentes.
- Antes das correêÂ§êÂµes: erro de hidrataêÂ§êÂ£o React #418 em quase todas as pêÂ¡ginas, um `pageerror` em `/create/<modo-invêÂ¡lido>/new`, rolagem lateral no celular no editor (581 px), na galeria (411 px) e no modo criativo (662 px), e o seletor de fundo no celular nêÂ£o abria para clique.
- Depois das correêÂ§êÂµes: nenhum `pageerror`, nenhuma rolagem lateral nas 24 combinaêÂ§êÂµes de rota e tela, e o fluxo completo do editor passa nos dois tamanhos. Os êÂºnicos "erros" que sobraram sêÂ£o prefetch `_rsc` cancelado ao fechar a aba e o 404 esperado das rotas inexistentes.
- Lint: 21 ê¢â â 12 problemas (16 ê¢â â 7 erros). Os 7 que restam sêÂ£o regras do React Compiler sobre padrêÂµes antigos e nêÂ£o afetam o build.
- O projeto nêÂ£o tem testes automatizados nem CHANGELOG. O histêÂ³rico de versêÂµes fica na tabela do README, que foi atualizada.
- Screenshots em `revisao/shots/`, fora do git: os `ANTES-*` mostram como era, os outros mostram o estado atual.

## O que funciona

- Leitor: fundo com transiêÂ§êÂ£o, sprites animados, narrador, balêÂµes estilo HQ (no desktop), legenda, setas, teclado, swipe e estrelas de progresso.
- Editor de histêÂ³rias: 10 categorias de sprites, busca, 15 fundos, diêÂ¡logos com seletor de personagem, timeline de cenas, salvar (grava `data/stories/<uuid>.json`) e "Ver histêÂ³ria".
- Modos criativos (decoraêÂ§êÂ£o, construêÂ§êÂ£o, cidade, moda, campo), com galeria de projetos.
- GamificaêÂ§êÂ£o local (localStorage): XP, nêÂ­vel, moedas, conquistas com popup, desafios diêÂ¡rios e semanais que se renovam, eventos da semana e perfil.
- Painel do educador (missêÂµes e regras de uso).
- Sem Supabase, o `storageAdapter` cai automaticamente no armazenamento em arquivo. O Supabase nêÂ£o êÂ© obrigatêÂ³rio.

## O que estava quebrado e foi corrigido

| # | Problema | CorreêÂ§êÂ£o (arquivo:linha) |
|---|----------|--------------------------|
| 1 | Erro de hidrataêÂ§êÂ£o React #418 em todas as pêÂ¡ginas depois de ler ou criar algo. O `GameProvider` lia o `localStorage` jêÂ¡ no primeiro render. | Estado neutro no servidor e carregamento do progresso sêÂ³ depois de montar. A gravaêÂ§êÂ£o sêÂ³ comeêÂ§a depois de carregar, para nêÂ£o apagar o progresso salvo. `src/lib/GameContext.tsx:111`, `:122`, `:170` |
| 2 | `/create/<modo-inexistente>/new` quebrava a pêÂ¡gina (`Cannot read properties of undefined (reading 'includes')`). | Aviso amigêÂ¡vel "Esse modo de criaêÂ§êÂ£o nêÂ£o existe" com botêÂ£o para `/create`. `src/app/create/[mode]/[id]/page.tsx:97` |
| 3 | Leitor sem fim: na êÂºltima cena o botêÂ£o "Toque para continuar" nêÂ£o fazia nada. | Tela "Fim! ê¢Â­Â" com "Ler de novo" e "InêÂ­cio". `src/components/Reader/SceneView.tsx:50`, `:247` |
| 4 | Leitor no celular: sprites com `35vh` (~295 px) dentro de uma cena de ~219 px, cobrindo tudo. | `maxHeight: min(35vh, 30vw)`. No desktop nada muda. `src/components/Reader/SpriteLayer.tsx:71` |
| 5 | Leitor no celular: narrador, dois balêÂµes, legenda e têÂ­tulo ficavam sobrepostos. | No celular as falas aparecem sêÂ³ na legenda (os balêÂµes continuam no `sm+`), e o têÂ­tulo de abertura foi para o centro. `src/components/Reader/DialogueBox.tsx:120`, `SceneView.tsx:162` |
| 6 | A legenda trocava a cada 600 ms e o primeiro toque revelava todas as falas de uma vez, entêÂ£o a crianêÂ§a nêÂ£o conseguia ler. | Fala seguinte a cada 2,2 s, e cada toque mostra a prêÂ³xima fala. `src/components/Reader/DialogueBox.tsx:215`, `:222` |
| 7 | O botêÂ£o "Toque para continuar" ficava em cima da legenda. | A êÂ¡rea de toque ficou mais alta, com o botêÂ£o acima da legenda. `src/components/Reader/DialogueBox.tsx:306` |
| 8 | Editor de histêÂ³rias e modo criativo inutilizêÂ¡veis no celular: 3 colunas em 390 px, rolagem lateral e o modal de fundo fora da tela. | Layout empilhado abaixo de `md` (canvas primeiro, painêÂ©is depois), toolbar com quebra de linha e modais com largura mêÂ¡xima. `src/components/Editor/SceneEditor.tsx:333`, `SpritePanel.tsx:76`, `BackgroundSelector.tsx:36`, `src/components/Creative/CreativeEditor.tsx:206`, `ItemPalette.tsx:110`, `ItemControls.tsx:14` |
| 9 | Arrastar sprites ou itens sêÂ³ funcionava com mouse. | Eventos de mouse trocados por pointer events, com `touchAction: none`. `src/components/Editor/SceneEditor.tsx:343`, `:376`, `src/components/Creative/CreativeCanvas.tsx:97`, `:136` |
| 10 | No modo criativo sêÂ³ dava para adicionar item arrastando (HTML5 drag, que nêÂ£o existe no toque). | Tocar ou clicar no item da paleta coloca o item no centro. `src/components/Creative/ItemPalette.tsx:146`, `CreativeEditor.tsx:208` |
| 11 | BotêÂµes de remover (ê¢Åâ¢ do sprite, da cena e da fala) sêÂ³ apareciam com hover, invisêÂ­veis no toque. | `pointer-coarse:opacity-100`. `src/components/Editor/SceneEditor.tsx:398`, `Timeline.tsx:41`, `DialogueEditor.tsx:102` |
| 12 | O auto-save gravava a cada 30 s mesmo sem mudanêÂ§a: sêÂ³ abrir `/editor/new` jêÂ¡ criava uma "Nova HistêÂ³ria" vazia. | SêÂ³ salva se o conteêÂºdo mudou. `src/components/Editor/SceneEditor.tsx:85`, `src/components/Creative/CreativeEditor.tsx:72` |
| 13 | Popups de conquista cobriam o botêÂ£o Salvar no topo. | Popups movidos para baixo. `src/components/Gamification/AchievementPopup.tsx:25` |
| 14 | Filtros da galeria estouravam a largura no celular. | `flex-wrap`. `src/app/gallery/page.tsx:81` |
| 15 | Estrelas de cenas nêÂ£o visitadas quase invisêÂ­veis no fundo escuro. | Opacidade de 0,4 para 0,7. `src/components/Reader/SceneView.tsx:332` |
| 16 | Lint: `useSupabase()` disparava rules-of-hooks (8 erros), mais um `prefer-const`. | Renomeado para `hasSupabase()`. `src/lib/storageAdapter.ts:42`, `src/lib/parseStory.ts:60` |

VersêÂ£o: `1.1.0 ê¢â â 1.2.0` em `package.json`, `package-lock.json` (estava 0.1.0) e no README.

## O que continua pendente

**Alta**
- O site estêÂ¡ fora do ar (Vercel 402, Pages 404). êâ° preciso decidir onde publicar (ver avaliaêÂ§êÂ£o abaixo).
- HêÂ¡ sêÂ³ uma histêÂ³ria de exemplo (`data/stories/demo.md`). Para crianêÂ§as, faltam 3 a 5 histêÂ³rias prontas, curtas e de temas variados.
- NêÂ£o hêÂ¡ autenticaêÂ§êÂ£o nem moderaêÂ§êÂ£o. Qualquer pessoa com acesso êÂ  URL pode apagar ou alterar histêÂ³rias pela API (`DELETE /api/stories/[id]`). Isso êÂ© aceitêÂ¡vel em uso local, nêÂ£o em pêÂºblico.

**MêÂ©dia**
- No editor do celular, o sprite tem tamanho fixo (120 px) num canvas de ~210 px de altura e passa da borda de cima. Seria preciso dimensionar em relaêÂ§êÂ£o ao canvas.
- No celular as falas aparecem sêÂ³ na legenda. Uma opêÂ§êÂ£o de "balêÂµes no celular" com fonte maior ajudaria quem tem tablet.
- NêÂ£o hêÂ¡ desfazer (undo) no editor.
- O `router.replace` depois do primeiro save remonta o editor e recarrega a histêÂ³ria da API. Funciona, mas pisca.
- A gamificaêÂ§êÂ£o êÂ© por navegador (localStorage). O painel do educador nêÂ£o enxerga o progresso das crianêÂ§as.

**Baixa**
- Restam 7 erros de lint do React Compiler (setState em effect no `SpriteLayer`/`AchievementPopup`, ref lida no render em `SceneEditor`, `Date.now()` no render em `ChallengeCard`) e 5 warnings.
- Textos sem acento ("Historia", "Inicio", "Voce"). Vale uma passada de revisêÂ£o de texto.
- `@supabase/supabase-js` continua como dependêÂªncia mesmo quando nêÂ£o êÂ© usado.
- `doc/RELATORIO_V1.1.md` e o `PLANO_EXPANSAO.md` estêÂ£o desatualizados em relaêÂ§êÂ£o ao cêÂ³digo.

## AvaliaêÂ§êÂ£o: publicar no GitHub Pages como site estêÂ¡tico

**êâ° viêÂ¡vel. EsforêÂ§o mêÂ©dio: 1 a 2 dias de trabalho.** NêÂ£o foi implementado.

O que precisa mudar:
1. `next.config.ts`: `output: 'export'`, `basePath: '/animabooksf'` e `images.unoptimized: true`, porque o `next/image` nêÂ£o otimiza sem servidor.
2. As 7 rotas de `src/app/api/*` e o `force-dynamic` nêÂ£o existem em export estêÂ¡tico. Seria preciso criar um adaptador cliente (`localStorage`/IndexedDB) com a mesma interface do `storageAdapter.ts` (`listStories`, `getStory`, `saveStory`, `deleteStory`, `listProjects`ê¢â¬Â¦), que jêÂ¡ estêÂ¡ isolado. SêÂ£o 8 arquivos com `fetch(`.
3. A histêÂ³ria de exemplo e as listas de assets (`/api/assets`, `/api/creative-assets`, que hoje leem pastas do disco) viram JSON estêÂ¡tico gerado no build: um script lêÂª `public/` e `data/stories/*.md` e grava `public/data/*.json`.
4. As rotas dinêÂ¢micas `[storyId]`, `[id]` e `[mode]/[id]` precisam de `generateStaticParams` para as fixas (`demo`, `new`, os 5 modos). HistêÂ³rias criadas pelo usuêÂ¡rio passam a abrir por `?id=` ou hash (`/reader/?id=...`).
5. HêÂ¡ cerca de 30 caminhos literais `/sprites/`, `/backgrounds/`, `/assets/` e `/api/` no `src` que quebram sob `/arckhe-animabooksf/` sem um helper de prefixo (`withBase()`). Essa êÂ© a maior parte do trabalho braêÂ§al.
6. Workflow do Pages (Actions) ou build para `docs/`. Lembrete: o push de workflow pela conta `linnoff88-dev` vai por SSH.

Limites depois da migraêÂ§êÂ£o:
- Cada aparelho e navegador guarda sêÂ³ as suas histêÂ³rias. NêÂ£o hêÂ¡ compartilhamento entre crianêÂ§as nem turma, e limpar o navegador apaga tudo. Exportar e importar `.json` seria um paliativo barato.
- O painel do educador nêÂ£o agrega o progresso dos alunos.
- O `localStorage` aguenta poucos MB. Para histêÂ³rias sêÂ³ com referêÂªncias a SVG, dêÂ¡ folga.
- Para ter compartilhamento de verdade, voltar a um backend (o Supabase jêÂ¡ estêÂ¡ preparado em `src/lib/storage.ts` + `supabase-schema.sql`) ou usar Vercel ou outra hospedagem com servidor.

## Ideias de melhoria para crianêÂ§as e educadores (8)

1. **NarraêÂ§êÂ£o em voz alta**: botêÂ£o ê°Å¸âÅ  que lêÂª narrador e falas com `speechSynthesis` do navegador (pt-BR, grêÂ¡tis, offline). Ajuda muito quem ainda nêÂ£o lêÂª (3 a 6 anos).
2. **Destaque da palavra lida** (karaokêÂª) na legenda, junto com a narraêÂ§êÂ£o, para treinar leitura.
3. **Pergunta no fim da histêÂ³ria**: o editor permite cadastrar 1 a 3 perguntas de mêÂºltipla escolha, que aparecem na tela "Fim!" e dêÂ£o XP. Vira atividade de interpretaêÂ§êÂ£o de texto.
4. **Pacote de histêÂ³rias prontas** por faixa etêÂ¡ria (3ê¢â¬â5, 6ê¢â¬â8, 9ê¢â¬â12), jêÂ¡ que o app abre com uma sêÂ³.
5. **Exportar e importar histêÂ³ria (.json) e "imprimir como livrinho"** (PDF com uma cena por pêÂ¡gina), para o educador levar para a sala sem servidor.
6. **Modo turma no painel do educador**: cêÂ³digo de turma e lista de histêÂ³rias criadas pelos alunos (exige backend; dêÂ¡ para comeêÂ§ar sêÂ³ com exportar e importar).
7. **Gravar a prêÂ³pria voz** na fala do personagem (MediaRecorder), guardada junto com a histêÂ³ria, para a crianêÂ§a narrar a prêÂ³pria histêÂ³ria.
8. **Fonte e tamanho acessêÂ­veis**: opêÂ§êÂ£o de letra maior e fonte bastêÂ£o (caixa alta) no leitor, para alfabetizaêÂ§êÂ£o inicial.

## AtualizaêÂ§êÂ£o 19/10/2026 ê¢â¬â publicado no GitHub Pages (v1.3.0)

A avaliaêÂ§êÂ£o acima foi implementada. O app estêÂ¡ em https://linnoff88-dev.github.io/arckhe-animabooksf/ e o guia continua em `/guia/`.

O que mudou:
- `next.config.ts`: `output: 'export'`, `basePath` vindo de `NEXT_PUBLIC_BASE_PATH` (vazio no local, `/animabooksf` no Pages), `trailingSlash`, imagens sem otimizaêÂ§êÂ£o.
- As 6 rotas de `src/app/api/*` saêÂ­ram. `storageAdapter.ts` roda no navegador: `localStorage` por padrêÂ£o (chaves `animabook:stories` e `animabook:projects`), Supabase se as variêÂ¡veis entrarem no build.
- `scripts/gera-catalogo.mjs` (roda antes do `dev` e do `build`) grava `public/data/catalogo.json` com sprites, fundos, itens dos 5 modos e as histêÂ³rias prontas de `data/stories/*.md`.
- Rotas com `?id=`: `/reader/?id=`, `/editor/?id=` (sem id = nova), `/view/?id=`, `/create/<modo>/?id=` (5 modos gerados no build). HistêÂ³rias prontas nêÂ£o têÂªm lixeira; editar uma salva a cêÂ³pia no aparelho.
- `src/lib/base.ts` (`withBase`) prefixa as imagens e o `window.open` da prêÂ©via.
- Tela inicial: "Exportar cêÂ³pia" e "Importar cêÂ³pia" (.json; junta com o que jêÂ¡ existe, o mais novo vence).
- `public/sprites/veiculo_bicicleta.svg` tinha o atributo `rx` repetido e o navegador recusava o arquivo: corrigido.
- Workflow do Pages: `npm ci` + build com prefixo + `guia/` e `capa/` copiados para `out/`.
- Guia: botêÂ£o "Abrir o app", texto de instalaêÂ§êÂ£o/armazenamento atualizado e grade sem rolagem lateral no desktop (`minmax(0,1fr)`).

Teste (build com prefixo, servido em `/arckhe-animabooksf/` local, Playwright, 390êâ844 com toque e 1366êâ800): home com histêÂ³ria pronta, leitor atêÂ© "Fim!", editor nova ê¢â â salvar ê¢â â recarregar, histêÂ³ria na estante, modo decoraêÂ§êÂ£o ê¢â â salvar, galeria, visualizar, exportar ê¢â â apagar ê¢â â importar, e as pêÂ¡ginas create, challenges, events, profile, dashboard, leitor com id inexistente, create/city e guia. Sem rolagem lateral, sem imagem quebrada, sem `pageerror` e sem resposta 4xx.

Limites que continuam: cada navegador guarda sêÂ³ as prêÂ³prias criaêÂ§êÂµes (sem turma nem compartilhamento); o painel do educador nêÂ£o junta o progresso dos alunos; limpar os dados do navegador apaga tudo que nêÂ£o foi exportado.

