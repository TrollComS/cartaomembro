# Correção específica: logo pequena da frente fica ruim no download

Arquivo base: `cartao_membro_ad_templo_central_bela_cruz.html`

## Problema

A logo usada como marca d'água/background do cartão está ficando aceitável no download.

Porém, a logo visível pequena no canto superior esquerdo, ao lado do nome da igreja, continua saindo com qualidade ruim/pixelada no arquivo exportado.

Na prévia ela aparece melhor, mas no PNG/JPG final ela perde qualidade.

## Objetivo

Corrigir apenas a logo pequena/visível da frente do cartão, mantendo:

- mesma posição;
- mesmo tamanho visual;
- mesma proporção;
- mesma aparência da prévia;
- sem distorcer;
- sem afetar a marca d'água/background.

---

## 1. Separar a logo pequena da marca d'água

Atualmente a mesma classe `.logoSrc` é usada para a logo pequena e para a marca d'água.

Criar classes separadas:

```html
<div class="logo-main logoPequenaSrc default-logo"></div>
<div class="watermark logoWatermarkSrc default-logo"></div>
```

No verso:

```html
<div class="watermark logoWatermarkSrc default-logo"></div>
```

Evitar usar a mesma regra para `.logo-main` e `.watermark`, pois elas têm tamanhos e tratamentos diferentes.

---

## 2. Renderizar a logo pequena como IMG, não como background

A logo pequena deve voltar a ser `<img>`, porque o `background-image` pode ser reamostrado com qualidade ruim pelo `html2canvas` em tamanhos pequenos.

Trocar:

```html
<div class="logo logoSrc default-logo"></div>
```

Por:

```html
<img class="logo-main logoPequenaSrc default-logo" alt="Logo da igreja">
```

Manter a marca d'água como `background-image` ou `div`, pois ela está funcionando bem.

---

## 3. CSS recomendado para a logo pequena

Adicionar:

```css
.logo-main {
  width: 12mm;
  height: 12mm;
  flex: 0 0 12mm;
  object-fit: contain;
  object-position: center;
  display: block;
  background: transparent;
  border: 0;
  box-shadow: none;
  image-rendering: auto;
  transform: translateZ(0);
}

.logo-main.default-logo {
  width: 8.64mm;
  height: 8.64mm;
  flex-basis: 8.64mm;
  margin: 1.68mm;
  border-radius: 50%;
  object-fit: cover;
  object-position: center;
}
```

Importante: não usar `background-size` na `.logo-main`, porque agora ela será `<img>`.

---

## 4. Criar uma versão em alta resolução exclusiva para a logo pequena

A logo pequena aparece em tamanho pequeno, mas precisa ser gerada com mais pixels internamente para o download.

Adicionar função:

```js
function criarLogoPequenaAltaResolucao(dataUrl, tamanho = 1000) {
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

---

## 5. Manter duas variáveis de logo

Criar variáveis separadas:

```js
let logoData = logoPadrao;
let logoPequenaData = logoPadrao;
let logoWatermarkData = logoPadrao;
```

No upload da logo:

```js
document.getElementById('logoInput').addEventListener('change', e =>
  readFile(e.target, async data => {
    logoData = data;

    logoPequenaData = await criarLogoPequenaAltaResolucao(data, 1200);
    logoWatermarkData = await melhorarImagemLogo(data, 1200);

    document.querySelectorAll('.logoPequenaSrc, .logoWatermarkSrc').forEach(el => {
      el.classList.remove('default-logo');
    });

    atualizar();
  })
);
```

---

## 6. Atualizar a função que aplica a logo

Na função `atualizar()` ou equivalente, aplicar assim:

```js
document.querySelectorAll('.logoPequenaSrc').forEach(el => {
  if (el.tagName.toLowerCase() === 'img') {
    el.src = logoPequenaData;
  }
});

document.querySelectorAll('.logoWatermarkSrc').forEach(el => {
  el.style.backgroundImage = `url("${logoWatermarkData}")`;
  el.style.backgroundSize = 'contain';
  el.style.backgroundRepeat = 'no-repeat';
  el.style.backgroundPosition = 'center';
});
```

Não aplicar `backgroundImage` na logo pequena.

---

## 7. Aguardar imagem da logo pequena antes de exportar

A função `waitForImages(container)` precisa encontrar a logo pequena como `<img>`.

Antes de chamar `html2canvas`:

```js
await waitForImages(elemento);
await new Promise(resolve => requestAnimationFrame(resolve));
```

Se já existir, manter.

---

## 8. Evitar JPEG para teste de qualidade

Para testar a qualidade da logo, usar PNG.

JPEG pode comprimir a logo e piorar as bordas.

```js
canvas.toDataURL('image/png')
```

---

## 9. Resultado esperado

Após a correção:

- A logo pequena da frente deve sair nítida no download.
- A marca d'água deve continuar como está.
- O download deve continuar igual à prévia.
- A logo pequena não pode ficar puxada, borrada ou pixelada.
- Frente e verso devem continuar exportando normalmente.
