# Ajustes no cartão de membro

Arquivo base: `cartao_membro_ad_templo_central_bela_cruz.html`

## Objetivo

Aplicar melhorias visuais e de organização no cartão de membro da Assembleia de Deus Templo Central Bela Cruz, mantendo o padrão 8,5 cm x 5,5 cm, frente e verso, e preservando a funcionalidade de preenchimento/exportação já existente.

---

## Alterações na frente do cartão

### 1. Logo com fundo transparente

Atualmente a logo aparece com um fundo marrom/escuro ao redor.

Ajustar para que a logo seja exibida com fundo transparente, sem caixa, sem fundo colorido e sem borda visual.

Requisitos:

* A imagem da logo deve respeitar transparência PNG, quando existir.
* Remover qualquer `background`, `background-color`, sombra ou wrapper que gere fundo atrás da logo.
* A logo deve continuar posicionada na parte superior esquerda do cartão.
* Manter tamanho proporcional e sem distorção.

---

### 2. Remover a div do versículo

Remover completamente a área/div do versículo na frente do cartão.

Requisitos:

* Remover o bloco visual do versículo.
* Remover qualquer espaço reservado que esteja deixando buraco no layout.
* O cartão deve reorganizar os elementos sem quebrar o alinhamento.

---

### 3. Ajustar a div do nome do membro

A div/faixa onde aparece o nome do membro está muito alta.

Alterações necessárias:

* Diminuir a altura da div do nome do membro.
* Manter o nome centralizado verticalmente.
* Deixar o visual mais parecido com uma faixa de documento.
* Adicionar um degradê na parte superior dessa div/faixa para dar aparência mais elegante.

Sugestão visual:

```css
.member-name-box {
  height: auto;
  min-height: 34px;
  padding: 6px 12px;
  background: linear-gradient(
    to bottom,
    rgba(255,255,255,0.95) 0%,
    rgba(245,245,245,0.85) 45%,
    rgba(255,255,255,0.75) 100%
  );
}
```

O nome deve continuar em destaque, com boa leitura.

---

## Alterações no verso do cartão

### 1. Remover campo Nome

No verso, remover completamente o campo `Nome`.

O nome completo deve aparecer apenas na frente do cartão.

---

### 2. CPF e RG na mesma linha

Organizar os campos `CPF` e `RG` lado a lado na mesma linha.

Exemplo:

```text
CPF: 000.000.000-00      RG: 000000000
```

Requisitos:

* Os dois campos devem ter largura equilibrada.
* Manter boa leitura.
* Não deixar os campos sobrepostos.

---

### 3. SUS logo abaixo

O campo `SUS` deve ficar logo abaixo da linha de CPF e RG, ocupando uma linha própria.

Exemplo:

```text
SUS: 000 0000 0000 0000
```

---

### 4. Estado Civil, Sexo e Validade na mesma linha

Na linha abaixo do SUS, colocar os campos `Estado Civil`, `Sexo` e `Validade` lado a lado.

Exemplo:

```text
Estado Civil: Solteiro(a)    Sexo: M    Validade: 20/05/2026
```

Requisitos:

* Os três campos devem estar na mesma linha.
* Usar grid ou flex para manter alinhamento.
* Em caso de texto maior, evitar quebra ruim no layout.

---

### 5. Centralizar assinatura do Pr. Presidente

A assinatura do Pr. Presidente deve ficar centralizada horizontalmente.

Alterações necessárias:

* Centralizar o bloco da assinatura.
* Manter o texto abaixo da assinatura também centralizado.
* Posicionar esse bloco na parte inferior do verso do cartão.
* Não deixar a assinatura colada na borda inferior.

Sugestão visual:

```css
.signature-area {
  position: absolute;
  bottom: 14px;
  left: 0;
  right: 0;
  text-align: center;
}
```

---

## Observações gerais

* Manter o tamanho final do cartão em `8.5cm x 5.5cm`.
* Manter frente e verso exportáveis.
* Não remover campos do formulário de preenchimento, apenas reorganizar a visualização no cartão.
* Garantir que PNG, JPG/JPEG, PDF/impressão e Word/HTML continuem funcionando.
* Manter o visual em tons neutros, seguindo a tonalidade da logo.
* Não alterar a estrutura principal de exportação, apenas o layout visual.
