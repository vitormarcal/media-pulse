# Media Pulse

Media Pulse centraliza o arquivo pessoal de consumo, descobertas culturais e atividades físicas:

- música
- livros
- revistas
- artes visuais
- filmes
- séries
- games
- treinos (corrida, corda e academia)

O backend agrega dados de provedores externos, persiste uma visão canônica local e expõe APIs HTTP principalmente read-only para exploração, resumos e páginas de detalhe. Revistas têm registro manual, progresso, releituras e comentários em `/magazines`, além de um campo público opcional “Estado da edição” para páginas faltantes, qualidade do scan e outras informações do exemplar. Artes visuais têm obras, artistas, experiências, galeria local e listas pessoais em `/artworks`. Treinos têm registro manual com foto opcional e histórico visual em `/workouts`.

## Estrutura do repositório

- `server/`: backend Kotlin + Spring Boot
- `frontend/`: frontend Nuxt 4
- `docs/`: contratos HTTP e notas operacionais
- `http-client-env/`: exemplos de ambiente para clientes HTTP locais

## Backend

- Stack: Kotlin 1.9 + Spring Boot 3.5
- Java: 21
- Banco principal: PostgreSQL
- Migrations: Flyway em `server/src/main/resources/db/migration`
- Start local: `./server/gradlew bootRun`

O backend não builda mais o frontend durante o ciclo do Gradle. O empacotamento conjunto agora acontece no `Dockerfile` raiz, que monta uma imagem única com:

- backend Spring Boot
- frontend estático gerado pelo Nuxt
- entrega no mesmo domínio, com APIs em `/api/*` e UI em `/`

## Autenticação

A consulta permanece pública; alterações e administração exigem login do owner. Para criar a senha, configure `AUTH_RESET_TOKEN` com um UUID novo, reinicie e abra `/auth/reset`. O UUID é consumido uma única vez. Produção usa HTTPS; em desenvolvimento HTTP configure `AUTH_COOKIE_SECURE=false`. O webhook Plex agora exige `PLEX_WEBHOOK_SECRET` e a mesma chave na query `secret` da URL configurada no Plex. Consulte [autenticação e recuperação](docs/authentication.md).

## Configuração

Para iniciar o backend, configure o acesso ao PostgreSQL:

- `SPRING_DATASOURCE_URL`
- `SPRING_DATASOURCE_USERNAME`
- `SPRING_DATASOURCE_PASSWORD`

Integrações, pipeline, storage, CORS e limites HTTP possuem defaults e opções documentados em `server/src/main/resources/application.yml`. Sobrescreva somente o necessário por variáveis de ambiente e nunca versione credenciais reais.

Imagens novas de revistas, artes visuais, livros, jogos, filmes e séries podem usar o Visual Library: `VISUAL_LIBRARY_ENABLED=true`, `VISUAL_LIBRARY_BASE_URL=http://visual-library:3000` e, para instalações autenticadas, `VISUAL_LIBRARY_TOKEN` com um token de aplicação criado no Visual Library. O segredo fica somente no backend e é enviado como Bearer em upload, leitura, migração e sincronização de tags. A integração usa o contrato 0.6.0 e envia sugestões de tags e referência da entidade. A flag vem desligada. Para migrar também o acervo local de revistas, jogos, obras, retratos, livros, edições, filmes e séries e remover arquivos após verificação remota e atualização dos vínculos, habilite `VISUAL_LIBRARY_MIGRATION_ENABLED=true` e reinicie; outros domínios ficam fora dessa migração. Consulte [configuração, falhas e backup](docs/visual-library-images.md).

## Documentação

- APIs de domínio: `docs/books-api.md`, `docs/music-api.md`, `docs/movies-api.md`, `docs/shows-api.md`, `docs/games-api.md`, `docs/people-api.md`, `docs/magazines-api.md`, `docs/artworks-api.md` e `docs/workouts-api.md`
- Operações e integrações: `docs/operations-api.md`, `docs/plex-movie-ingestion.md` e `docs/plex-show-ingestion.md`
- Contrato HTTP publicado: `docs/openapi.yaml`
- Descoberta de novas features: `docs/feature-discovery.md`
- Decisões de enriquecimento MusicBrainz: `docs/features/musicbrainz-album-enrichment.md`
- Créditos de artistas por álbum e versões incrementais: `docs/features/album-artist-credits.md`
- Proposta de migração para créditos como fonte única, com remoção do artista legado: `docs/features/album-artists-source-of-truth.md`
- Lotes administrativos de créditos com prévia/aplicação/desfazimento: `docs/music-api.md` (etapa 5)

