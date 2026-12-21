# Plano: IA Arena como site

## Vale a pena? Sim, junto com o app
O jogo já é uma página web. O mesmo código vira:
1. **Site/PWA** (novo): grátis, abre por link, instala na tela inicial, atualiza sozinho e funciona no iPhone sem Mac nem conta de desenvolvedor.
2. **APK Android** (já existe): melhor para IAs que bloqueiam navegador e para a Play Store.
3. **PC** (futuro): é o mesmo site, e o controle (gamepad) e o teclado já funcionam.

## Como funciona
- O site é publicado de graça pelo GitHub Pages, com o arquivo `pages.yml`. Cada envio do zip atualiza o site.
- O servidor continua no Supabase (contas, ranking, galeria, chat). As chaves de IA continuam só no aparelho de cada jogador.
- Um service worker guarda o jogo para abrir mesmo sem internet (as IAs precisam de internet).

## Vantagens
- Sem loja e sem taxas de loja. Quando ligar pagamentos, o Pix e o Mercado Pago funcionam direto no site.
- Link para divulgar, compartilhar mapas e jogos, e mostrar a galeria.
- iPhone e PC sem trabalho extra.

## Cuidados
- **CORS:** algumas APIs de IA bloqueiam chamadas de navegador. Claude, Gemini, GPT, Groq e OpenRouter costumam funcionar. DeepSeek, Cohere e servidores MCP podem falhar. Nesses casos, use o APK.
- **Chaves:** ficam no armazenamento do navegador. Não use o site em computador de outras pessoas.
- **IA local (Ollama):** não funciona no site, porque o navegador bloqueia endereços http.
- **Endereço:** o link padrão é `usuario.github.io/repositorio`. Um domínio próprio (ex.: iaarena.com.br) custa cerca de R$ 40 por ano e dá mais credibilidade.
- **Regras:** o site também precisa de política de privacidade, verificação de idade e moderação (veja `PUBLICAR_E_MANTER.md`).

## Passos
1. Criar `.github/workflows/pages.yml` com o conteúdo de `pages.yml`.
2. No GitHub: Settings → Pages → Source → GitHub Actions.
3. Subir o `ia-arena.zip`. O link do site aparece na aba Actions, no fim da execução, e em Settings → Pages.
4. Abrir o link no celular e usar **Adicionar à tela inicial**.
5. Depois: domínio próprio, página de apresentação e galeria pública.
