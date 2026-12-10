# Mensagem Feliz: plano de lançamento (Natal 2026 + Ano Novo 2027)

> Hoje é 10/12. O pico de busca é de 20 a 25/12 e de 29/12 a 01/01.
> Temos **~10 dias** para estar no ar com pagamento e geração de vídeo funcionando.

## 1. Domínio e estrutura

- **Um domínio só: `mensagemfeliz.com`**, com dois caminhos:
  - `mensagemfeliz.com/natal`: página de Feliz Natal (tema verde e vermelho, neve)
  - `mensagemfeliz.com/ano-novo`: página de Feliz Ano Novo (tema azul e dourado, confete)
- Um domínio concentra a autoridade de SEO e os anúncios. Dois domínios dividem a força e dobram o trabalho.
- Opcional: comprar também `mensagemfeliz.com.br` e redirecionar para o `.com`, porque o público é brasileiro e muita gente digita `.com.br`.
- ⚠️ Não consegui confirmar daqui se o domínio está livre (a rede desta sessão não chega até ele). Confira no Registro.br ou na Hostinger/GoDaddy hoje mesmo.

## 2. Formato do app: PWA (web app instalável)

- Abre no navegador direto do link do Reels ou do WhatsApp, **sem passar pela loja**.
- "Adicionar à tela inicial" deixa ele com cara de app (o protótipo já tem `manifest` e `service worker`).
- Não paga os 15–30% da Apple/Google, não espera aprovação de loja (que leva dias e cai bem em dezembro) e não perde a pessoa no "baixar app".

## 3. Cobrança: pacote em vez de assinatura mensal

Assinatura mensal **não combina** com produto sazonal: a pessoa usa em dezembro, esquece e pede estorno em janeiro, o que gera chargeback e reclamação no Reclame Aqui. O que funciona melhor:

### Referência de mercado (dez/2026)

Preços públicos de um concorrente (papainoelchegou.com): **R$ 49,90** por vídeo, **R$ 59,90** para 2 ou 3 crianças no mesmo vídeo, **+R$ 9,90** pela entrega expressa (15 min), garantia de 7 dias e pagamento só por Pix. As ligações com o Papai Noel que achei eram **gratuitas** (campanhas de marcas). Por isso, a ligação funciona melhor como parte do combo do que vendida sozinha e cara. O preço da Elfisanta não aparece nas buscas: confira no site.

### Líder do mercado: Elfi (elfisanta.com.br), lido em 10/12/2026

- Vídeo individual R$ 49,99 e para grupo R$ 59,99 (com 20% de cupom até 10/12: R$ 39,99 e R$ 47,99).
- **Assinatura anual com 40% de desconto**: R$ 29,99 e R$ 35,99. Renova sozinha no Natal seguinte, avisa antes e pode ser cancelada.
- Extras de R$ 20 cada: Ligação do Papai Noel no fim do vídeo e recado escrito pelos pais.
- Vídeos de 7 a 10 min, até 4K, com ator, em até 2 h por e-mail; catálogo de temas (Rudolf, Trenó mágico, Cozinha, Fábrica de presentes, Para adultos); reembolso em até 180 dias.
- O nome é escolhido de uma **lista pré-gravada**: o vídeo já existe e só se encaixam nome e fotos.

### Assinatura anual (versão 4 da página)

Seguindo a Elfi: cobra **uma vez por ano**, avisa antes de renovar no próximo Natal, cancela quando quiser. Isso resolve o problema de chargeback da mensalidade e cria receita recorrente.

| Produto | Compra única | Assinatura anual |
|---|---|---|
| Vídeo | R$ 24,90 | R$ 18,90/ano |
| Combo Mágico | R$ 39,90 | R$ 29,90/ano |
| Ligação | R$ 19,90 | R$ 14,90/ano |
| Extra: recado seu lido pelo Papai Noel | +R$ 9,90 | +R$ 9,90 |

### Nossos preços (versão 2 da página)

| Produto | Nosso preço | Mercado | Custo estimado* | Sobra antes do anúncio |
|---|---|---|---|---|
| Vídeo do Papai Noel | **R$ 24,90** | R$ 49,90 | ~R$ 5,60 | ~R$ 19 |
| **Combo Mágico** (vídeo Natal + vídeo Ano Novo + ligação de 5 min) | **R$ 39,90** | R$ 99,80 só nos dois vídeos | ~R$ 14 | ~R$ 26 |
| Ligação do Papai Noel (5 min) | R$ 19,90 | grátis em campanhas | ~R$ 2,70 | ~R$ 17 |
| Extra: irmãos no mesmo vídeo | +R$ 9,90 | +R$ 10 | ~R$ 1 | |
| Extra: entrega expressa | +R$ 4,90 | +R$ 9,90 | ~R$ 0 | |

