# Loja, Forjaí Pro e pagamentos (guia do dono)

> **A loja está desligada por enquanto.** Para ligar depois, abra o `www/index.html`, procure `LOJA_ON = false` e troque por `true`. O servidor já está pronto.

## Como o dinheiro entra
1. O jogador toca em **Comprar**. O app pede ao servidor um pedido, e o preço vem do servidor, não do app.
2. A função `criar-pagamento` gera um link do Mercado Pago. O jogador paga com Pix ou cartão.
3. O Mercado Pago avisa a função `pagamento-webhook`, que confere o pagamento direto com o Mercado Pago e libera o item, o passe ou a taxa de criador.
4. O dinheiro cai na **sua** conta do Mercado Pago, menos a taxa deles.

## Configurar (uma vez)
1. Crie uma conta de vendedor no Mercado Pago, crie uma aplicação em "Suas integrações" e copie o **Access Token de produção**. Os nomes dos menus podem mudar.
2. No Supabase, vá em **Edge Functions → Secrets** e crie `MP_ACCESS_TOKEN` com esse token.
3. Para a **IA Pro**, crie também os segredos `PRO_AI_URL`, `PRO_AI_KEY` e `PRO_AI_MODEL`. A URL é de qualquer serviço compatível com OpenAI, por exemplo `https://api.groq.com/openai/v1/chat/completions`. **Você paga esse uso.** O limite por assinante por dia fica em `config` (`limite_ia_pro_dia`).
4. Preços e regras ficam na tabela `config` (Table Editor). Os valores são em centavos, e a comissão é em %. Hoje: passe R$ 19,90, taxa de criador R$ 29,90, comissão da plataforma 30%, saque mínimo R$ 20.

Enquanto o `MP_ACCESS_TOKEN` não existir, o botão de pagar mostra "Pagamentos ainda não configurados". Sem os segredos da IA, ela responde "IA Pro ainda não configurada".

## Testar sem pagar
No **SQL Editor**: `select id, titulo, valor_centavos from pedidos order by created_at desc limit 5;` e depois `select confirmar_pedido('ID-DO-PEDIDO', 1990, 'teste-1');`, com o valor igual ou maior que o do pedido.

## Repasse aos criadores
- O criador fica com 70% (valor de `config`). O saldo libera 14 dias depois da venda, para cobrir estornos.
- Pedidos de saque aparecem na tabela `saques` com status `pedido`. Você paga por Pix manualmente e muda o status para `pago`.
- **Impostos e documentos são responsabilidade sua** (por exemplo MEI ou CNPJ, nota fiscal, informe de rendimentos). Converse com um contador antes de abrir as vendas. Crie também uma regra para criadores menores de idade.

## Regras para ficar dentro da lei e das lojas
- Só itens visuais, que nunca dão vantagem nem valem como moeda de aposta.
- Nada de caixas-surpresa pagas.
- Na Play Store, em geral, bens digitais vendidos dentro do app precisam usar o **Google Play Billing**. O Mercado Pago serve para o APK fora da loja. Antes de publicar na Play, troque a cobrança (o RevenueCat é o caminho mais simples).
- O Passe Pro dura 30 dias e a renovação é manual. Não é assinatura recorrente.
- Itens denunciados por 3 jogadores somem sozinhos. Revise o painel de vez em quando.

## Ainda não feito
Assinatura recorrente, Google Play Billing, venda de jogos 2D/3D, estorno automático e painel do dono.
