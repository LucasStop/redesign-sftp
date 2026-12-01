# PRD — Redesign: Cliente SFTP e Hospedagem

App Mac em SwiftUI que une conexão SFTP com diagnóstico de erros e painel de status do site para upload de alterações.

## Problem Statement
Erros como timeout por negociação de algoritmo SSH não são explicados pela interface atual, e subir arquivos fica separado de saber se o site respondeu.

## Solution
Diagnóstico de UX, design no Figma com mini design system, app Mac em SwiftUI com tela de conexão e diagnóstico de erros integrado ao painel de status do site, testes com 3 a 5 pessoas e case study.

## User Stories
Cada história tem critério de aceite, que vira teste (ver [TESTING.md](TESTING.md), seção Rastreabilidade).
Se a história envolve tela, ela aparece em [../design/telas.md](../design/telas.md).

| ID | História | Critério de aceite (dado / quando / então) |
|---|---|---|
| US-01 | Como <papel>, quero <ação>, para <benefício> | Dado <contexto>, quando <ação>, então <resultado> |

## Implementation Decisions
- Plataforma e stack: macOS 14+, SwiftUI, Figma
- Partes do sistema: ver [ARCHITECTURE.md](ARCHITECTURE.md).
- Decisões técnicas e de produto: ver [decisoes.md](decisoes.md).

## Design Decisions
- Design system: [../DESIGN.md](../DESIGN.md). Telas e aprovação: [../design/telas.md](../design/telas.md).
- <PREENCHER: decisões de experiência: plataforma, tema claro/escuro, idiomas>

## Testing Decisions
- Estratégia e matriz por parte: [TESTING.md](TESTING.md).
- <PREENCHER: o que torna um bom teste aqui, módulos que merecem teste mais pesado>

## Out of Scope
- Fluxos além dos dois principais (conexão/diagnóstico SFTP e status/upload do site).

## Further Notes
- Pronto quando: diagnóstico, case study, Figma e protótipo do fluxo principal publicado.
