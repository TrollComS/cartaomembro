# Ajustes finais: foto do membro nítida no download e remoção de vencimento/validade

Arquivo base: `cartao_membro_ad_templo_central_bela_cruz.html`

## Objetivo

Realizar dois ajustes no cartão de membro:

1. Corrigir a foto do membro, que fica embaçada/pixelada ao realizar o download, mesmo estando nítida na prévia.
2. Remover completamente o campo de vencimento/validade do cadastro, da prévia do cartão e da exportação.

---

# 1. Corrigir foto do membro embaçada no download

## Problema

A foto do membro aparece nítida na prévia, mas no arquivo PNG/JPG exportado ela fica embaçada.

No código atual, a foto está sendo aplicada como `background-image` na div `#photoBox`:

```js
box.style.backgroundImage = `url(${data})`;
box.style.backgroundSize = 'cover';
box.style.backgroundPosition = 'center';
```

O `html2canvas` pode renderizar `background-image` com qualidade pior, principalmente quando a imagem é redimensionada dentro de uma div pequena.

## Solução recomendada

Trocar a foto do membro de `background-image` para um elemento `<img>` real dentro da área da foto.

---

## 1.1 Alterar estrutura da foto na prévia

Manter o container:

```html
<div id="photoBox" class="photo empty">FOTO</div>
```

Ao selecionar imagem, o JS deve transformar em:

```html
<div id="photoBox" class="photo">
  <img class="member-photo-img" src="..." alt="Foto do membro">
</div>
```

---

## 1.2 Ajustar CSS da foto

Adicionar/ajustar:

```css
.photo {
  position: absolute;
  left: 4mm;
  width: 22mm;
  height: 27mm;
  border: 1px solid #aeb7c2;
  border-radius: 2mm;
  background: #eef2f6;
  z-index: 2;
  overflow: hidden;
}

.photo.empty {
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 8px;
  color: #777;
  text-align: center;
  padding: 2mm;
}

.member-photo-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  display: block;
  image-rendering: auto;
  transform: translateZ(0);
}
```

Remover da classe `.photo` o uso de:

```css
object-fit: cover;
```

Porque `.photo` será apenas container. O `object-fit` deve ficar no `<img>`.

---

## 1.3 Criar versão de alta resolução da foto

Adicionar função:

```js
function criarFotoAltaResolucao(dataUrl, larguraFinal = 1200, alturaFinal = 1500) {
  return new Promise(resolve => {
    const img = new Image();

    img.onload = () => {
      try {
        const canvas = document.createElement('canvas');
        canvas.width = larguraFinal;
        canvas.height = alturaFinal;

        const ctx = canvas.getContext('2d');
        ctx.imageSmoothingEnabled = true;
        ctx.imageSmoothingQuality = 'high';

        ctx.clearRect(0, 0, larguraFinal, alturaFinal);

        const escala = Math.max(
          larguraFinal / img.naturalWidth,
          alturaFinal / img.naturalHeight
        );

        const largura = img.naturalWidth * escala;
        const altura = img.naturalHeight * escala;
        const x = (larguraFinal - largura) / 2;
        const y = (alturaFinal - altura) / 2;

        ctx.drawImage(img, x, y, largura, altura);

        resolve(canvas.toDataURL('image/png'));
      } catch {
        resolve(dataUrl);
      }
    };

    img.onerror = () => resolve(dataUrl);
    img.src = dataUrl;
  });
}
```

Essa função recorta a foto no padrão vertical, mantendo boa qualidade e simulando `object-fit: cover`.

---

## 1.4 Alterar o evento de upload da foto

Substituir o evento atual:

```js
document.getElementById('fotoInput').addEventListener('change',e=>readFile(e.target,data=>{
  fotoData=data;
  const box=document.getElementById('photoBox');
  box.className='photo';
  box.innerHTML='';
  box.style.backgroundImage=`url(${data})`;
  box.style.backgroundSize='cover';
  box.style.backgroundPosition='center';
}));
```

Por:

