# Melhorar qualidade da logo no download

Arquivo base: `cartao_membro_ad_templo_central_bela_cruz.html`

## Problema

A logo agora sai no lugar certo e sem distorcer, porém a qualidade no arquivo baixado fica ruim/pixelada.

No arquivo atual, a logo está sendo aplicada via `background-image` nos elementos `.logoSrc`, e o download usa `html2canvas` com `EXPORT_SCALE = 4`.

## Objetivo

Melhorar a nitidez da logo no PNG/JPG exportado, mantendo o download igual à prévia.

---

## 1. Aumentar a escala de exportação

Alterar:

```js
const EXPORT_SCALE = 4;
```

Para:

```js
const EXPORT_SCALE = Math.max(6, window.devicePixelRatio * 4);
```

Ou, se quiser qualidade máxima fixa:

```js
const EXPORT_SCALE = 8;
```

Recomendação: usar `8` para cartão de identificação, pois o arquivo final fica mais pesado, mas com melhor qualidade.

---

## 2. Preferir PNG para melhor qualidade

No formato JPG sempre existe compressão. Para preservar melhor a logo, usar PNG como formato principal.

No `canvas.toDataURL`, manter PNG sem compressão:

```js
downloadData(canvas.toDataURL('image/png'), nomeArquivo + '.png');
```

Para JPEG, manter qualidade 1, mas avisar que pode perder qualidade:

```js
downloadData(canvas.toDataURL('image/jpeg', 1.0), nomeArquivo + '.jpg');
```

---

## 3. Não usar uma logo pequena como base

A logo embutida no HTML parece ser uma imagem raster/base64. Se ela tiver baixa resolução, o exportador não consegue criar detalhe que não existe.

Adicionar uma observação na interface:

```html
<div class="hint">
  Para melhor qualidade, use uma logo PNG em alta resolução, de preferência com pelo menos 800x800 px.
</div>
```

---

## 4. Criar pré-processamento da logo em alta resolução

Quando o usuário enviar uma logo, converter para um canvas interno maior antes de aplicar no cartão.

Adicionar função:

```js
function melhorarImagemLogo(dataUrl, tamanho = 1200) {
  return new Promise(resolve => {
    const img = new Image();

    img.onload = () => {
      const canvas = document.createElement('canvas');
      canvas.width = tamanho;
      canvas.height = tamanho;

      const ctx = canvas.getContext('2d');
      ctx.imageSmoothingEnabled = true;
      ctx.imageSmoothingQuality = 'high';

      ctx.clearRect(0, 0, tamanho, tamanho);

      const escala = Math.min(tamanho / img.width, tamanho / img.height);
      const largura = img.width * escala;
      const altura = img.height * escala;
      const x = (tamanho - largura) / 2;
      const y = (tamanho - altura) / 2;

      ctx.drawImage(img, x, y, largura, altura);

      resolve(canvas.toDataURL('image/png'));
    };

    img.onerror = () => resolve(dataUrl);
    img.src = dataUrl;
  });
}
```

Depois alterar o evento de upload da logo para usar essa função:

```js
document.getElementById('logoInput').addEventListener('change', e =>
  readFile(e.target, async data => {
    logoData = await melhorarImagemLogo(data, 1200);

    document.querySelectorAll('.logoSrc').forEach(el => {
      el.classList.remove('default-logo');
    });

    atualizar();
  })
);
```

---

## 5. Melhorar renderização de imagem no CSS

Adicionar ou ajustar:

```css
.logo,
.watermark,
.logoSrc {
  image-rendering: auto;
  -webkit-font-smoothing: antialiased;
  transform: translateZ(0);
}
```

Não usar:

```css
image-rendering: pixelated;
image-rendering: crisp-edges;
```

---

## 6. Melhorar função de exportação

Dentro de `exportarCartao`, após gerar o canvas com html2canvas, criar um segundo canvas com suavização alta antes de baixar.

```js
function melhorarCanvasFinal(canvas) {
  const finalCanvas = document.createElement('canvas');
  finalCanvas.width = canvas.width;
  finalCanvas.height = canvas.height;

  const ctx = finalCanvas.getContext('2d');
  ctx.imageSmoothingEnabled = true;
  ctx.imageSmoothingQuality = 'high';
  ctx.drawImage(canvas, 0, 0);

  return finalCanvas;
}
```

Usar assim:

```js
const canvasOriginal = await html2canvas(elemento, {
  backgroundColor: null,
  scale: EXPORT_SCALE,
  useCORS: true,
  allowTaint: true,
  logging: false,
  width: elemento.offsetWidth,
  height: elemento.offsetHeight,
  windowWidth: document.documentElement.scrollWidth,
  windowHeight: document.documentElement.scrollHeight,
  scrollX: 0,
  scrollY: 0
});

const canvas = melhorarCanvasFinal(canvasOriginal);

downloadData(
  canvas.toDataURL(jpeg ? 'image/jpeg' : 'image/png', jpeg ? 1.0 : undefined),
  nomeArquivo + '.' + (jpeg ? 'jpg' : 'png')
);
```

---

## 7. Resultado esperado

Após os ajustes:

- A logo deve sair mais nítida no download.
- O PNG deve ter melhor qualidade que o JPG.
- O visual exportado deve continuar igual à prévia.
- A logo não pode voltar a ficar puxada/distorcida.
- Frente e verso devem continuar exportando normalmente.
