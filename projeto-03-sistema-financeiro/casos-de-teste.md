
# Casos de Teste — Projeto 03: Sistema Financeiro

## CT001 — Cadastro de receita
**Objetivo:** Verificar se o sistema permite cadastrar uma receita.

**Pré-condição:** Sistema aberto.

**Passos:**
1. Acessar a opção de adicionar transação.
2. Selecionar o tipo Receita.
3. Informar uma descrição.
4. Informar um valor válido.
5. Salvar.

**Resultado esperado:** A receita deve ser cadastrada e aparecer na lista de transações. O saldo deve aumentar conforme o valor informado.

**Resultado obtido:** Pendente.

**Status:** Não executado.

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
