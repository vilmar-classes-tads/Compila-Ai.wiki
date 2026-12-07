# Cadastro de Usuários

**Issue relacionada:** [#1 – Cadastro de usuários](https://github.com/vilmar-classes-tads/Compila-Ai/issues/1)

## CT-01 – Cadastro de usuário com dados válidos

**ID:** CT-01

**Título:** Cadastro de usuário com senha no limite mínimo permitido.

**Pré-condições:**
* O sistema deve estar acessível.
* O usuário deve estar na tela de cadastro.
* O CPF e o e-mail informados não devem estar cadastrados no sistema.

**Dados:**
* Nome completo: João da Silva
* CPF: 529.982.247-25
* E-mail institucional: joao.silva@ifpe.edu.br
* Senha: Abc123
* Campus: Recife
* Área de formação: Ciência da Computação
* Titulação: Mestre

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O usuário preenche todos os campos obrigatórios. | O sistema permite o preenchimento dos dados. |
| 2 | O usuário informa uma senha com exatamente 6 caracteres. | O sistema aceita a senha por atender ao tamanho mínimo permitido. |
| 3 | O usuário clica no botão de cadastro. | O sistema realiza o cadastro, apresenta uma mensagem de sucesso e redireciona o usuário para a tela de login. |

---