# Dragon Ball Z — A Saga de Freeza

Experiência web de fã dedicada à Saga de Freeza, com narrativa visual ambientada em Namekusei. O site combina vídeo, personagens e uma linha do tempo interativa.

## Prévia

![Seção de abertura](prints/hero.png)

![Linha do tempo da saga](prints/saga.png)

## Funcionalidades

- Abertura cinematográfica com vídeos de fundo e navegação flutuante;
- Galeria de personagens;
- Jornada horizontal com seis capítulos da saga;
- Carrossel de trailers incorporados pelo YouTube;
- Animações de rolagem e elementos responsivos.

## Tecnologias

- HTML5 e CSS3
- JavaScript puro
- GSAP 3 e ScrollTrigger
- Intersection Observer
- Vídeos locais e incorporações `youtube-nocookie`

## Executar localmente

Sirva a pasta com um servidor estático, como o Live Server do VS Code, e abra `index.html`. Não há etapa de build. A página carrega fontes e bibliotecas por CDN e incorpora vídeos externos, portanto alguns recursos precisam de conexão com a internet.

## Estrutura

```text
.
├── assets/       # Imagens e vídeos
├── css/          # Estilos e componentes visuais
├── docs/         # Especificações de design
├── js/           # Animações e interações
├── prints/       # Capturas de referência
├── DESIGN.md
└── index.html
```

## Aviso

Projeto independente para estudo e demonstração, sem vínculo ou aprovação da Toei Animation, Bandai Namco ou demais titulares. Dragon Ball, seus personagens, marcas e materiais pertencem aos respectivos proprietários.
