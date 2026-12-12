---
title: CrediPay in your checkout
excerpt: >-
  How to show Boleto a prazo in a checkout integrated by API, from the credit
  assessment to the credit limit page.
hidden: true
metadata:
  robots: noindex
---
This guide is for your product and front-end teams. It shows what the buyer sees in each situation, what the API returns and which text to display. Follow the links to the API reference for endpoint details.

Buyer-facing text is in Brazilian Portuguese. The English translations in parentheses are for your team.

The integration has three stages: the credit assessment before checkout, the payment option at checkout and the buyer's account page after the purchase.

```mermaid
flowchart LR
  subgraph A["1. Before checkout"]
    a1["Buyer logs in"] --> a2["Request analysis"]
    a2 --> a3["Webhook: result"]
  end
  subgraph B["2. At checkout"]
    b1["Look up buyer"] --> b2{"Buyer state"}
    b2 --> b3["Show option"]
    b3 --> b4["Create order"]
  end
  subgraph C["3. After the purchase"]
    c1{"Order status"} -->|"Accepted"| c3["Submit invoice"]
    c1 -->|"Created"| c2["Buyer confirms"] --> c3
    c3 --> c4["Boletos sent"]
    c4 --> c5["Limit page"]
  end
  A --> B --> C
```

<Callout icon="📘" theme="info">
  **What is mandatory.** There are three requirements. Everything else in this guide is a recommendation.

  1. Name the payment option **Boleto a prazo** and display the CrediPay logo alongside it.
  2. Show the credit notice below before the buyer confirms the purchase.
  3. Never show the option as available to a buyer who is not approved or has an overdue installment.
</Callout>

## 1. Before checkout: request the credit assessment early

About half of new credit assessments take around 2 minutes. One in ten takes more than 4 minutes. If you wait until checkout to request the assessment, the buyer has to wait with a full cart.

Request the assessment when the buyer signs up or logs in:

