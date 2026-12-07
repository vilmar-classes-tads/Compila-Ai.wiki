# Gerenciamento de Membros e Planos de Trabalho

**Issue relacionada:** [#4 – Adicionar e remover membros](https://github.com/vilmar-classes-tads/Compila-Ai/issues/4)

## CT-04 – Validar o limite de planos de trabalho

**ID:** CT-04

**Título:** Validação do limite máximo de quatro planos de trabalho por projeto.

**Pré-condições:**
* O sistema deve estar acessível.
* O usuário deve estar autenticado como Coordenador.
* O projeto deve estar em situação de rascunho.
* O projeto deve possuir dois planos de trabalho cadastrados.
* Devem existir três bolsistas disponíveis para receber novos planos de trabalho.

**Dados:**
* Bolsista 3: Discente 3
* Plano de trabalho: plano_03.pdf
* Bolsista 4: Discente 4
* Plano de trabalho: plano_04.pdf
* Bolsista 5: Discente 5
* Plano de trabalho: plano_05.pdf
* Limite máximo permitido: 4 planos de trabalho

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O usuário acessa o gerenciamento de planos de trabalho do projeto. | O sistema apresenta os dois planos cadastrados. |
| 2 | O usuário adiciona o terceiro plano de trabalho. | O sistema permite o cadastro, totalizando três planos de trabalho. |
| 3 | O usuário adiciona o quarto plano de trabalho. | O sistema permite o cadastro, atingindo o limite máximo de quatro planos de trabalho. |
| 4 | O usuário tenta adicionar o quinto plano de trabalho. | O sistema impede o cadastro e informa que o limite máximo de planos foi atingido. |
| 5 | O usuário consulta novamente os planos cadastrados. | O sistema mantém os quatro planos de trabalho anteriormente cadastrados. |

---