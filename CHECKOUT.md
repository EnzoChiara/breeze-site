# Checkout da Breeze Studio (Stripe)

Cada botão "Assinar" do site abre o bot, que cria a página de pagamento da
Stripe (cartão ou Pix Automático, cobrança mensal no preço de fundador):

    https://breeze-bot-production.up.railway.app/assinar?plano=solo
    https://breeze-bot-production.up.railway.app/assinar?plano=pro
    https://breeze-bot-production.up.railway.app/assinar?plano=estudio

Os links ficam no objeto `CHECKOUT` do `index.html`. Enquanto a Stripe não
estiver configurada no bot, esses mesmos links levam pro WhatsApp de vendas,
então o site não quebra antes da conta existir. Um link vazio faz o botão abrir
o WhatsApp direto.

Depois do pagamento a Stripe manda a pessoa pra `obrigado.html`, e o bot te
avisa no WhatsApp com nome, e-mail e telefone de quem assinou.

## 1. Na Stripe (você faz, na sua conta)

O passo a passo completo, com as variáveis do Railway e o teste, está no
repositório do bot em `docs/STRIPE.md`. Em resumo:

1. Crie e ative a conta da Stripe com o CNPJ (país Brasil).
2. Deixe **Cartões** e **Pix** ligados nas formas de pagamento.
3. Crie três produtos com preço **Recorrente, BRL, Mensal**:
   Solo **R$ 67**, Pro **R$ 137**, Estúdio **R$ 247**. Copie os IDs `price_...`.
4. Copie a chave secreta e crie o webhook apontando pra
   `https://breeze-bot-production.up.railway.app/stripe/webhook`.
5. Coloque as chaves e os IDs nas variáveis do bot no Railway.
6. Ligue o portal do cliente e os recibos por e-mail.
7. Teste no modo de teste antes de trocar pras chaves reais.

## 2. Ordem pra publicar

1. Publicar o bot com a rota `/assinar` (branch `checkout-stripe` do breeze-studio).
2. Conferir que `/assinar?plano=pro` abre a Stripe (ou o WhatsApp, se a Stripe
   ainda não estiver pronta).
3. Publicar o site (branch `checkout-stripe` deste repositório).

Se o site for publicado antes do bot, os botões de assinar dão erro.

## 3. Mensagens da Maya

Ela pergunta antes de mandar o link. Cada `|||` é uma mensagem separada.

**Quando o estúdio decide fechar**

> Fechado então! Posso te mandar o link da assinatura do {plano}?

Depois do sim:

> Aqui: {link do plano} ||| É R${preço} por mês, no cartão ou no Pix Automático ||| Esse é o preço de fundador, fica travado enquanto a assinatura estiver ativa ||| Assim que o pagamento cair eu te chamo aqui pra configurar tudo

**Quando o teste de 14 dias termina**

> Oi {nome}, seu teste da Breeze acaba {amanhã/hoje} ||| Se quiser continuar comigo atendendo seus clientes, posso te mandar o link da assinatura?

## 4. Depois

- **Preço cheio** (R$ 97 / 197 / 347): crie um preço novo em cada produto e
  troque o ID na variável do Railway. Quem já assinou continua no preço antigo.
- **Teste grátis**: o site promete 14 dias sem cartão, então o teste continua
  pelo WhatsApp e a Maya manda o link no fim. A Stripe também aceita teste
  dentro da assinatura, se um dia você quiser pedir o cartão já no começo.
- **Liberar a conta sozinho**: o webhook já avisa quando a assinatura entra,
  falha ou é cancelada. O próximo passo é o bot ligar e desligar o estúdio
  a partir desses avisos.
