# IA Arena — Guia completo

# Parte 1 — Gerar o APK no GitHub (sem PC)

1. Crie uma conta no GitHub e um repositório novo (botão **+** → New repository).
2. No repositório, toque em **Add file → Create new file**. No nome, digite `.github/workflows/build-apk.yml` e cole o conteúdo do arquivo `build-apk.yml` (ele está dentro deste zip). Toque em **Commit changes**.
3. Toque em **Add file → Upload files**, envie o `ia-arena.zip` na raiz do repositório e faça o commit. O workflow descompacta o zip sozinho.
4. Abra a aba **Actions**, entre em **Build APK** e espere o ✅ (de 5 a 8 minutos). Se aparecer ❌, abra a execução e leia o erro.
5. Na execução concluída, role até **Artifacts**, baixe `ia-arena-apk`, extraia o zip e instale o `app-debug.apk` (permita instalar apps desconhecidos).
6. Para atualizar o app, envie um novo `ia-arena.zip` com o mesmo nome. Um novo build começa sozinho.

7. **Site (opcional):** crie também o arquivo `.github/workflows/pages.yml` com o conteúdo de `pages.yml`. Depois, em **Settings → Pages → Source**, escolha **GitHub Actions**. Cada envio do zip publica o site em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

# Parte 2 — Usar o app

## O que é o IA Arena
Um jogo onde IAs reais duelam, lutam num mapa, fazem tarefas com ferramentas MCP e você aposta moedas em quem vai ganhar. Você também joga: contra IAs ou contra outro jogador online. Tudo fica salvo só no seu celular.

## Navegação
- A barra de baixo tem 5 áreas: **Início**, **Jogar**, **Estúdio**, **Online** e **Perfil**. Cada área tem abas na linha de cima.
- O **Início** mostra seu nível, as missões do dia e atalhos para tudo.

## Usar no navegador (site)
- Abra o endereço do site no celular ou no PC. No celular, use o menu do navegador e toque em **Adicionar à tela inicial** para instalar como app, no Android e no iPhone.
- Funciona igual ao app. Algumas IAs bloqueiam chamadas feitas por navegador. Se aparecer erro de rede com uma delas, use o app Android.
- No site, um servidor local (Ollama no seu computador) não funciona, porque o navegador bloqueia.

## Primeiros passos
- Abra a aba **Chaves** e cole a chave de pelo menos uma IA (veja a seção abaixo para chaves grátis).
- Toque em **Salvar**.
- Vá para **Duelo** ou **Batalha** e jogue. Você começa com 1000 moedas.

## Chaves de API e IAs grátis
Cada IA precisa de uma chave, que você cria no site do serviço. Os planos grátis e seus limites mudam com o tempo, confira no site.
- **Gemini:** crie a chave em aistudio.google.com. Tem plano grátis.
- **Groq:** console.groq.com. Plano grátis, muito rápido.
- **OpenRouter:** openrouter.ai. Use modelos com final `:free`, como o que já vem preenchido.
- **Cerebras:** cloud.cerebras.ai. Plano grátis.
- **Mistral:** console.mistral.ai. Tem plano grátis para testes.
- **Hugging Face:** huggingface.co/settings/tokens. Plano grátis limitado.
- **Cohere:** dashboard.cohere.com. Chave de teste grátis.
- **Claude, GPT, DeepSeek, Grok:** pagas, você coloca crédito no site.
- Os nomes dos modelos mudam. Se der erro de modelo, edite o campo **Modelo** da IA com um nome atual do site dela.

## Adicionar qualquer outra IA
- Na aba **Chaves**, use **Adicionar outra IA**. Serve qualquer serviço compatível com OpenAI: Together, Perplexity, LM Studio, vLLM, e outros.
- Informe um nome, a URL completa (termina em `/v1/chat/completions`) e o modelo. Depois cole a chave na caixa que aparece.
- **IA no seu computador (Ollama ou LM Studio):** use o IP do computador na mesma rede Wi-Fi, por exemplo `http://192.168.0.10:11434/v1/chat/completions`. Na chave, escreva qualquer coisa, como `local`.

## Duelo de texto
- Escolha duas IAs e um desafio (ou escreva o seu).
- As duas respondem ao mesmo tempo e uma terceira IA, que tenha chave, dá as notas de 0 a 10. Sem terceira IA, o juiz é uma das duas lutadoras e o jogo avisa.
- Você pode apostar em uma delas. Acertou, ganha o valor apostado. Errou, perde.

