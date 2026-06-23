# Correção: download precisa ficar igual à prévia

Arquivo base: `cartao_membro_ad_templo_central_bela_cruz.html`

## Problema

Na prévia do cartão a logo aparece correta, porém ao baixar/exportar a imagem a logo fica diferente/puxada.  
A exportação precisa gerar exatamente o mesmo visual mostrado na prévia, sem alterar tamanho, proporção, posição, borda, espaçamento ou formato da logo.

## Objetivo principal

Garantir que a imagem exportada pelo botão de download fique idêntica à prévia exibida na tela.

---

## 1. Corrigir a logo para não distorcer no html2canvas

Evitar depender apenas de `<img>` com `object-fit`, porque em alguns casos o `html2canvas` pode renderizar de forma diferente.

Criar uma classe visual para a logo usando `background-image`, `background-size: contain`, `background-position: center` e `background-repeat: no-repeat`.

### Ajuste sugerido no CSS

```css
.logo,
.watermark {
  display: block;
  background-repeat: no-repeat;
  background-position: center;
  background-size: contain;
  object-fit: contain;
  image-rendering: auto;
}

.logo {
  width: 12mm;
  height: 12mm;
  flex: 0 0 12mm;
  border: 0;
  background-color: transparent;
}

.watermark {
  width: 38mm;
  height: 38mm;
  background-color: transparent;
}
```

Se a logo continuar sendo `<img>`, manter também:

```css
.logoSrc {
  object-fit: contain !important;
  aspect-ratio: 1 / 1;
}
```

---

## 2. Evitar que o download altere escala/layout

Antes de chamar `html2canvas`, o elemento exportado deve manter o tamanho real da prévia.

A função de exportação não deve criar outro layout diferente, não deve mudar `width`, `height`, `transform`, `zoom`, `padding`, `font-size`, nem aplicar CSS exclusivo para exportação.

### Ajuste obrigatório no html2canvas

Usar sempre:

```js
const canvas = await html2canvas(elemento, {
  backgroundColor: null,
  scale: 4,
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
```

---

## 3. Exportar diretamente o card da prévia

Não exportar uma cópia reconstruída do cartão.

A exportação deve pegar diretamente:

```js
document.querySelector('#frontCard')
document.querySelector('#backCard')
```

Ou, se for exportar frente e verso juntos:

```js
document.querySelector('#captureArea')
```

O visual exportado precisa ser o mesmo elemento renderizado na tela.

---

## 4. Forçar atualização da logo antes do download

Antes de chamar o `html2canvas`, aguardar o navegador terminar de carregar as imagens.

Adicionar uma função:

```js
function waitForImages(container) {
  const images = Array.from(container.querySelectorAll('img'));

  return Promise.all(
    images.map(img => {
      if (img.complete) return Promise.resolve();

      return new Promise(resolve => {
        img.onload = resolve;
        img.onerror = resolve;
      });
    })
  );
}
```

E usar assim:

```js
await waitForImages(elemento);
await new Promise(resolve => requestAnimationFrame(resolve));
```

---

## 5. Corrigir upload/aplicação da logo

Quando o usuário selecionar uma logo, aplicar a mesma imagem tanto no `src` quanto no `backgroundImage`.

Exemplo:

```js
function aplicarLogo(dataUrl) {
  document.querySelectorAll('.logoSrc').forEach(el => {
    if (el.tagName.toLowerCase() === 'img') {
      el.src = dataUrl;
    }

    el.style.backgroundImage = `url("${dataUrl}")`;
    el.style.backgroundSize = 'contain';
    el.style.backgroundRepeat = 'no-repeat';
    el.style.backgroundPosition = 'center';
  });
}
```

Se possível, trocar os elementos da logo de `<img>` para `<div>` no layout, usando apenas `background-image`, para evitar distorção no download.

Exemplo:

```html
<div class="logo logoSrc"></div>
<div class="watermark logoSrc"></div>
```

---

## 6. Não usar CSS diferente para exportação

Verificar se existe alguma regra aplicada durante o download, como:

```css
.exporting
.download-mode
.print-sheet
```

Se existir, ela não pode alterar:

- `width`
- `height`
- `object-fit`
- `background-size`
- `font-size`
- `transform`
- `zoom`
- `position`
- `padding`
- `margin`

---

## 7. Resultado esperado

Após os ajustes:

- A logo na imagem baixada deve ficar igual à logo da prévia.
- A proporção da logo não pode mudar.
- O tamanho da logo não pode aumentar ou diminuir no download.
- O cartão exportado deve ficar exatamente igual ao cartão exibido na prévia.
- Frente e verso devem manter o mesmo padrão visual.
- Exportação PNG, JPG/JPEG, PDF/impressão e Word/HTML não podem ser quebradas.