1. Call [`POST /v2/credit-limit/request`](https://docs.credipay.credix.finance/reference/credit_underwrite_request_risk_engine_credit_underwrite_request_post) with the buyer's CNPJ (Brazilian business tax ID) and your store's CNPJ.
2. Receive the result through the `credit-limit.underwrite.finished` webhook. If you prefer to poll, call [`GET /v2/credit-limit/request/:requestId`](https://docs.credipay.credix.finance/reference/get_credit_underwrite_request_risk_engine_credit_underwrite_request__creditunderwritingid__get) until the status is no longer `Created` or `Pending`.
3. Don't show anything to the buyer at this stage. Show the result at checkout.

For assessment statuses and the retry policy, see [Creating buyers](doc:1-criação-de-compradores).

## 2. At checkout: display the option based on the buyer's state

When the buyer reaches the payment step, call [`GET /v2/buyers?taxId=`](https://docs.credipay.credix.finance/reference/buyerscontroller_getbuyers) once. Include Boleto a prazo in the list of payment methods for every logged-in business buyer. What the buyer sees when they open the option depends on their state.

Check the conditions in the order below. The first match determines the buyer's state.

| Order | Condition | Buyer state |
| :-- | :-- | :-- |
| 1 | The lookup returns 404 `BUYER_NOT_FOUND_ERROR` | Not yet assessed |
| 2 | You requested a credit assessment that has not finished | Under review |
| 3 | `frozen` is `true` | Overdue installment |
| 4 | `creditLimitAmountCents` and `availableCreditLimitAmountCents` are both 0 | Not approved |
| 5 | `availableCreditLimitAmountCents` is less than the cart total | Insufficient credit |
| 6 | None of the above | Approved |

Don't use the `eligible` field. It is deprecated and does not reflect all restrictions. Use the credit limit fields instead.

<Tabs>
  <Tab title="Approved">
    **When:** `frozen` is `false` and `availableCreditLimitAmountCents` covers the cart total.

    **What to show:**

    * The available credit limit.
    * The payment terms allowed by your contract. Only include terms whose final installment falls within `maxPaymentTermDays`.
    * The due date and amount of each installment.
    * The credit notice immediately above the button that completes the purchase.

    **How to present payment terms:**

    * **Buyer selects the term.** Use a selector when you want buyers to choose among the payment terms allowed by your contract and `maxPaymentTermDays`.
    * **You set the term.** Use a fixed term when your store determines the payment schedule, for example by product or order value. Show the schedule without a selector and make sure the final installment falls within `maxPaymentTermDays`.

    **Buyer-facing text:**

    * Subtitle: "Limite disponível: R$ 48.000,00" (Available credit: R$ 48,000.00)
    * Credit notice: **[Credit notice — text pending from Credix Legal]**

    ![Boleto a prazo panel for an approved buyer](https://files.readme.io/b7acbd979a720292b0a45fd2d51d1073890382f125b55beddf47987719871b15-boleto-a-prazo-painel_aprovado.png)

    **What to call:** When the buyer completes the purchase using your checkout button, call [`POST /v2/orders`](https://docs.credipay.credix.finance/reference/post-create-order) with the selected or fixed installment schedule.
  </Tab>

  <Tab title="Insufficient credit">
    **When:** `creditLimitAmountCents` is greater than 0 and `availableCreditLimitAmountCents` is less than the cart total. This includes an available limit of 0, when the buyer has used all of it.

    **What to show:** Show the available credit limit and a button to request an increase. Keep the payment option disabled until the available credit covers the cart total.

    **Buyer-facing text:**

    * "Seu limite disponível é R$ 8.000,00, menor que o valor deste pedido." (Your available credit is R$ 8,000.00, which is less than the order total.)
    * Button: "Pedir aumento de limite" (Request a credit limit increase)
    * After the request: "Estamos avaliando o aumento do seu limite. Você pode escolher outra forma de pagamento enquanto isso." (We're reviewing your request for a credit limit increase. You can choose another payment method in the meantime.)

    ![Boleto a prazo panel when available credit is below the cart total](https://files.readme.io/f619329e54e9f3493571be40fedf3e8993b047c2007842f7b8f21250c2b680f2-boleto-a-prazo-painel_limite_abaixo.png)

    **What to call:** Submit a [credit limit increase request](https://docs.credipay.credix.finance/reference/credit_limit_increase_request_risk_engine_credit_limit_increase_request_post) for the difference between the cart total and the available credit. The result arrives through the `credit-limit.increase.finished` webhook. Then look up the buyer again. See [Requesting a credit limit increase](doc:11-solicitação-de-aumento-de-limite-de-crédito).
  </Tab>

  <Tab title="Not yet assessed">
    **When:** `GET /v2/buyers?taxId=` returns 404 `BUYER_NOT_FOUND_ERROR`. CrediPay has never assessed this CNPJ.

    **What to do:** Request a credit assessment now, as described in section 1. Show the Under review state.

    **What to call:** [`POST /v2/credit-limit/request`](https://docs.credipay.credix.finance/reference/credit_underwrite_request_risk_engine_credit_underwrite_request_post).
  </Tab>

  <Tab title="Under review">
    **When:** You requested a credit assessment and it has not finished.

    **What to show:** Tell the buyer that the credit assessment is in progress. Keep other payment methods available so the buyer doesn't have to wait.

    **Buyer-facing text:** "Estamos analisando seu crédito. Isso costuma levar alguns minutos. Você pode escolher outra forma de pagamento ou finalizar a compra mais tarde." (We're reviewing your credit. This usually takes a few minutes. You can choose another payment method or complete your purchase later.)

    ![Boleto a prazo panel while the credit assessment is in progress](https://files.readme.io/6c15b9c925695705f62f2378b481dfd76d3c0fd8d2dba694b2d59f18f2d48e44-boleto-a-prazo-painel_em_analise.png)

    **What to call:** Wait for the `credit-limit.underwrite.finished` webhook, then look up the buyer again.
  </Tab>

  <Tab title="Not approved">
    **When:** Both credit limits are 0 and `frozen` is `false`.

    **What to show:** Disable the payment option and explain why. The `reason` field contains text you can display as returned. If it is `null`, use the default reason below.

    **Buyer-facing text:**

    * "O Boleto a prazo não está disponível para este CNPJ." (Boleto a prazo is not available for this CNPJ.)
    * Default reason: "O comprador não atende aos critérios atuais de crédito." (The buyer does not meet the current credit criteria.)

    ![Boleto a prazo panel for a buyer who is not approved](https://files.readme.io/9bb97f6cf8340ce97281d6a4279d256f2621aeeddac2a1f985b09a41736e175e-boleto-a-prazo-painel_nao_aprovado.png)

    **What to call:** No additional API call.
  </Tab>

  <Tab title="Overdue installment">
    **When:** `frozen` is `true`. The `reason` field explains the restriction. Both credit limits are 0.

    **What to show:** Disable the payment option. Show the reason and a link to your store's page for open boletos (section 3).

    **Buyer-facing text:**

    * Display `reason` as returned by the API.
    * "Pague as parcelas em aberto para voltar a usar o Boleto a prazo." (Pay your outstanding installments to use Boleto a prazo again.)
    * Link: "Ver parcelas" (View installments)

    ![Boleto a prazo panel for a buyer with an overdue installment](https://files.readme.io/2578c319e26ef5da204ab4b79216272695ab7f73e710e88a83bf5d21f527d0fa-boleto-a-prazo-painel_atraso.png)

    **What to call:** No additional API call. There is no webhook for this restriction, so look up the buyer at every checkout.
  </Tab>
</Tabs>

<Accordion title="The buyer belongs to an economic group" icon="fa-sitemap">
  The credit limit belongs to the economic group. All CNPJs in the group share it. Don't add together the credit limits of CNPJs with the same `economicGroupId`.
</Accordion>

<Accordion title="The credit assessment ends with Failed or Rejected" icon="fa-rotate">
  If the status is `Failed`, request another assessment after the time in `retry_after`. Until then, show the Under review state or keep the payment option disabled.

  If the status is `Rejected`, don't request another assessment. Show the Not approved state.
</Accordion>

<Accordion title="POST /v2/orders rejects the order" icon="fa-circle-exclamation">
  The buyer's state can change between the lookup and order creation. If `POST /v2/orders` returns an error, look up the buyer again and display the updated state. Two common cases:

  * 404 `BUYER_NOT_ANALYZED_ERROR`: CrediPay has never assessed the buyer.
  * 400 `ORDER_VALIDATION_AGGREGATE_ERROR`, with `BUYER_DELINQUENT_ERROR` in the `errors` list: the buyer has an overdue installment.
</Accordion>

<Accordion title="inactive or needMoreInfo is true" icon="fa-ban">
  Treat the buyer as Not approved and display `reason`.
</Accordion>

## 3. After the purchase

### Order confirmation

The order must be confirmed before you submit the invoice (nota fiscal, or NF). Read the `status` field in the response to `POST /v2/orders`:

| `status` | What happens | What you do |
| :-- | :-- | :-- |
| `Accepted` or `WaitingForInvoice` | The order is already confirmed. CrediPay does not send the buyer a confirmation email. | Show the purchase as complete and submit the invoice. |
| `Created` | CrediPay emails the buyer a confirmation link. When the buyer confirms, you receive the `order.buyer.accepted` webhook. | Ask the buyer to confirm the order by email. Submit the invoice after you receive the webhook. |

For instructions on submitting the invoice, see [Order formalization](doc:receber-confirmações-e-enviar-notas-fiscais). Once the invoice is accepted, CrediPay emails the boletos to the buyer.

### Credit limit and open boletos page (recommended)

Add a page to the buyer's account area that shows their credit limit and open boletos. This is where the "Ver parcelas" (View installments) link takes buyers who have an overdue installment.

* **Credit limit:** Use `creditLimitAmountCents` and `availableCreditLimitAmountCents` from [`GET /v2/buyers?taxId=`](https://docs.credipay.credix.finance/reference/buyerscontroller_getbuyers).
* **Open boletos:** Call [`POST /v2/repayments/search`](https://docs.credipay.credix.finance/reference/repaymentscontroller_searchrepayments) with the buyer's CNPJ in `buyerTaxIds` and the status `Open`. For each boleto, show the due date, amount and PDF link. The PDF link arrives through the `repayment.created` webhook. See [Receiving boletos](doc:receber-boletos).

![Credit limit and open boletos page](https://files.readme.io/78b3750381212689f587a58f828ae80af0123b69c139d87d0de483da3ed62241-boleto-a-prazo-pagina_limite.png)

