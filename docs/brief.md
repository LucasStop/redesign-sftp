# Redesign 3 — Cliente SFTP e painel de hospedagem: brief

## Objetivo
App Mac em SwiftUI unindo conexão SFTP com diagnóstico claro de erros (como timeout por negociação de algoritmo SSH) e painel de status do site para subir alterações e saber se o site respondeu.

## Stack
SwiftUI, macOS 14+, Figma.

## Escopo do MVP
- Fluxo 1: conectar e entender por que falhou (tela de conexão e diagnóstico de erros)
- Fluxo 2: ver o estado do site e subir uma alteração (painel de status do site)
- Case study publicado: problema, decisões, antes e depois

## Depois (v2)
- Fluxos fora dos dois principais definidos para o caso

## Decisões já tomadas
- Único caso dos redesigns com dois fluxos principais (conectar/entender falhas SFTP e ver estado do site/subir alteração), por terem o mesmo fluxo operacional.
- Entregável funcional construído como app Mac em SwiftUI.

## Processo de cada caso
1. Escolher o fluxo principal e escrever a tarefa que o usuário quer cumprir.
2. Auditar o app atual com heurísticas de usabilidade, com prints numerados.
3. Comparar com 3 concorrentes ou referências.
4. Mapear a jornada atual e marcar os pontos de atrito.
5. Desenhar no Figma, de baixa para alta fidelidade, com um mini design system (cores, tipografia, componentes).
6. Construir o protótipo funcional do fluxo.
7. Testar com 3 a 5 pessoas e anotar o que mudou.
8. Publicar o case study: problema, decisões, antes e depois.

## Limites
- Foco nos dois fluxos principais para manter profundidade e não virar uma colagem de telas.

## Marcos
- Executado na janela de 13 semanas da Trilha Redesigns.

## Definição de pronto
- Cada um com diagnóstico, case study, Figma e protótipo do fluxo principal publicado.
