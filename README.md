# Mari Nails — Site de agendamento (v2)

Site da Mari Nails, estúdio de unhas em Paulínia — SP. A cliente escolhe o serviço, marca dia e hora e manda o agendamento no WhatsApp, sem baixar aplicativo.

**Site ao vivo:** https://faksine.github.io/Mari-Nails/

**Versão:** v2 — só esmaltação em gel e alongamento no molde F1, tema rosa.

## Serviços e preços

| Serviço | Preço |
|---|---|
| Esmaltação em gel | R$ 70 |
| Gel + francesinha | R$ 75 |
| Remoção de gel | R$ 30 |
| Alongamento F1 | R$ 130 |
| Manutenção F1 | R$ 110 |
| Remoção de alongamento | R$ 40 |

Preços de lançamento, um pouco abaixo da média de Paulínia, porque a cliente está começando no ramo.

## O que tem neste repositório

- `index.html` — o site inteiro em um único arquivo.
- `README.md` — este arquivo.

## O que falta para o site funcionar de verdade

1. **WhatsApp real da cliente** — hoje o site usa um número fictício de exemplo (`5511999999999`). Sem o número real, nenhum agendamento chega até ela.
2. **Razão social e CNPJ** — hoje estão como marcadores na política de privacidade.

## Como trocar os dados

Tudo se troca dentro do `index.html`. Dá para editar aqui mesmo no GitHub: abra o arquivo, clique no lápis, procure o texto, troque e salve.

**Número do WhatsApp** — procure por:

`var WHATSAPP_NUMBER = "5511999999999"; // FICTÍCIO — trocar pelo número do cliente`

Troque `5511999999999` pelo número real, com DDI + DDD e só números (ex.: 5511912345678). Só existe um lugar para trocar.

**Preços** — os preços estão em centavos, na lista `SERVICES` no script do final do arquivo. Ex.: `price: 7000` significa R$ 70. Troque os valores e o preço muda no site.

**Razão social e CNPJ** — procure por `[Razão social do studio], CNPJ [00.000.000/0000-00]` dentro da política de privacidade e troque pelos dados reais.

**Nome e cidade** — procure por `Mari Nails` e `Paulínia — SP` se precisar trocar.
