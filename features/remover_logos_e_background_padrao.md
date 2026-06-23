# Ajuste Final: Remover Logos e Imagens Padrão do Cartão

Arquivo base: `cartao_membro_ad_templo_central_bela_cruz.html`

## Objetivo

Remover completamente qualquer imagem padrão carregada automaticamente no cartão.

O cartão deve iniciar totalmente limpo, sem logos e sem imagens de fundo.

As imagens só devem aparecer quando o usuário selecionar um arquivo pelos campos de upload correspondentes.

---

# 1. Remover logo padrão da igreja

## Problema

Atualmente existe uma imagem padrão de logo da igreja sendo exibida mesmo quando nenhum arquivo foi enviado.

Isso faz com que:

- O cartão já carregue com um logo.
- O usuário seja obrigado a substituir a imagem existente.
- O cartão nunca fique totalmente limpo.

---

## Solução

Remover qualquer atribuição automática de imagem ao elemento de logo.

Pesquisar por:

```js
logoData = ...
```

ou

```js
logo.src = ...
```

ou

```js
background-image:url(...)
```

que esteja apontando para uma imagem padrão.

Remover completamente essas definições.

---

## Resultado esperado

Ao abrir a página:

- Nenhum logo aparece.
- O espaço do logo fica vazio.
- O logo só aparece após utilizar o campo de upload do logo.

---

# 2. Remover imagem padrão do background

## Problema

Atualmente o fundo decorativo do cartão utiliza uma imagem padrão carregada automaticamente.

Mesmo sem selecionar arquivo, o cartão já possui uma imagem de fundo.

---

## Solução

Remover toda definição automática relacionada ao background.

Pesquisar por:

```js
bgData = ...
```

```js
backgroundData = ...
```

```js
backgroundImage = ...
```

```css
background-image:url(...)
```

```html
<img src="alguma-imagem-padrao">
```

ou qualquer referência equivalente.

Remover completamente.

---

## Resultado esperado

Ao abrir a página:

- O cartão deve possuir apenas as cores definidas no layout.
- Nenhuma imagem decorativa deve aparecer.
- O fundo só deve existir quando enviado pelo campo de upload do background.

---

# 3. Ajustar comportamento do upload do logo

## Comportamento esperado

Quando o usuário selecionar uma imagem:

```text
Selecionar arquivo
↓
Logo aparece no cartão
```

Quando não existir arquivo:

```text
Sem arquivo
↓
Sem logo
```

---

## Validação

Garantir que o código faça algo semelhante a:

```js
if (logoData) {
  exibirLogo();
} else {
  ocultarLogo();
}
```

Não deve existir fallback para imagem padrão.

---

# 4. Ajustar comportamento do upload do background

## Comportamento esperado

Quando o usuário selecionar uma imagem:

```text
Selecionar arquivo
↓
Background aparece
```

Quando não existir imagem:

```text
Sem imagem
↓
Sem background
```

---

## Validação

Garantir que exista lógica semelhante a:

```js
if (backgroundData) {
  aplicarBackground();
} else {
  removerBackground();
}
```

Não deve existir fallback para imagem padrão.

---

# 5. Ajustar funções de limpeza

Verificar funções como:

```js
limpar()
reset()
novoCartao()
```

ou equivalentes.

Ao limpar o formulário:

```js
logoData = '';
backgroundData = '';
```

Além disso:

```js
logoElement.src = '';
logoElement.style.display = 'none';
```

e

```js
backgroundElement.style.backgroundImage = 'none';
```

---

# 6. Verificar exportação

Ao exportar PNG/JPG:

## Sem imagens enviadas

O cartão deve exportar:

- Sem logo.
- Sem imagem de fundo.
- Apenas layout padrão.

## Com imagens enviadas

O cartão deve exportar:

- Com logo enviado pelo usuário.
- Com background enviado pelo usuário.

---

# 7. Resultado final esperado

Ao abrir o HTML:

✅ Nenhum logo aparece.

✅ Nenhuma imagem de fundo aparece.

✅ Nenhuma imagem padrão é carregada.

✅ Logo só aparece após upload.

✅ Background só aparece após upload.

✅ Limpar formulário remove logo e background.

✅ Exportação continua funcionando normalmente.

---

# Pesquisa obrigatória

Pesquisar no arquivo inteiro por:

```text
logoData
backgroundData
bgData
logo.png
logo.jpg
logo.jpeg
logo.webp
background.png
background.jpg
background.jpeg
background.webp
backgroundImage
background-image
src=
url(
```

Remover qualquer imagem padrão encontrada.

Somente imagens enviadas pelo usuário devem ser utilizadas.
