# Estado da edição de revista

Status: aprovado, implementado e validado para a versão 1.47.0. Visibilidade pública confirmada.

## Problema

Registrar páginas faltantes, baixa qualidade de digitalização e outras informações sobre o estado do exemplar, para consultar no futuro e eventualmente buscar uma cópia melhor. Comentários continuam destinados às impressões de leitura.

## Objetivo

Oferecer um texto livre opcional, persistido no número da revista e independente das jornadas e comentários.

## Escopo

- Campo “Estado da edição” no cadastro e na edição do número.
- Texto visível para todos em “Sobre o número”, somente quando preenchido; alterações restritas ao owner.
- Texto multilinha simples, preservando quebras de linha, sem formatação rica. Apagar o conteúdo remove a observação.

## API/UI

Adicionar `conditionNotes`, string opcional, ao multipart JSON `issue` de criação/atualização e ao DTO do número. Seguir a substituição de metadados existente no PUT: campo omitido ou vazio remove o conteúdo.

Nova migration Flyway adiciona coluna nullable `condition_notes` do tipo TEXT em números; registros existentes permanecem sem observação. Nenhum endpoint ou dependência novo.

Seguir DESIGN.md, especialmente as seções 17 e 21, e a composição existente de revistas: textarea com os estilos atuais do formulário e texto no painel “Sobre o número”, preservando tipografia, espaçamento, cores e comportamento responsivo.

Arquivos principais: `Magazine.kt`, `MagazineDtos.kt`, `MagazineService.kt`, nova migration; `frontend/app/types/magazines.ts`, `MagazineIssueForm.vue`, `frontend/app/pages/magazines/[id].vue`; testes de revistas, `docs/magazines-api.md` e `docs/openapi.yaml`.

## Non-goals

Sem histórico de alterações, classificação de qualidade, vínculo com arquivos individuais, busca/filtros por estado, novo comentário ou mudança no progresso da leitura.

## Heurística/regras

Remover espaços externos e tratar conteúdo em branco como ausência. Exibir como texto, sem interpretar HTML. A observação pertence ao número, permanece entre releituras e não altera comentários ou jornadas.

## Acceptance criteria mínimos

- Criar, consultar, editar e apagar o texto; persistência após recarregar.
- Visitantes visualizam o conteúdo preenchido e não recebem controles de edição.
- Campo vazio não produz seção vazia; quebras de linha são preservadas e texto longo se adapta ao celular.
- Números existentes, comentários e jornadas continuam funcionando.
- Validar contratos e persistência com testes proporcionais, executar ktlintFormat e checks pertinentes do frontend.

Checklist de implementação concluído:

1. Adicionar migration, campo persistido e contrato API.
2. Conectar criação, edição e leitura do número.
3. Adicionar campo ao formulário e exibição pública contextual.
4. Atualizar documentação e validar os fluxos afetados.

Validação: ktlintFormat, testes de serviço/HTTP de revistas e referências OpenAPI passaram. Os oito testes de integração PostgreSQL/Flyway/JPA passaram sem skips usando `JAVA_TOOL_OPTIONS=-Dapi.version=1.44`. Frontend: lint, Prettier, tipos e geração estática passaram; permanece o aviso preexistente de ordem de atributos em ArtistPageHero.vue. Chromium com APIs simuladas em 1440px e 390px, owner e visitante: exibição pública, edição pelo owner, quebras de linha, texto longo sem overflow, HTML como texto e ausência do bloco vazio. Rótulo e ajuda do textarea associados explicitamente para acessibilidade.
