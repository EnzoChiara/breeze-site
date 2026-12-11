# Checkout da Breeze Studio (Kiwify)

Os botões "Assinar" de cada plano leem o objeto `CHECKOUT` no `index.html`.
Enquanto um link estiver vazio, o botão abre o WhatsApp de vendas como antes,
então dá pra publicar o site antes de ter os três links.

## 1. Na Kiwify (você faz, na sua conta)

1. Crie a conta na Kiwify com o CNPJ e complete a verificação.
2. Crie três produtos, um por plano: **Produtos > Criar Produto**, tipo de pagamento **Assinatura recorrente**.
   - Breeze Studio · Solo
   - Breeze Studio · Pro
   - Breeze Studio · Estúdio
3. Em cada produto, clique em **Adicionar Plano**:
   - Frequência: **Mensal**
   - Número de cobranças: deixe em branco (sem fim)
   - Preço de fundador: **R$ 67** (Solo), **R$ 137** (Pro), **R$ 247** (Estúdio)
   - Plano não pode ser editado depois de criado. Confira o preço antes de salvar.
4. Em **Configurações > Pagamento**, confira que **Habilitar Pix Automático** está ligado (já vem ligado).
5. Em **Configurações > Páginas de Obrigado**, coloque a página de obrigado do site
   (no endereço padrão do GitHub Pages: `https://enzochiara.github.io/breeze-site/obrigado.html`).
6. Copie o link de checkout de cada produto (**Produtos > [...] > Ver links**).

## 2. No site

Cole os três links no `index.html`:

```js
const CHECKOUT = {
  "Solo": "COLE_O_LINK_DO_SOLO",
  "Pro": "COLE_O_LINK_DO_PRO",
  "Estúdio": "COLE_O_LINK_DO_ESTUDIO"
};
```

## 3. Mensagens da Maya

Ela pergunta antes de mandar o link. Cada `|||` é uma mensagem separada.

**Quando o estúdio decide fechar**

> Fechado então! Posso te mandar o link da assinatura do {plano}?

Depois do sim:

> Aqui: {link do plano} ||| É R${preço} por mês, no cartão ou no Pix Automático ||| Esse é o preço de fundador, fica travado enquanto a assinatura estiver ativa ||| Assim que o pagamento cair eu te chamo aqui pra configurar tudo

**Quando o teste de 14 dias termina**

> Oi {nome}, seu teste da Breeze acaba {amanhã/hoje} ||| Se quiser continuar comigo atendendo seus clientes, posso te mandar o link da assinatura?

## 4. Depois

- **Preço cheio** (R$ 97 / 197 / 347): crie um plano novo em cada produto e troque o link no site.
  Quem já assinou continua pagando o preço antigo.
- **Teste grátis**: a Kiwify ainda não tem período de teste em assinatura,
  então o teste de 14 dias continua pelo WhatsApp e a Maya manda o link no fim.
- **Liberar a conta sozinho**: o próximo passo é o webhook da Kiwify avisar o bot quando a
  assinatura for paga, renovada ou cancelada.
- **Asaas**: quando passar de umas dezenas de clientes, a taxa mais baixa compensa o trabalho de integrar.
