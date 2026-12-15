# Revistas: alinhamento editorial com filmes e séries

## Problema

A inicial de revistas já tem abertura editorial, mas detalhes, publicações, grades e formulários mantêm hierarquia e navegação diferentes de filmes e séries. Capas pequenas e manutenção antes do acervo reduzem o destaque do conteúdo e da memória pessoal.

## Objetivo

Revisar toda a área de revistas para compartilhar a linguagem visual e a clareza de interação de filmes e séries, preservando publicação, número e jornada como entidades distintas.

## Escopo

- Revisar inicial, detalhe do número, listagem de publicações e arquivo da publicação.
- Dar mais presença à capa integral no detalhe, com título expressivo, navegação integrada e atmosfera suave derivada da imagem.
- Aproximar ação de leitura e comentários da abertura; manter histórico e edição de jornadas acessíveis, sem duplicar estado ou progresso.
- Priorizar números no arquivo da publicação, deixando ficha e manutenção depois do acervo.
- Harmonizar grades, filtros, estados vazios, erros e formulários; revisar a experiência móvel e por teclado.

## API/UI

Reutilizar os contratos de `docs/magazines-api.md`, os comentários e o visualizador existentes. Sem alteração de backend, migração ou dependência.

Arquivos principais: as quatro páginas em `frontend/app/pages/magazines/`; `MagazineHeader.vue`, `MagazineEditorial.vue`, `MagazineCollectionNav.vue`, `MagazineArchive.vue`, `MagazineGrid.vue`, os editores e campos de revistas em `frontend/app/components/magazines/`; `frontend/app/assets/css/magazines.css`. Ajustar apenas os arquivos necessários à composição final.

As seções 16–18 do `DESIGN.md` guiam hierarquia editorial, capas, navegação e superfícies. Atualizar as seções 25 e 30 para registrar a evolução específica de revistas. Compartilhar tokens, espaçamento e padrões de interação existentes; manter alterações locais ao domínio.

## Non-goals

Provedores externos, artigos, OCR, imagens adicionais, avaliações, listas, progresso agregado de publicação, novas ordenações.

## Heurística/regras

- Preservar capas inteiras; remover coluna e fundo derivados quando a imagem faltar ou falhar. Não inventar imagens ou conteúdo para preencher espaço.
- Manter destaque por atividade na inicial e priorizar resultados quando houver busca, filtros ou cadastro aberto.
- Preservar busca, Não lida, agrupamento anual, paginação, rotas legadas e contexto dos filtros; manter identificação própria de cada número.
- Manter datas civis, progresso por página/porcentagem, conclusão, abandono, releituras e limite de uma jornada aberta por número.
- Manutenção é exclusiva do owner; formulários preservam rascunho e entrada em falhas. Upload pendente repete apenas a capa, sem recriar dados.
- Excluir jornada preserva comentários; excluir número remove suas jornadas e comentários, com confirmação contextual.
- Usar superfícies claras, neutros quentes, vermelho para ações principais, foco visível e poucas caixas internas, conforme o design do produto.

## Acceptance criteria mínimos

- As quatro páginas apresentam hierarquia coerente com filmes/séries em desktop e celular, sem transbordamento, inclusive com títulos longos, um item ou acervo vazio.
- Capa mantém proporção e ampliação por teclado, Escape e retorno do foco; ausência, falha e substituição de imagem têm tratamento correto.
- Leitura, histórico, comentários e manutenção continuam acessíveis para os perfis pertinentes, sem repetição desnecessária de informações.
- Cadastro, edição, erros e retry de capa preservam entrada e não duplicam número ou jornada; confirmar consequências das exclusões.
- Busca, filtros, navegação por publicação e paginação preservam contexto e não repetem itens.
- Validar interações com APIs simuladas, owner/visitante e tamanhos de desktop/celular; executar lint, formatação, tipos e build. Não alterar conteúdo em produção.

Validação local realizada: `npm run check` e `npm run build` passaram. Lint mantém somente o aviso preexistente de ordem de atributos em `ArtistPageHero.vue`. Chromium com APIs simuladas conferiu as quatro páginas em 1440, 390 e 320px, owner e visitante, sem transbordamento, incluindo título longo, grade com um item, capa ausente/com falha, acervo vazio e falha do resumo sem bloquear o catálogo. Ampliação, Escape e retorno do foco passaram. Fluxos exercitados: correção de progresso com erro/retry e entrada preservada; exclusão de jornada preservando comentário; cadastro recolhido/reaberto com rascunho; filtros preservados ao cadastrar e limpar no arquivo da publicação; paginação sem duplicatas; retry de capa com um único cadastro e um único envio adicional de capa. Os testes de interação também passaram no build estático gerado. Sem mutações em produção.

Release solicitada após aprovação da revisão: versão 1.48.0, imagem combinada com tags 1.48.0/latest e implantação pelo serviço Compose existente no Mordor. Sem migração.
