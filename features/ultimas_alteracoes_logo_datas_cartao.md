# Últimas alterações no cartão de membro

Arquivo base: `cartao_membro_ad_templo_central_bela_cruz.html`

## Objetivo

Aplicar as últimas alterações no cartão:

1. Trocar a logo padrão atual pela nova imagem enviada.
2. Usar essa mesma imagem como marca d'água/background padrão do cartão.
3. Remover os textos padrão dos campos de data, deixando os campos vazios.

Imagem nova enviada:

```text
Logo_Tipo_Assembleia_de_Deus-removebg-preview.png
```

---

## 1. Substituir a logo padrão atual

A imagem padrão atual embutida no HTML deve ser substituída pela nova logo enviada.

### O que deve ser feito

- Converter a nova imagem PNG para Base64.
- Substituir o valor da variável `logoPadrao` pelo Base64 da nova imagem.
- Garantir que essa nova logo seja aplicada tanto na logo pequena quanto na marca d'água/background.
- Manter transparência da imagem PNG.
- Não deixar fundo branco, marrom ou qualquer cor atrás da logo.

Exemplo:

```js
const logoPadrao = 'data:image/png;base64,NOVO_BASE64_AQUI';
```

---

## 2. Usar a mesma logo como background/marca d'água

A nova imagem também deve ser usada como imagem padrão de fundo/marca d'água do cartão.

Aplicar em:

```html
<div class="watermark logoWatermarkSrc default-logo"></div>
```

ou no seletor equivalente já existente.

### Requisitos

- A marca d'água deve continuar suave/transparente.
- Manter `opacity` baixa, semelhante ao comportamento atual.
- Não distorcer a imagem.
- Usar `background-size: contain`.
- Usar `background-position: center`.
- Usar `background-repeat: no-repeat`.

Exemplo CSS:

```css
.watermark {
  background-size: contain;
  background-position: center;
  background-repeat: no-repeat;
  opacity: 0.13;
}
```

---

## 3. Usar a mesma logo como logo pequena padrão

A logo pequena no canto superior esquerdo também deve usar a nova imagem como padrão.

Se estiver como `<img>`:

```js
document.querySelectorAll('.logoPequenaSrc').forEach(el => {
  el.src = logoPequenaData || logoPadrao;
});
```

Se estiver como `background-image`, aplicar:

```js
el.style.backgroundImage = `url("${logoPadrao}")`;
```

Mas para melhor qualidade, manter a logo pequena como `<img>`.

---

## 4. Remover textos padrão dos campos de data

Atualmente os campos de data aparecem com:

```text
__/__/____
```

Isso deve ser removido.

### Campos afetados

- Data de batismo
- Data de nascimento
- Admissão
- Validade

### Alteração no HTML

Trocar:

```html
<input id="batismo" value="__/__/____">
<input id="nascimento" value="__/__/____">
<input id="admissao" value="__/__/____">
<input id="validade" value="__/__/____">
```

Por:

```html
<input id="batismo" value="" placeholder="">
<input id="nascimento" value="" placeholder="">
<input id="admissao" value="" placeholder="">
<input id="validade" value="" placeholder="">
```

---

## 5. Remover valores padrão também da prévia

Na prévia do cartão, os campos de data não devem mostrar nada se o usuário não digitou nada.

Na função `atualizar()` ou equivalente, evitar fallback para `__/__/____`.

### Não usar:

```js
batismoTxt.textContent = batismo.value || '__/__/____';
```

### Usar:

```js
batismoTxt.textContent = batismo.value.trim();
nascimentoTxt.textContent = nascimento.value.trim();
admissaoTxt.textContent = admissao.value.trim();
validadeTxt.textContent = validade.value.trim();
```

---

## 6. Manter máscara automática de data

Mesmo com os campos vazios, a máscara deve continuar funcionando quando o usuário começar a digitar.

Formato final:

```text
00/00/0000
```

A função de máscara pode continuar igual:

```js
function maskDate(value) {
  return value
    .replace(/\D/g, '')
    .slice(0, 8)
    .replace(/(\d{2})(\d)/, '$1/$2')
    .replace(/(\d{2})(\d)/, '$1/$2');
}
```

---

## 7. Resultado esperado

Após as alterações:

- A nova imagem enviada será a logo padrão do cartão.
- A nova imagem será usada também como marca d'água/background.
- A logo continuará transparente e sem fundo estranho.
- Os campos de data ficarão vazios inicialmente.
- As datas só aparecerão no cartão quando forem digitadas.
- As máscaras de data continuarão funcionando normalmente.
- A exportação PNG/JPG/PDF deve continuar igual à prévia.
