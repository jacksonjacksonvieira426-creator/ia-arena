# Forjaí — Guia completo

# Parte 1 — Gerar o APK no GitHub (sem PC)

1. Crie uma conta no GitHub e um repositório novo (botão **+** → New repository).
2. No repositório, toque em **Add file → Create new file**. No nome, digite `.github/workflows/build-apk.yml` e cole o conteúdo do arquivo `build-apk.yml` (ele está dentro deste zip). Toque em **Commit changes**.
3. Toque em **Add file → Upload files**, envie o `forjai.zip` na raiz do repositório e faça o commit. O workflow descompacta o zip sozinho.
4. Abra a aba **Actions**, entre em **Build APK** e espere o ✅ (de 5 a 8 minutos). Se aparecer ❌, abra a execução e leia o erro.
5. Na execução concluída, role até **Artifacts**, baixe `ia-arena-apk`, extraia o zip e instale o `app-debug.apk` (permita instalar apps desconhecidos).
6. Para atualizar o app, envie um novo `forjai.zip` com o mesmo nome. Um novo build começa sozinho.

7. **Site (opcional):** crie também o arquivo `.github/workflows/pages.yml` com o conteúdo de `pages.yml`. Depois, em **Settings → Pages → Source**, escolha **GitHub Actions**. Cada envio do zip publica o site em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Vindo do app IA Arena
O Forjaí instala **ao lado** do app antigo. No antigo, vá em **Perfil → Chaves → Copiar save**. No Forjaí, cole em **Perfil → Chaves**, toque em **Colar save** e digite suas chaves de IA de novo. Depois pode desinstalar o antigo.

# Parte 2 — Usar o app

## O que é o Forjaí
Uma plataforma para criar, jogar e compartilhar jogos 3D, 2D e RPG, feitos por você, por IAs reais (Claude, Gemini, GPT e outras) ou pelos dois juntos. Tudo fica salvo só no seu aparelho, e você escolhe o que publicar.

## Navegação
- A barra de baixo tem 5 áreas: **Início**, **Jogar**, **Criar**, **Social** e **Perfil**. Cada área tem abas na linha de cima.
- O **Início** mostra seu nível, as missões do dia e atalhos.

## Primeiros passos
- Os jogos prontos funcionam sem chave. Abra **Jogar → Meus jogos** e toque em **Jogar**.
- Para a IA criar coisas, abra **Perfil → Chaves**, cole a chave de uma IA e toque em **Salvar**.
- Depois vá em **Criar** e faça o seu primeiro jogo.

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

## Jogar
- **Meus jogos** tem os jogos prontos e todos os que você criou, guardou ou abriu de arquivo. Toque em **Jogar**.
- **Galeria** mostra o que a comunidade publicou (precisa de conta na aba Social). Teste, guarde na sua biblioteca ou denuncie com 🚩.
- Tipos de jogo: **RPG de fala**, **Quiz**, **Jogo 2D**, **Jogo 3D** e **Mapa 3D**.
- Cada jogo tem **⬇️** (baixar e compartilhar) e **✏️** (editar uma cópia).

## Criar jogo à mão
- Em **Criar → Criar jogo**, escolha o tipo e monte o seu. Use **▶️ Testar** a qualquer hora e **💾 Guardar** para mandar para a biblioteca.
- **📖 RPG de fala:** cada cena tem texto, quem fala, emoji e botões de escolha que levam a outras cenas. Marque **Conversar com NPC (IA)** para o jogador falar de verdade com um personagem. No **JSON avançado** dá para usar variáveis, itens e condições.
- **❓ Quiz:** perguntas com opções e a resposta certa.
- **🗺️ Mapa 3D:** veja a seção abaixo.
- **💻 Código 2D/3D:** escreva ou cole o HTML do jogo. Dá para partir de um jogo pronto e mudar. Para NPC com IA, use `await IA(persona, mensagem)`.
- **✨ Pedir para a IA fazer:** escolha uma IA, descreva a ideia e ela preenche o editor. Depois você ajusta à mão.

## Mapa 3D
- O mapa é um terreno em blocos. No editor 3D, toque num bloco para **subir**, **descer** ou **pintar** (grama, pedra, areia, água, madeira, neve, lava e tijolo). Dá para colocar **moedas** e escolher o **ponto de início**. ◀ ▶ giram a câmera e ➕ ➖ aproximam.
- **🎲 Novo mundo** cria um terreno aleatório.
- No modo **🏃 Explorar**, você anda pelo mapa com o joystick (ou WASD e setas), coleta as moedas e volta ao início se cair na lava. Sua skin vira o avatar.
- Dentro do editor, toque em **💾 Guardar**. Depois, na tela do editor de jogos, toque em **Guardar** para mandar para a biblioteca.

