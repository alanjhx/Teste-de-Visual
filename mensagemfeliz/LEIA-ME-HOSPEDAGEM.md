# Mensagem Feliz: como hospedar na Vercel

## O que tem neste pacote

| Arquivo | Para que serve |
|---|---|
| `index.html` | A página inteira (texto, estilo e código) |
| `papai-noel.jpg` | Foto do Papai Noel dentro do celular do vídeo de exemplo |
| `oficina.jpg` | Foto da oficina com os duendes (faixa e cenários) |
| `icon.svg` | Ícone do app |
| `manifest.webmanifest` | Permite instalar a página como app no celular |
| `sw.js` | Deixa o app abrir mais rápido e funcionar sem internet |
| `vercel.json` | Configuração de cache para a Vercel |
| `PLANO.md` | Plano de negócio, preços e concorrência (não precisa ir para o site) |
| `originais/` | Fotos originais em alta resolução (2048×1152), para anúncios e Reels (não precisa ir para o site) |

O site é **estático**: não tem build, banco de dados nem servidor. É só subir os arquivos.

## Opção A: arrastar e soltar (mais simples)

1. Descompacte o `.zip`.
2. No terminal do seu computador, dentro da pasta descompactada: `npx vercel deploy --prod`
   (na primeira vez ele pede login pelo navegador).

## Opção B: pelo GitHub (atualiza sozinho a cada mudança)

1. Abra **vercel.com/new** e conecte com o GitHub.
2. Importe o repositório **alanjhx/Teste-de-Visual**.
3. **Root Directory**: `mensagemfeliz` (importante: na raiz está outro projeto).
4. **Framework Preset**: `Other`. Sem comando de build.
5. **Deploy**.
6. Depois: *Settings → Git → Production Branch* = `claude/cool-hamilton-3mm4na`
   (ou junte esse branch no `main`).

## Domínio

Depois de comprar o **mensagemfeliz.com**: no projeto da Vercel, *Settings → Domains → Add* e siga os registros de DNS que ela mostrar.

## Texto para colar no Claude no Chrome

> Estou logado na Vercel e no GitHub neste Chrome. Quero hospedar um site estático na Vercel.
> 1. Abra https://vercel.com/new e importe o repositório do GitHub **alanjhx/Teste-de-Visual**.
> 2. Antes de fazer o deploy, em "Root Directory" clique em Edit e escolha a pasta **mensagemfeliz**.
> 3. Em "Framework Preset" deixe **Other**, sem comando de build e sem output directory.
> 4. Nome do projeto: **mensagem-feliz**. Clique em Deploy e espere terminar.
> 5. Depois vá em Settings → Git e mude o "Production Branch" para **claude/cool-hamilton-3mm4na**, e faça um novo deploy de produção desse branch.
> 6. Abra a URL final, confira se aparecem a foto do Papai Noel, o trenó voando e os presentes nos preços, e me diga a URL.
> Não altere nada em outros projetos da conta e me pergunte antes de qualquer coisa que envolva pagamento ou domínio.