Séries de livros e universos oferecem organização local em `/books/series` e `/books/universes`, com vínculos múltiplos e ordem de leitura editável. Séries mostram autores derivados dos livros, inclusive em suas páginas, e metadados opcionais do Hardcover com revisão seletiva. Sugestões do Hardcover são buscadas e aplicadas explicitamente; livros antigos precisam de uma sincronização para preencher o ID do provedor. Consulte [contratos e regras](docs/books-api.md#séries-e-universos).

## Linha do tempo

`/timeline` reúne atividades dos oito domínios com datas disponíveis, do mais recente ao mais antigo. Música tem resumo diário; a régua lateral permite saltar por mês/ano no desktop e no celular. O filtro por domínio também atualiza os períodos; inclusões técnicas no arquivo ficam fora da página. Consulte [contrato e limites das datas](docs/timeline-api.md).

## Frontend

O frontend em `frontend/` pode ser servido separadamente para desenvolvimento ou via imagem combinada.

Para desenvolvimento local do Nuxt, use `NUXT_PUBLIC_API_BASE` se o backend estiver em outra origem. Em produção no mesmo domínio, o valor esperado é relativo, normalmente `/api`.

Se o frontend rodar em outra origem, ajuste `media-pulse.allowed-origin` para incluir essa origem no CORS.

## Docker

O repositório possui três Dockerfiles com responsabilidades distintas:

- `frontend/Dockerfile`: build e entrega standalone do frontend estático via `nginx`
- `server/Dockerfile`: build e entrega standalone do backend
- `Dockerfile`: imagem combinada para produção, servindo frontend e backend no mesmo domínio

Fluxo padrão de publicação:

```bash
make build VERSION=<versão> EXTRA_TAGS="latest"
make push VERSION=<versão> EXTRA_TAGS="latest"
```

Por padrão, o `Makefile` usa o `Dockerfile` raiz.

Artes visuais aceita múltiplos movimentos e estilos com sugestões e entrada livre. Correções atualizam as imagens remotas automaticamente e permitem retry em falhas; operação e migration V67 estão em [artworks-api.md](docs/artworks-api.md).

Capas remotas de livros e edições recebem tags das séries locais automaticamente, inclusive no acervo já enviado ao Visual Library. A fila persiste alterações e permite retry no detalhe do livro; veja [contrato e operação](docs/books-api.md#tags-de-séries-nas-capas).

No detalhe de jogos, “Escolher imagens” abre um seletor em tela cheia com capas e fundos do SteamGridDB e capas, screenshots e artes do IGDB para seleção explícita. O Media Pulse guarda a referência retornada pelo armazenamento, deixando deduplicação e revisão de duplicadas no Visual Library. O cabeçalho mostra a capa em destaque e até três imagens complementares; “Ver todas as N imagens” abre a galeria completa com miniaturas e navegação por teclado. O owner pode escolher a capa ou remover a imagem atual no visualizador. Consulte [seleção e visualização](docs/games-api.md#escolher-imagens-no-detalhe).

Com Visual Library 0.27.0 ou posterior, a seleção de jogos verifica progressivamente os bytes originais e mostra “Já no jogo” ou “No Visual Library”, sem bloquear escolhas nem persistir hashes/URLs de origem. Falhas mantêm a seleção disponível. Consulte [consulta de existência](docs/games-api.md#existência-de-imagens-na-seleção).

Filmes também centralizam imagens do Plex/TMDb e o acervo local no Visual Library, com sugestões de `filme` e título e tags gerenciadas de coleção. A galeria abre pelo cabeçalho com escolha de capa e remoção no visualizador. A V77 adiciona a fila durável de classificação; consulte [escopo e operação](docs/features/movie-visual-library.md).

O frontend também oferece [PWA instalável no Android](docs/features/pwa.md), com abertura em janela própria e página de falta de conexão. Exige HTTPS e mantém consultas e registros dependentes do servidor.
