
# Casos de Teste — Projeto 03: Sistema Financeiro

## CT001 — Cadastro de receita

**Objetivo:** Verificar se o sistema permite cadastrar uma receita.

**Pré-condição:** Sistema aberto.

**Dados utilizados:**
- Tipo: Entrata
- Valor: €100
- Descrição: Salário - teste CT001
- Categoria: Stipendio

**Passos executados:**
1. Acessar a opção de adicionar transação.
2. Selecionar Entrata.
3. Informar a descrição.
4. Informar o valor de €100.
5. Selecionar a categoria Stipendio.
6. Informar a data.
7. Salvar.

**Resultado esperado:** A receita deve ser cadastrada, aparecer na lista e aumentar o saldo em €100.

**Resultado obtido:** Receita cadastrada com sucesso. O lançamento apareceu na lista e os valores de receitas e saldo foram atualizados corretamente.

**Status:** APROVADO.

**Evidências:**
- [Tela inicial](evidencias/tela-inicial.png)
- [Receita na lista](evidencias/CT001-lista-receita.png)
- [Home atualizado](evidencias/CT001-home-atualizado.png)

---

## CT002 — Cadastro de despesa
**Objetivo:** Verificar se o sistema permite cadastrar uma despesa.

**Passos:**
1. Acessar a opção de adicionar transação.
2. Selecionar o tipo Despesa.
3. Informar uma descrição.
4. Informar um valor válido.
5. Salvar.

**Resultado esperado:** A despesa deve aparecer na lista de transações e reduzir o saldo.

**Resultado obtido:** Pendente.

**Status:** Não executado.

---

## CT003 — Cálculo do saldo
**Objetivo:** Verificar se o saldo é calculado corretamente após receitas e despesas.

**Pré-condição:** Existir pelo menos uma receita e uma despesa cadastradas.

**Passos:**
1. Registrar o saldo apresentado antes das operações.
2. Somar as receitas.
3. Subtrair as despesas.
4. Comparar o resultado com o saldo exibido pelo sistema.

**Resultado esperado:** O saldo deve corresponder ao saldo inicial mais as receitas menos as despesas.

**Resultado obtido:** Pendente.

**Status:** Não executado.

---

## CT004 — Cadastro de receita com valor inválido
**Objetivo:** Verificar se o sistema impede o cadastro de uma receita com valor inválido.

**Passos:**
1. Abrir o formulário de transação.
2. Selecionar Receita.
3. Informar uma descrição.
4. Inserir um valor inválido, se o campo permitir.
5. Tentar salvar.

**Resultado esperado:** O sistema deve impedir o registro de valores inválidos e apresentar uma validação adequada.

**Resultado obtido:** Pendente.

**Status:** Não executado.

---

## CT005 — Edição de lançamento
**Objetivo:** Verificar se é possível editar uma transação cadastrada.

**Passos:**
1. Selecionar uma transação existente.
2. Acessar a opção de edição.
3. Alterar a descrição ou o valor.
4. Salvar.

**Resultado esperado:** O sistema deve atualizar a transação e refletir corretamente a alteração no saldo.

**Resultado obtido:** Pendente.

**Status:** Não executado.

---

## CT006 — Exclusão de lançamento
**Objetivo:** Verificar se é possível excluir uma transação.

**Passos:**
1. Selecionar uma transação existente.
2. Acionar a opção de exclusão.
3. Confirmar a operação, se solicitado.

**Resultado esperado:** A transação deve ser removida da lista e o saldo deve ser recalculado corretamente.

**Resultado obtido:** Pendente.

**Status:** Não executado.

---

## CT007 — Cadastro sem descrição
**Objetivo:** Verificar se o sistema valida a ausência de descrição.

**Passos:**
1. Abrir o formulário de transação.
2. Selecionar Receita.
3. Deixar a descrição vazia.
4. Informar um valor válido.
5. Tentar salvar.

**Resultado esperado:** O sistema deve impedir o cadastro sem descrição ou apresentar uma validação adequada.

**Resultado obtido:** Pendente.

**Status:** Não executado.
