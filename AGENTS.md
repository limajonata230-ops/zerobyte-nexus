# ZB Hub — guia para quem continuar o desenvolvimento

App da congregação **Pioneira Marabá** (nome interno do config: "Congregação Pioneira Marabá").
PWA em JavaScript puro, sem framework e sem etapa de build.

- Site no ar: https://zerobyte-nexus.web.app (Firebase Hosting, projeto `zerobyte-nexus`)
- APK Android: https://zerobyte-nexus.web.app/baixar (redireciona para o release `android-latest` do GitHub)
- Repositório: github.com/limajonata230-ops/zerobyte-nexus (branch `main`)
- Dono / admin supremo no app: "Zero" (Jonatã)

## Regras que não podem ser quebradas

1. **Nenhum dado pessoal dos irmãos no repositório.** Nomes, PINs, telefones etc. ficam só no Firestore.
2. **Nunca commitar chaves.** A chave de serviço do Firebase (`FIREBASE_SA`) existe só como *secret* do GitHub Actions.
3. O **PIN** de cada pessoa não pode ser mudado pelo próprio usuário; só administradores veem os PINs.
4. **Superintendente só visualiza**, nunca edita.
5. Todo `push` na `main` **publica o site na hora** (workflow `site.yml`). Trabalhe em outra branch e só junte na `main` depois de testado.
6. A cada versão publicada: aumente `VERSAO` no topo do `app.js` **e** `CACHE` no `sw.js` (`cg-vNN`), senão os celulares continuam com a versão antiga.
7. Depois de mexer no `app.js`, rode uma checagem de variáveis não definidas (já quebrou o app em produção uma vez):
   `npx eslint@8 --no-eslintrc --env browser,es2022 --parser-options ecmaVersion:2022 --global firebase,Capacitor,FIREBASE_CONFIG,FCM_VAPID,TERR_GEO,pdfjsLib,JSZip --rule 'no-undef:error' app.js`

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | Casca do app; já traz a tela de carregamento animada dentro de `#app` |
| `app.js` | **Todo o app** (≈1900 linhas) dentro de uma IIFE |
| `style.css` | Visual "tinta azul e preta", títulos em Anton |
| `config.js` | `self.FIREBASE_CONFIG` e `self.FCM_VAPID` (chaves públicas do app web — ok no repo) |
| `sw.js` | Service worker, rede primeiro; `CACHE = 'cg-vNN'` |
| `terrgeo.js/json` | Polígonos e cartões dos territórios 01–28 |
| `manifest.json`, `icons/`, `img/` | PWA (nome "ZB Hub") |
| `scripts/notificar.mjs` | Envio diário de notificações (roda no GitHub Actions) |
| `.github/workflows/site.yml` | Publica no Firebase Hosting a cada push e **todo dia 09:17 UTC**; antes disso baixa os PDFs da apostila do jw.org para `public/apostilas/` |
| `.github/workflows/apk.yml` | Gera o APK com Capacitor 6 (carrega `server.url` = web.app, plugin de push) |
| `.github/workflows/notificar.yml` | Cron diário 12:07 UTC; `workflow_dispatch` com `teste_para` |
| `android-res/` | Ícones/recursos do APK |

## Como o `app.js` é organizado

- `VIEWS.x` = telas, `ACTIONS` = botões (`data-act="nome"` + `data-id`), `ROUTES`, `render()` → `render0()` (se der erro, mostra a mensagem e um botão **Recarregar**).
- Permissões: `can(k)`, `canP(pessoa, k)`, `isSupremo`, `isElder` (priv "Ancião"), `isSup` (superintendente), cargos em `p.cargos` (ex.: `admin`, `dirigente`, `mecanicas`, `territorios`, `carrinho`, `testemunho`, `publicacoes`).
- Armazenamento: classe `FireStore` (Firestore + login anônimo). Sem `FIREBASE_CONFIG` vira `LocalStore` (modo demonstração com dados falsos — usado na prévia).
- Coleções (`COLS`): `config`, `publicadores`, `vmc` (meio de semana), `fds` (fim de semana), `designacoes` (mecânicas), `histDesig` (rodízio), `carrinho`, `relatorios`, `territorios`, `terrNotas`, entre outras.
- Para manutenção pelo console do navegador logado: `window.__zb = { parseApostila, aplicarSemanas, autoVmc, autoMec, catParte, limpezaDe, ocupadosEm, marcarHist, HC, dados: () => D, store: () => store }`.

