# Exercícios de Planilhas — Referências Relativas e Absolutas

## Objetivo

Praticar a criação de planilhas utilizando **referências relativas** (`A1`) e **referências absolutas** (`$A$1`) em fórmulas.

---

# Exercício 1 — Folha de pagamento

Crie uma planilha para calcular o salário líquido de funcionários.

| Funcionário | Salário Bruto | Desconto INSS | Salário Líquido |  |  | INSS (%) |
|---|---:|---:|---:|---:|---:|---:|
| Ana | 2500,00 | | | |
| Bruno | 3200,00 | | | |
| Carla | 4100,00 | | | |
| Diego | 5000,00 | | | |
| Elisa | 2800,00 | | | |

### Regras

1. Em uma célula separada, por exemplo `G2`, informe a taxa de INSS de **8%**.
2. Calcule o **Desconto INSS** multiplicando o salário bruto pela taxa.
3. Calcule o **Salário Líquido** subtraindo o desconto do salário bruto.
4. Ao copiar as fórmulas para as demais linhas:
   - A referência ao **salário bruto** deve ser relativa.
   - A referência à **taxa de INSS (`G2`)** deve ser absoluta.
5. Observe o que acontece com a fórmula quando ela é copiada para as linhas seguintes.

### Desafio

Altere a taxa de INSS de **8% para 10%** e observe se todos os salários líquidos são atualizados automaticamente.

---

# Exercício 2 — Controle de vendas com comissão

Crie uma planilha para calcular a comissão de vendedores.

| Vendedor | Produto | Quantidade | Preço Unitário | Total da Venda | Comissão | | | Taxa de Comissão (%) |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| João | Notebook | 3 | 2500,00 | | |
| Maria | Monitor | 5 | 1200,00 | | |
| Pedro | Teclado | 10 | 150,00 | | |
| Ana | Mouse | 15 | 80,00 | | |
| Carlos | Impressora | 4 | 900,00 | | |

Em `I2`, coloque:

**Taxa de comissão: 5%**

### Tarefas

1. Calcule o **Total da Venda**:
   `Quantidade × Preço Unitário`
2. Calcule a **Comissão**:
   `Total da Venda × Taxa de Comissão`
3. Utilize uma fórmula que possa ser **arrastada para todas as linhas**.
4. A referência à quantidade e ao preço deve ser **relativa**.
5. A referência à taxa de comissão deve ser **absoluta** (`$I$2`).
6. Formate os valores monetários como **R$**.

### Desafio

Acrescente uma coluna chamada **"Pagamento Total"**, calculando quanto a empresa terá de pagar ao vendedor considerando um salário mínimo de R$ R$ 1.621,00 mais o valor da comissão.

---

## Conceito trabalhado

- **Referência relativa:** `A1` — muda quando a fórmula é copiada para outra célula.
- **Referência absoluta:** `$A$1` — permanece apontando para a mesma célula quando a fórmula é copiada.

### Reflexão

Depois de concluir os exercícios, responda:

1. Qual é a diferença entre uma referência relativa e uma referência absoluta?
2. Por que a taxa de INSS deve utilizar uma referência absoluta?
3. Por que a quantidade e o preço unitário devem utilizar referências relativas?
4. O que aconteceria se a taxa de comissão fosse referenciada sem o uso de `$`?