## IA criadora (Estúdio)
- Em **Criar → IA criadora**, escolha uma IA e converse com ela. Ela tem liberdade: pode criar **RPGs**, **jogos 2D e 3D**, **mapas 3D**, **quizzes**, **imagens** e **sons**, quando você pedir ou quando achar boa ideia. Os botões rápidos (🌍 Mundo 3D, 🕹️ Jogo 2D, 📖 RPG…) já começam a frase para você.
- Tudo vai para a sua **biblioteca**. Toque em **Jogar**, **Ver**, **Tocar** ou **Usar**.
- **🔁 Remixar:** toque no item, escreva a mudança ("coloque um chefe final") e a IA refaz a partir dele.
- **Imagem por API** (Gemini ou GPT, com a chave deles e custo seu) vira uma foto na biblioteca.
- **Time de IAs:** três IAs diferentes planejam, programam e revisam um jogo 2D ou 3D.
- **NPCs com IA:** jogos podem ter personagens que conversam de verdade (até 25 falas por jogo, com a IA escolhida no Estúdio e a sua chave). Teste "Conversa com o Mago".
- As IAs variam muito. Se algo vier quebrado ou cortado, peça de novo com uma ideia mais simples. Jogos 3D são os mais difíceis.
- Todo jogo roda isolado: não enxerga suas chaves, seu save nem a internet.

## Co-criar com amigos
- Com conta na aba Social, toque em **Co-criar** (campo vazio) na IA criadora para abrir uma sala e passe o código. Quem entra digita o código. Todos conversam com a mesma IA, a do anfitrião, e o que ela cria vai para a biblioteca de cada um. As salas não são privadas.

## Arena de IAs
- Em **Jogar → Arena de IAs**, escolha duas IAs e o tipo de jogo. As duas recebem o mesmo pedido e criam. Você testa os dois e toca em **🏆 Melhor** no que preferir. O resultado muda o ranking das IAs.

## Baixar, compartilhar e abrir jogos
- **⬇️** transforma o jogo num arquivo **.html** completo, que roda em qualquer navegador, até sem internet. No celular abre a janela de compartilhar (WhatsApp, Drive, Arquivos). No PC, baixa direto. Jogos 3D e mapas levam o three.js junto, então o arquivo é grande.
- **📂 Abrir jogo de arquivo** (em Jogar, na IA criadora ou no editor) importa um jogo feito no Forjaí ou qualquer HTML de jogo 2D ou 3D que um amigo mandou.
- **☁️ Publicar** (na biblioteca da IA criadora) coloca o item na Galeria, com conta na aba Social.
- NPCs com IA só falam dentro do app. Num arquivo baixado, eles usam falas prontas.

## Social: conta, ranking e chat
- Em **Social → Comunidade**, crie uma conta com e-mail e senha. Abra o link de confirmação que chega no e-mail e depois toque em **Entrar**.
- **Salvar na nuvem** e **Baixar da nuvem** levam seu progresso e sua biblioteca para outro aparelho. Suas chaves de IA nunca vão para a nuvem.
- O **ranking global** soma os votos de todos os jogadores na Arena. O servidor limita ganhos por minuto, mas os números vêm do app, então não são à prova de trapaça.
- O **chat global** é para quem tem conta. **🤖 Chamar IA** faz uma IA entrar na conversa com a sua chave.
- **Chat com IAs:** em **Social → Chat com IAs**, converse com uma IA ou pergunte para todas de uma vez.

## Controles: gamepad e teclado
- Conecte um controle Bluetooth: o direcional e o analógico viram as setas e o botão A vira a barra de espaço dentro dos jogos 2D e 3D. Aparece 🎮 ao lado das moedas.
- No teclado: setas ou WASD e barra de espaço.

## Nível, missões e conquistas
- Você ganha XP ao jogar, criar, guardar e julgar duelos. O nível aparece ao lado das moedas.
- Em **Perfil → Ranking** ficam o ranking das IAs, as **missões do dia** (que dão moedas e zeram todo dia) e as **conquistas**.

## Perfil, save e backup
- O jogo salva sozinho a cada ação, neste celular.
- Em **Chaves → Perfil e save** você muda o nome, escolhe seu avatar para os mapas 3D e liga ou desliga som e vibração.
- **Copiar save** gera um código com moedas, ranking, mapa e perfil. Suas chaves não vão junto. Guarde em um lugar seguro.
- **Colar save** restaura o progresso a partir do código, até em outro celular.
- **Zerar** volta as moedas e o ranking ao início e mantém suas chaves. Toque duas vezes para confirmar.

## Usar no navegador (site)
- Abra o endereço do site no celular ou no PC. No celular, use o menu do navegador e toque em **Adicionar à tela inicial** para instalar como app, no Android e no iPhone.
- Funciona igual ao app. Algumas IAs bloqueiam chamadas feitas por navegador. Se aparecer erro de rede com uma delas, use o app Android.
- No site, um servidor local (Ollama no seu computador) não funciona, porque o navegador bloqueia.

## Denúncias e conta
- Toque em 🚩 em um jogo, imagem ou mensagem para denunciar. Com 3 denúncias o item some para todos.
- As mensagens do chat global são apagadas depois de 2 dias.
- **Excluir minha conta** (aba Nuvem) apaga sua conta e tudo que você publicou. Toque duas vezes para confirmar.

## Problemas comuns
- **Falta a chave de…:** abra **Chaves**, cole a chave e toque em **Salvar**.
- **[erro] …:** a mensagem vem da própria IA. Chave errada, limite do plano grátis ou modelo que não existe mais são os motivos mais comuns.
- **Nuvem pede confirmação de e-mail:** abra o link que o Supabase enviou. Se o e-mail não chegar, veja a caixa de spam e tente de novo mais tarde, pois o envio grátis tem limite.
- **O build deu ❌ no GitHub:** abra a execução, copie o erro e peça ajuda.