\*Estimativas que **precisam ser confirmadas com os primeiros testes**: voz (~R$ 0,30 por vídeo), vídeo com boca sincronizada por IA (~R$ 5 por vídeo de 40 s), ligação por voz com IA (~R$ 0,50 por minuto), taxa do Pix (~1%) e do cartão (~5%).

**O maior custo vai ser o anúncio.** Se cada venda custar R$ 10 a R$ 15 em Meta Ads, o vídeo avulso ainda deixa uns R$ 5 a R$ 9 de lucro e o combo, uns R$ 11 a R$ 16. Por isso a página empurra o combo ("Mais escolhido"). Se o custo do vídeo vier acima de R$ 8, sobe o avulso para R$ 29,90; ainda fica 40% abaixo do mercado.

- **Pix primeiro** (cai na hora, sem chargeback), cartão como segunda opção.
- Gateways rápidos de ligar: **Mercado Pago**, **Asaas** ou **Stripe** (Stripe aceita Pix no Brasil).
- Upsell depois do primeiro vídeo: "Faça o de Ano Novo também por +R$ 14,90".
- Se quiser recorrência de verdade, ela vem depois: um passe anual (Natal, Dia das Mães, aniversários etc.).

## 4. Geração do vídeo (o coração do produto)

Fluxo por pedido:

1. O usuário preenche o formulário e o **roteiro** é montado (o protótipo já faz isso com modelos por parentesco e tom).
2. **Voz**: texto vira fala com uma voz de "bom velhinho" criada no ElevenLabs (voz desenhada, não clonada de ninguém real).
3. **Vídeo**: o áudio é sincronizado nos lábios de um Papai Noel com aparência própria, gerado por IA (Higgsfield / lipsync).
4. Entrega do link e do download, com botão "Enviar no WhatsApp".

Dica de custo: **pré-gravar a abertura e o fechamento** e gerar com IA só o trecho com o nome e o detalhe. Fica mais barato e mais rápido na véspera de Natal, quando tudo vai estar congestionado.

Backend mínimo: Supabase (login por e-mail/WhatsApp e tabela de pedidos) + uma fila (função serverless) que chama as APIs de voz e vídeo e avisa quando termina.

## 5. Criativos (Reels / TikTok, na linha MTK)

- Papai Noel olhando pra câmera: *"Ei, você que está vendo esse vídeo... quer que eu fale o nome do seu filho?"*
- Reação real: a criança ouvindo o próprio nome (UGC, com autorização dos pais).
- "Mandei isso no grupo da família e…" (reação dos parentes).
- Versão Ano Novo a partir do dia 26: "O Papai Noel ainda não foi de férias".
- Versão B2B: "Mande para os seus clientes com o logo da sua loja".

## 6. SEO e busca (o que o pessoal digita)

Termos a cobrir com páginas/títulos:
- "vídeo do papai noel com nome", "papai noel falando o nome da criança"
- "mensagem de natal personalizada", "mensagem de feliz natal para família"
- "vídeo de feliz ano novo personalizado", "mensagem de ano novo para whatsapp"
- "mensagem de natal para clientes"

O protótipo já tem título, descrição e FAQ estruturado (schema FAQPage). SEO orgânico demora a pegar; **para este ano, o tráfego vem dos Reels e de anúncio pago**. O SEO prepara o terreno para dezembro de 2027.

## 7. Cronograma até o Natal

| Dias | Entrega |
|---|---|
| 10–11/12 | Comprar domínio, criar a voz e o personagem do Papai Noel, testar 5 vídeos |
| 12–14/12 | Pagamento (Pix) + fila de geração + entrega por link |
| 15–16/12 | Publicar, testar com amigos e família, gravar os primeiros Reels |
| 17–24/12 | Anúncio ligado, postar Reels todo dia, acompanhar a fila |
| 26–31/12 | Virar o tema para Ano Novo e reaproveitar quem comprou no Natal |

## 8. Cuidados

- Usar o Papai Noel "genérico" (personagem de domínio público), **sem** marca de terceiros (Coca-Cola, shoppings etc.).
- Filtro de palavrão e de nomes ofensivos no formulário, porque o Papai Noel vai falar o que a pessoa digitar.
- LGPD: dizer o que é guardado (nome e vídeo) e apagar os vídeos depois de, por exemplo, 60 dias.
- Não usar depoimentos nem notas inventadas; pôr os reais assim que chegarem.
