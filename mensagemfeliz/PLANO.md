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

| Pacote | Preço | Para quem |
|---|---|---|
| 1 vídeo | R$ 19,90 | impulso, testar |
| **Família (5 vídeos, Natal + Ano Novo)** | **R$ 39,90** | âncora, onde fica a maior parte da receita |
| Passe Temporada (até 06/jan, uso justo de 30 vídeos, logo da marca) | R$ 59,90 | pequenos negócios mandando para clientes |

- **Pix primeiro** (cai na hora, sem chargeback), cartão como segunda opção.
- Gateways rápidos de ligar: **Mercado Pago**, **Asaas** ou **Stripe** (Stripe aceita Pix no Brasil).
- Upsell depois do primeiro vídeo: "Mande também para a vovó por +R$ 9,90".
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
