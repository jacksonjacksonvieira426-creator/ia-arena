# Forjaí — Documentação técnica

## 1. Visão geral
Aplicação web de um único arquivo (`www/index.html`, HTML + CSS + JavaScript puro), empacotada para Android com Capacitor 6 e publicável como PWA. Servidor: Supabase (projeto `ia-arena`, região sa-east-1). Não há etapa de compilação do JavaScript.

## 2. Estrutura
```
www/index.html              app inteiro
www/manifest.webmanifest    instalação como site
www/sw.js                   cache offline (rede primeiro)
www/icons/                  ícones do site
resources/                  ícone e tela de abertura do Android
assinatura/debug.keystore   assinatura fixa de teste
capacitor.config.json       appId com.forjai.app
package.json                Capacitor, three.js 0.149.0, peerjs (sem uso hoje)
.github/workflows/          build-apk, pages, keepalive
```
No build, o workflow copia `three.min.js` para `www/vendor/`.

## 3. Organização do código
Os blocos aparecem em `index.html` nesta ideia geral: provedores de IA (`AI`, `run`), navegação (`GRUPOS`, `ROT`, `tab`), chaves e perfil (`cfg`), agente MCP, controles (gamepad e teclado), nuvem (`sb`, `auth`, `nuvem`), jogos prontos (`GAMES`, `playGame`), IA criadora (`estudio`, `valida`, `processar`), progressão (XP, missões), e jogos (`RPG_RT`, `QUIZ_RT`, `MAPA_RT`, `editor`, `jogar`, `galeria`, `arena`).

Há código parado: loja (`LOJA_ON = false`) e algumas funções antigas sem botão.

## 4. Formatos dos dados
Cada item da biblioteca: `{ id, tipo, nome, dados, ia }`. Tipos: `jogo2d`, `jogo3d` (HTML), `rpg`, `quiz`, `mapa3d` (JSON em texto), `imagem` (SVG), `foto` (JPEG em data URL), `som` (notas), `skin`.

**RPG**
```json
{"titulo":"","inicio":"a","vars":{"ouro":5},
 "cenas":{"a":{"quem":"","emoji":"","fundo":"#1a1030","texto":"Você tem {ouro}",
   "dar":{"ouro":1},
   "escolhas":[{"t":"Comprar","vai":"b","se":{"ouro":">=3"},"dar":{"ouro":-3}}],
   "fim":"só em cenas finais",
   "conversar":{"persona":"","saida":"a","falas":["fala de reserva"]}}}}
```
**Quiz:** `{"titulo":"","perguntas":[{"q":"","o":["","","",""],"c":0}]}`

**Mapa 3D:** `{"nome":"","w":16,"d":16,"h":["0123..."],"t":["0000..."],"spawn":[8,8],"moedas":[[3,4]]}`. `h` é a altura (0 a 9) e `t` o material: 0 grama, 1 pedra, 2 areia, 3 água, 4 madeira, 5 neve, 6 lava, 7 tijolo. Cada lado vai de 4 a 24 blocos.

Todo conteúdo que vem de IA, arquivo ou galeria passa por `valida(tipo, dados)`.

## 5. Como os jogos rodam
`playGame` cria um `iframe` com `sandbox="allow-scripts"` e uma política de conteúdo sem acesso à rede. Ele não enxerga chaves nem o save. A conversa com o app é só por `postMessage`:
- `IA(persona, mensagem)`: fala de NPC (até 25 por jogo, usa a chave do jogador).
- `{m3, dados}`: o editor de mapa 3D devolve o mapa.
- `{k, d}`: teclas vindas do gamepad.

Ao baixar, `htmlDe` monta um `.html` independente (embute o three.js em jogos 3D). `importar` faz o caminho inverso.

## 6. Armazenamento e nuvem
- No aparelho: `localStorage`, chave `iaarena` (nome antigo, mantido para não perder dados).
- Em uso no Supabase: `saves`, `ranking`, `resultados`, `mensagens`, `co_msgs`, `criacoes`, `denuncias`; funções `atualizar_ranking`, `ranking_ias`, `denunciar`, `excluir_conta`.
- Paradas: `mapas`, `jogos`, `salas`, `desafios` e as tabelas e funções da loja (`itens`, `pedidos`, `ganhos` etc.; funções `criar-pagamento`, `pagamento-webhook`, `ia-pro`).
- Todas as tabelas têm regras de acesso por usuário (RLS). Três denúncias ocultam um item.
- A chave no app é a pública. Nunca coloque a chave `service_role` no app.

## 7. Build e assinatura
O `build-apk.yml` extrai o `forjai.zip`, instala as dependências, cria o projeto Android, gera os ícones, aplica a assinatura fixa e compila o APK de teste. Com a assinatura fixa, as próximas versões instalam por cima sem apagar os dados. Essa chave é **só para teste** (senha pública). Para a Play Store, crie uma chave própria e não a coloque no repositório.

## 8. Como estender
- **Nova IA:** pelo app, em Perfil → Chaves → Adicionar outra IA (compatível com OpenAI). No código, use `OA(id, nome, modelo, url)`.
- **Novo tipo de jogo:** adicione em `TIPOS` e `JOGOS`, trate em `valida`, `jogarItem`, `htmlDe` e `editor`, descreva o formato no prompt `SYS` e libere o tipo na restrição `criacoes_tipo_check` do banco.
- **Novo jogo pronto:** adicione em `GAMES` (HTML) ou em `PRONTOS`.

## 9. O que foi testado
Num navegador em tela de celular (Chromium): todas as telas abrem sem erro, os jogos prontos iniciam, o RPG de exemplo chega a um final, o editor testa e guarda os 4 modos, e baixar e reimportar funciona. O three.js foi simulado, então **o desenho 3D não foi visto**. Não foram testados: chamadas reais às IAs, nuvem com várias pessoas, gamepad e o APK novo.