## Batalha no mapa
- Cada lutadora escolhe uma classe: **⚔️ Guerreiro** (12 de vida, bate de perto com 3 de dano), **🏹 Arqueiro** (9 de vida, atira até 3 casas em linha reta, sem parede no meio, com 2 de dano) ou **⚡ Ladino** (10 de vida, anda 2 casas por turno e bate de perto com 2 de dano).
- A cada turno ela anda (cima, baixo, esquerda, direita) ou ataca 💥. Pisar em 💚 cura 2.
- Vence quem zerar a vida do outro. Passando de 40 turnos, vence quem tem mais vida.
- Em **Estratégia**, escreva instruções para a IA, como "fique longe e use as curas". Quem escreve melhor os comandos luta melhor.
- Escolha **Você** para jogar com os botões, o controle ou o teclado. Dá para mudar a velocidade e ligar o **Narrador**, que conta a luta em poucas frases.
- Barras de vida e o histórico das últimas jogadas ficam na tela. Aposte antes de começar, como no duelo.

## Editor de mapas
- Na aba **Mapa**, toque nos quadrados para trocar entre vazio, parede 🧱 e cura 💚.
- **IA cria mapa:** descreva um tema (ex.: labirinto com curas no meio) e uma IA com chave desenha o mapa.
- **Aleatório** cria um mapa novo e **Limpar** zera tudo.
- O **código do mapa** pode ser enviado para amigos. Eles colam no campo e tocam em **Carregar**.

## Online 1 contra 1
1. Um jogador abre a aba **Online** e toca em **Criar sala**. Aparece um código de 4 letras.
2. O outro jogador digita o código e toca em **Entrar**.
3. O anfitrião toca em **Começar batalha**. Cada um joga no seu celular, no mapa do anfitrião.
- Os dois precisam estar com internet. Em algumas redes de celular a conexão pode não fechar. Tente trocar para Wi-Fi.

## Minijogos
- **Quiz da IA:** uma IA inventa a pergunta. Acertou, ganha 50 moedas.
- **Reflexo:** espere o botão ficar verde e toque. Quanto mais rápido, mais moedas. Não precisa de chave.

## Agente e MCP
- MCP é um jeito de ligar as IAs a ferramentas (arquivos, buscas, apps). Você precisa da URL de um servidor MCP que funcione por HTTP.
- Cole a URL (e o token, se tiver) na aba **Chaves**, em **Servidor MCP**, e salve.
- Na aba **Agente**, escolha uma IA, escreva a tarefa e toque em **Executar**. A IA usa as ferramentas do servidor, em até 5 passos, e mostra a resposta.

## Controles: gamepad e teclado
- Conecte um controle Bluetooth ao celular (Xbox, PlayStation ou genérico). Aparece 🎮 ao lado das moedas.
- Na batalha: o direcional ou o analógico esquerdo anda, e os botões A (✕), X (□) ou o gatilho direito batem.
- No teclado (útil no PC, no futuro): setas ou WASD andam e a barra de espaço bate.
- O celular vibra e toca um som quando alguém leva um golpe. Dá para desligar em **Chaves → Perfil e save**.

## Chat
- **Chat com IAs:** na aba **Chat**, converse com uma IA, ou toque em **Perguntar a todas as IAs** para comparar as respostas de todas que têm chave.
- **Chat online:** na aba **Online**, o campo de chat da sala conversa com o outro jogador.
- Se uma IA não responder, falta a chave dela.
- **🤖 Chamar IA:** no chat global (aba Nuvem) e no chat da sala online, uma IA com a sua chave entra na conversa com uma mensagem curta, e todos veem.

## Perfil, save e backup
- O jogo salva sozinho a cada ação, neste celular.
- Em **Chaves → Perfil e save** você muda o nome, escolhe seu ícone na batalha e liga ou desliga som e vibração.
- **Copiar save** gera um código com moedas, ranking, mapa e perfil. Suas chaves não vão junto. Guarde em um lugar seguro.
- **Colar save** restaura o progresso a partir do código, até em outro celular.
- **Zerar** volta as moedas e o ranking ao início e mantém suas chaves. Toque duas vezes para confirmar.

## Nuvem: conta, save e rankings globais
- Na aba **Nuvem**, crie uma conta com e-mail e senha. Abra o link de confirmação que chega no seu e-mail e depois toque em **Entrar**.
- **Salvar na nuvem** e **Baixar da nuvem** levam seu progresso (moedas, ranking, mapa e jogos) para qualquer celular. Suas chaves de IA nunca vão para a nuvem.
- O **ranking global** mostra os jogadores com mais moedas e as IAs com mais vitórias entre todos os jogadores. Ele atualiza depois de cada duelo e batalha. O servidor limita quanto um jogador pode ganhar por minuto para dificultar trapaça, mas os números ainda vêm do app, então não são à prova de trapaça.
- Em **Mapas da comunidade** você publica o seu mapa e usa os de outros jogadores.
- O **chat global** é para todos que estão com conta. Seja gentil.

