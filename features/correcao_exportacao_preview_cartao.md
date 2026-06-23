# Correção: exportação diferente da prévia

Arquivo base: `cartao_membro_ad_templo_central_bela_cruz.html`

## Problema

A imagem gerada/exportada está saindo diferente da prévia exibida na tela.

Na prévia, a frente e o verso aparecem com tamanho menor, centralizados e com layout correto. Porém, ao gerar PNG/JPG, a saída fica maior, com muito espaço branco e proporção diferente.

## Objetivo

Garantir que o arquivo exportado fique exatamente igual ao cartão mostrado na prévia, sem alterar tamanho, escala, espaçamento ou proporção.

---

## 1. Não exportar o container geral da prévia

Hoje o export parece estar capturando uma área maior, provavelmente `#captureArea`, `.preview`, `.cards-wrap` ou algum container que inclui títulos, margens e espaço branco.

Alterar a exportação para capturar somente os cartões reais:

- Frente: `#frontCard`
- Verso: `#backCard`

Não capturar:

- `.preview`
- `.cards-wrap`
- `#captureArea`
- `.side-title`
- Margens externas
- Fundo branco da página

---

## 2. Criar exportação individual da frente e do verso

Ao exportar PNG/JPG/JPEG, gerar uma imagem contendo somente o cartão selecionado, ou gerar dois arquivos separados:

- `nome_completo_do_membro_frente.png`
- `nome_completo_do_membro_verso.png`

Caso queira manter frente e verso no mesmo arquivo, criar uma área temporária apenas para exportação, contendo os dois cartões sem os títulos `FRENTE` e `VERSO` e sem margens exageradas.

---

## 3. Usar dimensões fixas em pixels para exportação

O cartão tem tamanho físico de `8.5cm x 5.5cm`.

Para exportação, usar uma escala fixa para manter qualidade e proporção.

Sugestão:

```js
const EXPORT_SCALE = 4;

async function exportCard(cardElement, filename, type = 'png') {
  const canvas = await html2canvas(cardElement, {
    scale: EXPORT_SCALE,
    backgroundColor: null,
    useCORS: true,
    allowTaint: true,
    scrollX: 0,
    scrollY: 0,
    windowWidth: document.documentElement.scrollWidth,
    windowHeight: document.documentElement.scrollHeight
  });

  const mimeType = type === 'jpeg' || type === 'jpg'
    ? 'image/jpeg'
    : 'image/png';

  const extension = type === 'jpeg' || type === 'jpg' ? 'jpg' : 'png';
  const link = document.createElement('a');
  link.download = `${filename}.${extension}`;
  link.href = canvas.toDataURL(mimeType, 1.0);
  link.click();
}
```

---

## 4. Garantir que o tamanho visual do cartão não dependa do zoom da tela

Na exportação, o resultado não deve depender do zoom do navegador nem do tamanho do monitor.

Evitar capturar elementos que estejam sendo redimensionados por CSS externo.

Se necessário, criar uma cópia temporária do cartão fora da tela:

```js
function cloneCardForExport(cardElement) {
  const wrapper = document.createElement('div');
  wrapper.style.position = 'fixed';
  wrapper.style.left = '-9999px';
  wrapper.style.top = '0';
  wrapper.style.background = 'transparent';
  wrapper.style.padding = '0';
  wrapper.style.margin = '0';

  const clone = cardElement.cloneNode(true);
  clone.style.margin = '0';
  clone.style.transform = 'none';
  clone.style.boxShadow = 'none';

  wrapper.appendChild(clone);
  document.body.appendChild(wrapper);

  return { wrapper, clone };
}
```

E depois exportar o clone:

```js
async function exportSingleCard(cardElement, filename, type) {
  const { wrapper, clone } = cloneCardForExport(cardElement);

  try {
    await exportCard(clone, filename, type);
  } finally {
    wrapper.remove();
  }
}
```

---

## 5. Ajustar função `baixar()`

A função `baixar()` deve verificar o formato escolhido e exportar corretamente.

Para PNG/JPG/JPEG:

```js
async function baixar() {
  const formato = document.querySelector('#formato').value;
  const nomeBase = normalizarNomeArquivo(document.querySelector('#nome').value || 'cartao_membro');

  if (formato === 'png' || formato === 'jpeg' || formato === 'jpg') {
    await exportSingleCard(document.querySelector('#frontCard'), `${nomeBase}_frente`, formato);
    await exportSingleCard(document.querySelector('#backCard'), `${nomeBase}_verso`, formato);
    return;
  }

  if (formato === 'pdf') {
    window.print();
    return;
  }

  if (formato === 'word') {
    exportWord();
    return;
  }
}
```

Função auxiliar:

```js
function normalizarNomeArquivo(texto) {
  return texto
    .toLowerCase()
    .normalize('NFD')
    .replace(/[\u0300-\u036f]/g, '')
    .replace(/[^a-z0-9]+/g, '_')
    .replace(/^_+|_+$/g, '') || 'cartao_membro';
}
```

---

## 6. Remover títulos da exportação

Os textos `FRENTE` e `VERSO` devem aparecer somente na tela para orientação do usuário.

Eles não devem aparecer no PNG/JPG/JPEG final.

Se forem necessários no PDF de conferência, tudo bem, mas na exportação da imagem final não devem aparecer.

---

## 7. Garantir que a prévia e a exportação usem o mesmo HTML

A exportação deve usar os mesmos elementos visuais da prévia:

- `#frontCard`
- `#backCard`
- Mesmas classes CSS
- Mesmos dados preenchidos
- Mesma logo
- Mesma foto
- Mesmo fundo
- Mesmo posicionamento

Não recriar o cartão com outro HTML ou outro CSS apenas para exportar.

---

## 8. Resultado esperado

Ao clicar em gerar arquivo no formato PNG/JPG/JPEG:

- O arquivo da frente deve conter somente a frente do cartão.
- O arquivo do verso deve conter somente o verso do cartão.
- A imagem final deve sair igual à prévia.
- Não deve aparecer espaço branco em volta.
- Não deve aparecer o título `FRENTE` ou `VERSO`.
- Não deve alterar escala, fonte ou posição dos campos.
- O tamanho/proporção final deve continuar equivalente a `8.5cm x 5.5cm`.
