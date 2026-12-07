# Listagem Administrativa de Projetos

**Issue relacionada:** [#5 – Listagem de projetos para perfis administrativos com filtros](https://github.com/vilmar-classes-tads/Compila-Ai/issues/5)

## CT-05 – Restringir a visualização de projetos por campus

**ID:** CT-05

**Título:** Validação da restrição de visualização de projetos conforme o campus do gestor.

**Pré-condições:**
* O sistema deve estar acessível.
* O usuário deve estar autenticado como Gestor do Campus Recife.
* Devem existir projetos cadastrados em diferentes campi.
* Os projetos devem estar em etapas cuja visualização seja permitida ao gestor.

**Dados:**
* Perfil: Gestor
* Campus do usuário: Recife
* Projeto A: Campus Recife
* Projeto B: Campus Olinda
* Projeto C: Campus Jaboatão dos Guararapes

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O usuário acessa a listagem administrativa de projetos. | O sistema apresenta a listagem de projetos disponíveis para o perfil autenticado. |
| 2 | O usuário consulta os projetos sem aplicar filtros adicionais. | O sistema apresenta o Projeto A, pertencente ao Campus Recife. |
| 3 | O usuário verifica a presença dos projetos pertencentes aos demais campi. | O sistema não apresenta os projetos B e C, respeitando a restrição de acesso do gestor. |

---