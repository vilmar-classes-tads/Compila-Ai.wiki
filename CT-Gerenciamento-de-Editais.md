# Gerenciamento de Editais

**Issue relacionada:** [#2 – Gerenciamento de editais](https://github.com/vilmar-classes-tads/Compila-Ai/issues/2)

## CT-02 – Cadastro de edital com período de submissão inválido

**ID:** CT-02

**Título:** Tentativa de cadastro de edital com data de início da submissão posterior à data de encerramento.

**Pré-condições:**
* O sistema deve estar acessível.
* O usuário deve estar autenticado como Administrador.
* O usuário deve estar na tela de cadastro de editais.
* O número do edital não deve estar cadastrado no sistema.

**Dados:**
* Título: Edital de Extensão 2027
* Número: 001
* Ano: 2027
* Início da submissão: 16/02/2027
* Fim da submissão: 15/02/2027
* Início da avaliação: 20/02/2027
* Fim da avaliação: 28/02/2027

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O usuário preenche os dados obrigatórios do edital. | O sistema permite o preenchimento dos dados. |
| 2 | O usuário informa a data de início da submissão um dia após a data de encerramento. | O sistema identifica a inconsistência entre as datas durante a validação. |
| 3 | O usuário tenta concluir o cadastro. | O sistema impede o cadastro do edital e informa que o período de submissão é inválido. |

---