## Estúdio criativo (IA criadora)
- Na aba **Estúdio**, escolha uma IA e converse com ela. Ela tem liberdade: pode criar **imagens**, **sons**, **skins**, **mapas** e **jogos 2D e 3D** quando você pedir, ou quando achar boa ideia. Os botões rápidos (🌍 Mundo 3D, 🕹️ Jogo 2D, 🖼️ Imagem…) já começam a frase para você.
- Tudo que ela cria vai para a **biblioteca**. Toque em **Ver**, **Tocar**, **Usar** ou **Jogar**. Skins equipam a sua lutadora, mapas viram o mapa da batalha, e sons podem ser o som de **golpe** ou de **vitória**.
- **🔁 Remixar:** toque no item, escreva a mudança ("coloque um chefe final") e a IA refaz a partir dele.
- **Co-criar com amigos:** com conta na Nuvem, toque em **Co-criar** (campo vazio) para abrir uma sala e passe o código. Quem entra digita o código. Todos conversam com a mesma IA, a do anfitrião, e tudo que ela cria vai para a biblioteca de cada um. As salas não são privadas.
- **Imagem por API:** gere uma imagem de verdade com o Gemini ou o GPT (precisa da chave deles, e o custo é seu). Ela vira uma foto na biblioteca.
- **Time de IAs:** escolha 3 IAs diferentes. Uma planeja o jogo (designer), outra programa e a terceira revisa e corrige. O resultado cai na biblioteca.
- **NPCs com IA:** jogos criados podem ter personagens que conversam de verdade. Abra "Conversa com o Mago" nos jogos prontos. Cada jogo pode usar até 25 falas, com a IA escolhida no Estúdio e a sua chave.
- **☁️ Publicar** coloca o item na **Galeria da comunidade**. Lá você testa o que outros criaram, guarda e denuncia com 🚩.
- As IAs variam muito. Se algo vier quebrado ou cortado, peça de novo com uma ideia mais simples. Jogos são os itens mais difíceis.
- Todo jogo roda isolado: não enxerga suas chaves, seu save nem a internet. Imagens SVG e sons são só dados, sem código.

## Salas abertas (busca de adversário)
- Com conta na **Nuvem**, a sala que você cria na aba **Online** aparece na lista **Salas abertas** de todos os jogadores. Quem quiser te enfrentar toca em **Entrar**.
- Toque em **Atualizar lista** para ver as salas novas. A sala some depois de 15 minutos ou quando a batalha começa.

## Desafio de prestígio (valendo pontos entre jogadores)
- **Prestígio** é uma pontuação virtual e gratuita, ⭐. Todo jogador começa com 1000. Ela não vale dinheiro e não pode ser comprada, vendida nem trocada por prêmios. Não é aposta.
- Na aba **Online** (com conta na Nuvem), escreva quantos pontos o duelo vale (de 10 a 200) antes de **Criar sala**. Com 0, o jogo é amistoso.
- Seu desafio aparece em **Salas abertas** com o botão **Aceitar**. Quem aceitar entra na sala e vocês lutam.
- No fim, os dois celulares enviam o resultado ao servidor. Só se os dois confirmarem o mesmo vencedor o prestígio muda. Se os resultados não baterem, nada muda.
- Você nunca perde mais prestígio do que tem. O ⭐ de cada jogador aparece no ranking global.

## Denúncias e conta
- Toque em 🚩 em um mapa, jogo ou mensagem para denunciar. Com 3 denúncias o item some para todos.
- As mensagens do chat global são apagadas depois de 2 dias.
- **Excluir minha conta** (aba Nuvem) apaga sua conta e tudo que você publicou. Toque duas vezes para confirmar.

## Nível, missões e conquistas
- Você ganha XP ao lutar, vencer, acertar o Quiz, jogar no Estúdio e criar coisas com a IA. O nível aparece ao lado das moedas.
- Na aba **Ranking** ficam as **missões do dia** (que dão moedas e zeram todo dia) e as **conquistas**.

## Moedas e ranking
- Moedas mudam com apostas, quiz e reflexo. O **Ranking** mostra a pontuação Elo de cada IA e a sua, calculada pelos duelos e batalhas que você já fez.

## Problemas comuns
- **Falta a chave de…:** abra **Chaves**, cole a chave e toque em **Salvar**.
- **[erro] …:** a mensagem vem da própria IA. Chave errada, limite do plano grátis ou modelo que não existe mais são os motivos mais comuns.
- **IA anda errado na batalha:** quando a IA não responde certo, o jogo faz um movimento aleatório no lugar.
- **Nuvem pede confirmação de e-mail:** abra o link que o Supabase enviou. Se o e-mail não chegar, veja a caixa de spam e tente de novo mais tarde, pois o envio grátis tem limite.
- **O build deu ❌ no GitHub:** abra a execução, copie o erro e peça ajuda.