```js
document.getElementById('fotoInput').addEventListener('change', e =>
  readFile(e.target, async data => {
    fotoData = await criarFotoAltaResolucao(data, 1200, 1500);

    const box = document.getElementById('photoBox');
    box.className = 'photo';
    box.innerHTML = '';

    box.style.backgroundImage = 'none';
    box.style.backgroundSize = '';
    box.style.backgroundPosition = '';

    const img = document.createElement('img');
    img.className = 'member-photo-img';
    img.alt = 'Foto do membro';
    img.src = fotoData;

    box.appendChild(img);
  })
);
```

---

## 1.5 Ajustar a função limpar foto

Substituir por:

```js
function limpar() {
  fotoData = '';

  const box = document.getElementById('photoBox');
  box.className = 'photo empty';
  box.innerHTML = 'FOTO';

  box.style.backgroundImage = 'none';
  box.style.backgroundSize = '';
  box.style.backgroundPosition = '';
}
```

---

## 1.6 Garantir carregamento da foto antes do download

A função `aguardarImagens(elemento)` precisa continuar aguardando imagens `<img>` dentro do cartão:

```js
async function aguardarImagens(elemento) {
  const imagens = Array.from(elemento.querySelectorAll('img'));

  await Promise.all(
    imagens.map(img =>
      img.complete
        ? Promise.resolve()
        : new Promise(resolve => {
            img.addEventListener('load', resolve, { once: true });
            img.addEventListener('error', resolve, { once: true });
          })
    )
  );
}
```

Como a foto agora será `<img>`, o exportador vai aguardar a foto carregar corretamente antes de gerar o PNG/JPG.

---

# 2. Remover campo vencimento/validade

## Problema

O cartão ainda possui campo de vencimento/validade no formulário e no verso do cartão.

No código atual o campo aparece como `validade`, mas o usuário está tratando como vencimento. Remover tudo relacionado a `validade`.

---

## 2.1 Remover do formulário de cadastro

Remover este bloco:

```html
<div class="row">
  <div>
    <label>Validade</label>
    <input id="validade" value="" placeholder="" inputmode="numeric" maxlength="10">
  </div>
  <div>
    <label>SUS</label>
    <input id="sus">
  </div>
</div>
```

Substituir por:

```html
<label>SUS</label>
<input id="sus">
```

---

## 2.2 Remover do verso do cartão

Remover:

```html
<div class="field validity-field">
  <b>VALIDADE:</b> <span class="validadeTxt"></span>
</div>
```

Não deve aparecer `VALIDADE`, `VENCIMENTO` ou data equivalente no cartão.

---

## 2.3 Ajustar layout do verso

Como a validade será removida, a linha deve ficar apenas com:

```text
Estado Civil    Sexo
```

Ajustar CSS:

```css
.civil-field {
  grid-column: 1 / 8;
}

.sex-field {
  grid-column: 8 / 13;
}

.civil-field,
.sex-field {
  grid-row: 3;
}
```

Remover:

```css
.validity-field {
  grid-column: 9 / 13;
}

.civil-field,
.sex-field,
.validity-field {
  grid-row: 3;
}
```

---

## 2.4 Remover do array de IDs

Remover `validade` do array:

```js
const ids=[
  'igreja',
  'numero',
  'nome',
  'batismo',
  'nascimento',
  'admissao',
  'cpf',
  'rg',
  'estadoCivil',
  'sexo',
  'filiacao',
  'sus',
  'versiculo',
  'presidente'
];
```

---

## 2.5 Remover validade das máscaras de data

Trocar:

```js
const dateFieldIds = new Set(['batismo','nascimento','admissao','validade']);
```

Por:

```js
const dateFieldIds = new Set(['batismo','nascimento','admissao']);
```

---

## 2.6 Remover referências extras

Pesquisar no arquivo por:

```text
validade
validadeTxt
validity-field
VALIDADE
VENCIMENTO
```

Remover todas as referências relacionadas ao campo vencimento/validade.

---

# 3. Testes finais obrigatórios

Após aplicar:

1. Abrir o HTML no navegador.
2. Inserir uma foto de membro em boa resolução.
3. Conferir se a foto aparece nítida na prévia.
4. Exportar em PNG.
5. Conferir se a foto continua nítida no arquivo baixado.
6. Conferir se não existe mais campo `Validade` ou `Vencimento`.
7. Conferir se CPF e datas ainda usam máscara.
8. Conferir se frente e verso exportam normalmente.
9. Conferir se o layout do verso não ficou com espaço estranho após remover validade.