## Regras de negócio já implementadas

**Designações automáticas (Vida e Ministério)** — `autoVmc`, `REGRA`, `escolher()`:
- Discurso de 10 min, Joias espirituais, Necessidades locais, Presidência: só servo ou ancião.
- Leitura da Bíblia: só homens.
- "Faça seu melhor no ministério": todos, inclusive irmãs (sempre homem com homem / mulher com mulher), **exceto** o discurso, que é só de publicador batizado, servo ou ancião.
- Estudo bíblico: dirigente servo/ancião; leitor servo/ancião/publicador batizado.
- Orações: servos, anciãos e publicadores batizados.
- Rodízio: quem fez há mais tempo e menos vezes vem primeiro (`histDesig` + cache local `HC`).

**Designações mecânicas** — `autoMec`:
- Áudio e vídeo (Mesa 01 / Mesa 02): só `MESA_APTOS` (5 irmãos); rodízio igual entre eles.
- Indicador, Segurança, 2 Microfones volantes: irmãos batizados.
- Ninguém repete na mesma reunião; evita a mesma pessoa duas vezes na mesma semana.
- **Nunca** coloca na mecânica quem já tem parte, oração, presidência, leitura ou discurso na mesma reunião (e vice-versa). Se aparecer um conflito (edição manual ou importação), `resolverConflitos()` troca sozinho e mostra aviso.
- Limpeza: rodízio por grupo, semana de quinta a quarta. Base: semana de 2026-12-03 = Grupo 03, depois Grupo 01, Grupo 02…

**Publicação (rascunho)**:
- Tudo que é criado/importado entra como **não publicado** (`rascunho: true`).
- Editar algo já publicado guarda a mudança (`pendente: true`) e mantém a versão anterior em `publicado: {...}` — os irmãos continuam vendo a versão antiga até alguém publicar.
- Dois grupos e dois botões separados: **Publicar partes** (`vmc` + `fds`) e **Publicar mecânicas** (`designacoes`). Qualquer pessoa com permissão de editar aquele tipo publica, sem precisar de aprovação de outros.
- Botões de geração também separados: **⚡ Auto partes** e **⚡ Auto mecânicas**.
- `scripts/notificar.mjs` só avisa sobre a versão publicada.

**Importação**:
- Apostila (Vida e Ministério): botão baixa direto do site (`apostilas/mwb_T_AAAAMM.pdf`, cópia que o workflow puxa do jw.org todo dia). Também aceita EPUB/PDF enviado ou texto colado. `.jwpub` não é suportado (protegido).
- Discursos de fim de semana: PDF no formato de rótulos.

**Relatórios**: o mês M abre no último dia de M e fica aberto o mês M+1 inteiro; limpeza dos antigos a cada 2 meses (`relCorte`). O admin supremo pode lançar/corrigir o relatório de qualquer irmão.

**Testemunho público (carrinho)**: só quem tem o cargo `testemunho` vê e participa; anciãos, supremo e editor do carrinho também veem; superintendente só visualiza.

**Territórios**: cartões de satélite 01–28, marcação do que foi feito (pontos guardados como texto `"x,y x,y"` — Firestore não aceita lista dentro de lista), notas com foto, "Como chegar", GPS, zoom de pinça só no mapa (a página não dá zoom).

**Exibição de nomes**: só primeiro nome + último sobrenome (mantendo "dos/de"); o nome do usuário logado aparece grifado em amarelo (`<mark class="me">`). Imagem da programação gerada em canvas (botão "🖼️ Baixar imagem da programação").

## Testar localmente

Abra `index.html` com um servidor estático qualquer (`npx serve .`). Com `config.js` ele conecta no Firebase real — para testar sem mexer nos dados de verdade, use uma cópia com `self.FIREBASE_CONFIG = null` (modo demonstração). PINs da demonstração: 2222 supremo, 1111 admin, 7013 publicador, 7003 pioneira, 5555 carrinho, 8888 superintendente, 4444 mecânicas.

## Ideias que ficaram para depois
- Lista de PINs para imprimir por grupo.
- Permissão de lançar relatórios para o Secretário.
- Domínio extra `zb-hub.web.app`.
