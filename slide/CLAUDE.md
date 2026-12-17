# CLAUDE.md

Apresentação (pitch final EcoFluxo × JLL) feita como uma página HTML única.

## Arquivos

- `presentation.html`: o deck inteiro (CSS, HTML e JS no mesmo arquivo). Cada slide é um `<section class="sec" id="...">` com `data-title`, `data-speaker`, `data-start` e `data-dur`.
- `assets/`: imagens, vídeos (`*.mp4`) e QR codes (`assets/qr/*.svg`). Referencie sempre com caminho relativo.

## Regra principal: cada slide cabe em uma tela cheia

Todo slide deve caber inteiro numa tela de computador em tela cheia (F11 / fullscreen). **Nada pode sair da tela**: nem texto, nem imagem, nem vídeo, nem card, nem sombra cortada, nem elemento sobreposto pelo cabeçalho fixo.

- No modo apresentação (`html.deck`), cada `.sec` tem `height:100vh` e `overflow:hidden`. Isso **corta** o que passa da tela sem avisar: conteúdo que transborda some, não ganha rolagem. Não confie no `overflow:hidden` para resolver; o conteúdo tem de caber de verdade.
- A área útil é `100vh` menos o cabeçalho fixo (`--head-h`, 72px) e os paddings da `.sec`. Considere também o logo fixo no canto superior esquerdo (`#flylogo`) e os controles fixos, que não podem cobrir conteúdo.
- Telas-alvo: no mínimo **1366×768**, **1440×900**, **1536×864** (notebook Windows com zoom 125%) e **1920×1080**. Teste sempre a menor altura (768px), que é onde mais estoura.
- Dimensione pela altura e pela largura: prefira `clamp()` com `vh` e `vw` (ex.: `clamp(80px, min(13vw, 26vh), 250px)`) para números grandes, títulos, imagens e vídeos. Evite tamanhos fixos grandes em `px` que só cabem em 1080p.
- Imagens e vídeos: limite com `max-height` em `vh` e `object-fit`, para não empurrarem o resto para fora.
- Nada de `min-height` maior que a tela dentro do modo deck (ex.: `.sec.tall` com `230vh` não pode valer em `html.deck`).
- Se o conteúdo não couber, a ordem de solução é: cortar texto → reduzir espaçamentos → reduzir fontes (sem ficar ilegível de longe; corpo de texto não abaixo de ~16px em 1366×768) → dividir em dois slides. Nunca deixe transbordar.
- Ao alterar um slide, verifique os vizinhos que compartilham as mesmas classes CSS: uma mudança numa classe afeta todos os slides que a usam.

### Como verificar

Antes de dar uma alteração como pronta, confira cada slide afetado nas resoluções acima, em tela cheia, no modo deck (janela com mais de 1100px de largura e mouse; sem `?scroll` na URL). Um teste rápido no console do navegador, com o slide aberto:

```js
[...document.querySelectorAll('.sec')].forEach(s => {
  const r = s.getBoundingClientRect();
  s.querySelectorAll('*').forEach(el => {
    const b = el.getBoundingClientRect();
    if (b.width && (b.bottom > r.bottom + 1 || b.right > r.right + 1 || b.top < r.top - 1 || b.left < r.left - 1))
      console.warn(s.id, el);
  });
});
```

Atenção: elementos com animação de entrada (`.rv`) podem estar fora da posição final antes da animação; confira depois que o slide terminou de aparecer.

## Outras convenções

- Idioma do conteúdo: português do Brasil.
- Mantenha a identidade visual pelas variáveis de `:root` (cores `--aqua`, `--deep`, `--ink`... e fontes `--display`, `--text`, `--mono`); não crie cores ou fontes soltas.
- Navegação: setas / PageUp / PageDown / roda do mouse avançam um slide por vez. Atalhos: `R` roteiro, `T` cronômetro, `P` imprimir, `Esc` fecha painéis. Não quebre esses atalhos.
- A impressão (`@media print`) usa páginas de 1920×1080; um slide também deve caber em uma página impressa.
- Bibliotecas vêm de CDN (GSAP, three.js) e fontes do Google Fonts: a apresentação precisa de internet para ficar igual.
