# anotacoes-JS-3

# Guia de Referência: JavaScript (Fundamentos aos Loops)

Este documento reúne os conceitos essenciais de JavaScript, cobrindo desde operadores básicos até estruturas de repetição e a moderna API de datas.

---

## 1. Operadores e Conversão de Tipos

### Operadores Aritméticos
*   `+` (Soma), `-` (Subtração), `*` (Multiplicação), `/` (Divisão).
*   `%` (Resto da divisão), `**` (Potência).

### Conversão de Dados (Casting)
*   **Para Número:** `Number()`, `parseInt()`, `parseFloat()`.
*   **Para String:** `String(valor)` ou `valor.toString()`.
*   **Para Boolean:** `Boolean(valor)`.
    *   *Falsy:* `0`, `""`, `null`, `undefined`, `NaN`.
    *   *Truthy:* Valores preenchidos e números $\neq 0$.

---

## 2. Condicionais e Lógica

### Comparação Estrita
Utilize sempre `===` e `!==` para comparar **valor e tipo**. O uso de `==` pode causar bugs devido à conversão implícita de tipos.

### Operadores Lógicos
*   `&&` (E): Ambas as condições devem ser verdadeiras.
*   `||` (OU): Ao menos uma condição deve ser verdadeira.
*   `!` (NÃO): Inverte o valor booleano.

### Estruturas de Decisão
*   **If / Else**: Fluxo condicional padrão.
*   **Operador Ternário**: `condicao ? verdadeiro : falso` (Atalhos rápidos).
*   **Switch/Case**: Ideal para múltiplas verificações de uma mesma variável.
*   **Short-Circuit**: `logado && exibirBotao()` ou `nome || "Anônimo"`.

---

## 3. Manipulação de Dados (Strings e Números)

### Strings (Imutáveis)
Métodos retornam uma **nova** string; a original nunca muda.
*   **Busca:** `.includes()`, `.startsWith()`, `.endsWith()`, `.indexOf()`.
*   **Limpeza:** `.trim()`, `.trimStart()`, `.trimEnd()`.
*   **Formatação:** `.toUpperCase()`, `.toLowerCase()`, `.padStart(tamanho, char)`.
*   **Extração:** `.slice(inicio, fim)`, `.split(separador)`.

### Math & Number
*   `Math.floor()` / `Math.ceil()`: Arredonda para baixo ou para cima.
*   `Math.round()`: Arredonda para o mais próximo.
*   `Math.random()`: Gera um número aleatório entre 0 e 1.
*   `.toFixed(n)`: Formata casas decimais (**Retorna uma String**).

---

## 4. Gerenciamento de Datas

### O Legado: Objeto `Date`
*   **Atenção:** Meses começam em **0** (Janeiro = 0, Dezembro = 11).
*   **Problema:** É mutável e tem comportamentos inconsistentes entre navegadores.

### O Futuro: API `Temporal` (ES2026)
*   **Imutável:** Cada operação gera um novo objeto.
*   **Intuitivo:** Meses começam em **1** (Janeiro = 1).
*   **Tipos:** `PlainDate` (Data), `PlainTime` (Hora), `ZonedDateTime` (Com fuso).

---

## 5. Estruturas de Repetição (Loops)

Loops permitem repetir código enquanto uma condição for verdadeira.



### for
Usado quando você sabe exatamente quantas vezes repetir.
```javascript
for (let i = 1; i <= 5; i++) {
  console.log("Linha " + i);
}
