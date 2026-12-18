# Portfólio — Leticia Uchôa Pereira

Site pessoal (uma página, HTML + CSS + JavaScript puro, sem dependências) de Leticia Uchôa Pereira: marketing, comunicação visual e criação de conteúdo.

## Como visualizar

1. Extraia a pasta do ZIP.
2. Abra `index.html` em um navegador moderno.

Para testar no celular na mesma rede, rode `python3 -m http.server` na pasta e acesse pelo IP do computador.

## Como publicar

Envie o conteúdo da pasta para a raiz de uma hospedagem estática (Vercel, GitHub Pages, Netlify etc.). Mantenha a pasta `assets` junto de `index.html`; as imagens usam caminhos relativos. No Vercel, não é preciso configurar nada além do projeto apontando para a raiz do repositório.

## O que mudou nesta versão

**Carrossel de projetos no Pinterest.** Os quatro Pins fornecidos aparecem como capas nos slides do carrossel `#projetos`, em vez de cards separados. Cada capa e botão abre o Pin correspondente. A navegação usa setas sobre a capa, pontos, teclado (← →), arraste no celular e avanço automático (6,5 s), com pausa ao passar o mouse, ao focar ou quando a aba fica em segundo plano.

**Tela de carregamento refeita.** O antigo "intro" com animação fixa virou um loader controlado por JavaScript: barra de progresso real, contagem em %, sai só depois do carregamento (mínimo de ~0,75 s no celular e ~0,95 s no desktop, com limite de 4 s), pode ser pulado com um toque e não trava a rolagem da página. O texto "Marketing ✦ Criatividade ✦ Comunicação" agora quebra linha no celular (antes estourava a tela). Nas visitas seguintes da mesma sessão, ele não aparece.

**Capas e imagens do carrossel.** As quatro capas dos Pins ficam localmente em `assets/projetos/` e se adaptam à altura do carrossel em desktop e celular, sem duplicar os projetos em uma grade de cards.

**Textos de apresentação das seções.** Os parágrafos soltos ao lado dos títulos (marketing, sobre mim, projetos, habilidades e processo) viraram cartões com selo, frase em destaque e aspas decorativas, com versão escura na seção de marketing.

**Hero e história pessoal.** A chamada inicial agora é “Ideias que conectam”, e o convite “Role para descobrir” ganhou uma seta animada, também visível no celular. O destaque da frase de foco em marketing tem contraste reforçado. A seção “Sobre mim” apresenta formação, raízes em Cidade Tiradentes e próximos passos em etapas narrativas, sem acrescentar fatos biográficos.

**Contato mais chamativo.** Novo selo "Aberta a novas conversas", cartão de redes com borda degradê, ícones maiores, nome da rede e ação no hover (escrever/abrir). A rede visual agora é o Pinterest (perfil `madebyleuc`). O botão "Entre em contato" abre uma mensagem de e-mail e ocupa toda a largura disponível no celular.

**Ajuste visual para celular.** Cabeçalhos e cartões introdutórios de todas as seções ficam empilhados, com cartões usando a largura disponível e títulos quebrando sem invadir a tela. As setas do carrossel ficam sobre a capa do Pin, centralizadas também em telas estreitas.

**Fluidez (mobile e desktop).**
- O cálculo de rolagem (barra de progresso, manifesto, parallax, link ativo do menu) agora usa posições medidas uma vez e recalculadas só ao redimensionar ou carregar fontes, sem ler o layout a cada quadro.
- Parallax da foto com `translate3d`, sem repintar a imagem inteira.
- Efeitos de mouse (brilho, inclinação 3D, holofote dos cards, botões magnéticos) só no desktop e pausados quando o elemento sai da tela.
- `backdrop-filter` desligado no menu do celular e na área de contato; textura de grão desligada no mobile.
- CTA flutuante vira ícone redondo no celular e agora só aparece ao rolar para cima, para não cobrir o conteúdo durante a leitura.
- Imagem do hero com `preload`/`fetchpriority`, imagens com `width`/`height` e `loading="lazy"`.
- Todas as animações respeitam `prefers-reduced-motion`.

Teste de rolagem em celular emulado (390 px, CPU 4x mais lenta): nenhuma tarefa longa e nenhum quadro acima de 50 ms.

## Imagens

Os arquivos WebP são usados no site para carregar mais leve. Os JPEG originais das imagens preexistentes também foram preservados na pasta `assets`; as quatro novas capas dos projetos estão em `assets/projetos/`.

## Prévia para compartilhamento

`og:image` já aponta para `https://portifoliomarketing.vercel.app/assets/leticia.jpg`. Se o domínio mudar, atualize essa linha e a `twitter:image` no início do `index.html` (use o endereço absoluto).

## Como atualizar o repositório do GitHub

```bash
# na pasta do projeto
git remote add origin https://github.com/Danilimil/portifolio_marketing.git   # só na primeira vez
git add -A
git commit -m "Descrição da mudança"
git push origin main
```

## Estrutura

```
index.html                        página única (estilos e scripts embutidos)
assets/leticia.webp|jpg           retrato
assets/cidade-tiradentes-cinza.*  foto de Cidade Tiradentes
assets/projetos/*.webp            capas dos quatro projetos ligados ao Pinterest
```
