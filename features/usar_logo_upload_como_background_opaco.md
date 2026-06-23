# Ajuste: usar logo enviada também como background opaco

Arquivo base: `cartao_membro_ad_templo_central_bela_cruz.html`

## Objetivo

Corrigir o comportamento após a remoção da imagem padrão.

O cartão deve continuar iniciando limpo, sem nenhuma imagem padrão.

Porém, quando o usuário adicionar uma imagem no campo **Logo da igreja**, essa mesma imagem deve aparecer em dois lugares:

1. Como logo principal no canto superior esquerdo, onde já aparece atualmente.
2. Como imagem de fundo/marca d'água do cartão, de forma centralizada e opaca, como era antes da última modificação.

---

# 1. Comportamento esperado

## Ao abrir o HTML

- Não deve aparecer logo padrão.
- Não deve aparecer imagem de background padrão.
- O cartão deve abrir limpo.

## Ao selecionar uma imagem no campo `Logo da igreja`

A imagem enviada deve aparecer:

- Na logo pequena principal.
- Como marca d'água/background da frente.
- Como marca d'água/background do verso, se o verso já possuir essa área.

## Ao limpar/remover a logo

- A logo pequena deve desaparecer.
- A marca d'água/background também deve desaparecer.
- Não deve voltar nenhuma imagem padrão.

---

# 2. Não criar campo novo

Não criar outro campo de upload para background.

Usar o mesmo campo já existente:

```html
<input type="file" id="logoInput" accept="image/*">
```

A imagem enviada nesse campo deve alimentar tanto a logo principal quanto o background opaco.

---

# 3. Estrutura recomendada no HTML

Manter ou recriar os elementos de marca d'água no cartão.

Na frente:

```html
<div class="watermark logoWatermarkSrc"></div>
```

No verso:

```html
<div class="watermark logoWatermarkSrc"></div>
```

A logo principal deve continuar existindo:

```html
<img class="logo-main logoPequenaSrc" alt="Logo da igreja">
```

Se a logo principal estiver como `div`, pode manter, desde que funcione corretamente. Porém, para melhor qualidade no download, preferir `<img>`.

---

# 4. CSS da marca d'água/background

Adicionar ou garantir o CSS abaixo:

```css
.watermark {
  position: absolute;
  right: 18mm;
  top: 9mm;
  width: 38mm;
  height: 38mm;
  opacity: 0.13;
  z-index: 0;
  background-color: transparent;
  background-repeat: no-repeat;
  background-position: center;
  background-size: contain;
  pointer-events: none;
}
```

Se necessário, ajustar a posição para centralizar melhor no cartão:

```css
.watermark {
  left: 50%;
  top: 50%;
  right: auto;
  transform: translate(-50%, -50%);
  width: 38mm;
  height: 38mm;
  opacity: 0.13;
}
```

Escolher o posicionamento que ficar mais parecido com o layout anterior.

---

# 5. CSS da logo principal

Garantir que a logo principal só apareça quando houver imagem enviada:

```css
.logo-main {
  width: 12mm;
  height: 12mm;
  flex: 0 0 12mm;
  object-fit: contain;
  object-position: center;
  display: none;
  background: transparent;
  border: 0;
  box-shadow: none;
  image-rendering: auto;
}
```

Quando houver logo:

```css
.logo-main.has-logo {
  display: block;
}
```

---

# 6. Variáveis JS

Usar apenas variáveis vazias por padrão:

```js
let logoData = '';
let logoPequenaData = '';
let logoWatermarkData = '';
```

Não usar `logoPadrao` como fallback visual.

Se a variável `logoPadrao` ainda existir, ela não deve ser aplicada automaticamente na tela.

---

# 7. Função para aplicar logo e background

Criar ou ajustar a função `aplicarLogo()` para ficar assim:

```js
function aplicarLogo() {
  const temLogo = Boolean(logoPequenaData || logoData);

  document.querySelectorAll('.logoPequenaSrc').forEach(el => {
    if (temLogo) {
      const src = logoPequenaData || logoData;

      if (el.tagName.toLowerCase() === 'img') {
        el.src = src;
      } else {
        el.style.backgroundImage = `url("${src}")`;
        el.style.backgroundSize = 'contain';
        el.style.backgroundRepeat = 'no-repeat';
        el.style.backgroundPosition = 'center';
      }

      el.classList.add('has-logo');
      el.style.display = '';
    } else {
      if (el.tagName.toLowerCase() === 'img') {
        el.removeAttribute('src');
      }

      el.style.backgroundImage = 'none';
      el.classList.remove('has-logo');
      el.style.display = 'none';
    }
  });

  document.querySelectorAll('.logoWatermarkSrc').forEach(el => {
    if (temLogo) {
      const bg = logoWatermarkData || logoPequenaData || logoData;

      el.style.backgroundImage = `url("${bg}")`;
      el.style.backgroundSize = 'contain';
      el.style.backgroundRepeat = 'no-repeat';
      el.style.backgroundPosition = 'center';
      el.style.display = 'block';
    } else {
      el.style.backgroundImage = 'none';
      el.style.display = 'none';
    }
  });
}
```

---

# 8. Evento de upload da logo

Ajustar o evento do `logoInput` para alimentar as duas imagens:

```js
document.getElementById('logoInput').addEventListener('change', e =>
  readFile(e.target, async data => {
    logoData = data;

    logoPequenaData = await criarLogoPequenaAltaResolucao(data, 1200);
    logoWatermarkData = await melhorarImagemLogo(data, 1200);

    aplicarLogo();
    atualizar();
  })
);
```

Se as funções `criarLogoPequenaAltaResolucao` ou `melhorarImagemLogo` não existirem, usar temporariamente:

```js
logoPequenaData = data;
logoWatermarkData = data;
```

Mas manter as funções de alta resolução se já estiverem implementadas.

---

# 9. Ajustar função de limpar/resetar

Se existir função para limpar logo ou resetar formulário, garantir:

```js
logoData = '';
logoPequenaData = '';
logoWatermarkData = '';

document.getElementById('logoInput').value = '';

aplicarLogo();
atualizar();
```

A limpeza não pode restaurar imagem padrão.

---

# 10. Exportação

Garantir que antes de exportar continue sendo chamado:

```js
aplicarLogo();
```

E que o exportador aguarde imagens carregarem:

```js
await aguardarImagens(elemento);
```

A marca d'água é `background-image`, então se existir função `aguardarLogos()`, manter.

Caso não exista, criar:

```js
async function aguardarLogos() {
  const imagens = [logoPequenaData, logoWatermarkData].filter(Boolean);

  await Promise.all(
    imagens.map(dataUrl =>
      new Promise(resolve => {
        const img = new Image();
        img.onload = resolve;
        img.onerror = resolve;
        img.src = dataUrl;
        if (img.complete) resolve();
      })
    )
  );
}
```

E chamar antes do `html2canvas`:

```js
await aguardarLogos();
```

---

# 11. Resultado esperado final

Após aplicar:

✅ Cartão inicia sem logo.

✅ Cartão inicia sem background.

✅ Ao enviar logo, ela aparece no canto superior esquerdo.

✅ A mesma logo aparece como marca d'água/background opaca.

✅ Ao exportar, a logo e a marca d'água aparecem corretamente.

✅ Ao limpar, logo e background somem.

✅ Nenhuma imagem padrão volta a aparecer.
