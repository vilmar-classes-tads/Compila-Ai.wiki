<div align="center">

<img width="100%" alt="Compila-Ai" src="https://capsule-render.vercel.app/api?type=rounded&color=0:172554,55:3730A3,100:0F766E&height=145&text=Compila-Ai&fontColor=FFFFFF&fontSize=50">

**Wiki de testes · Gestão de editais e projetos acadêmicos**

[Repositório](https://github.com/vilmar-classes-tads/Compila-Ai) · [Issues](https://github.com/vilmar-classes-tads/Compila-Ai/issues) · [Matriz de cobertura](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/Matriz-de-Cobertura) · [GitHub Actions](https://github.com/vilmar-classes-tads/Compila-Ai/actions)

</div>

## 🧭 Catálogo de testes

Escolha uma funcionalidade ou abra um cenário no índice expansível. Cada caso tem uma página própria. Quando a regra se repete, a tabela de dados indica o que mudar em cada execução.

| Funcionalidade | Issue | Casos |
| :--- | :---: | ---: |
| [Cadastro de usuários](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-Cadastro-de-Usuarios) | [#1](https://github.com/vilmar-classes-tads/Compila-Ai/issues/1) | 7 |
| [Gerenciamento de editais](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-Gerenciamento-de-Editais) | [#2](https://github.com/vilmar-classes-tads/Compila-Ai/issues/2) | 8 |
| [Submissão de projetos](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-Submissao-de-Projetos) | [#3](https://github.com/vilmar-classes-tads/Compila-Ai/issues/3) | 10 |
| [Membros e planos de trabalho](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-Gerenciamento-de-Membros) | [#4](https://github.com/vilmar-classes-tads/Compila-Ai/issues/4) | 6 |
| [Listagem administrativa](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-Listagem-de-Projetos) | [#5](https://github.com/vilmar-classes-tads/Compila-Ai/issues/5) | 9 |

**40 casos · 77 execuções previstas · 5 funcionalidades**

## 📚 Acesso direto

<details>
<summary><strong>Cadastro de usuários · 7 casos</strong></summary>

| Caso | Objetivo | Técnica |
| :--- | :--- | :--- |
| [CT-001](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-001) | Validar o tamanho mínimo da senha | PE e AVL |
| [CT-002](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-002) | Validar campos obrigatórios | PE |
| [CT-003](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-003) | Impedir CPF duplicado, inclusive sem máscara | PE |
| [CT-004](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-004) | Impedir e-mail duplicado com diferença de caixa | PE |
| [CT-005](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-005) | Persistir campos opcionais | Cadastro válido |
| [CT-006](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-006) | Atribuir perfis padrão | Permissões |
| [CT-007](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-007) | Verificar armazenamento da senha | Inspeção técnica |

</details>

<details>
<summary><strong>Gerenciamento de editais · 8 casos</strong></summary>

| Caso | Objetivo | Técnica |
| :--- | :--- | :--- |
| [CT-008](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-008) | Validar datas de submissão | PE e AVL |
| [CT-009](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-009) | Validar datas de avaliação | PE e AVL |
| [CT-010](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-010) | Validar preenchimento do edital | PE |
| [CT-011](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-011) | Validar o limite inferior do número do edital | PE e AVL |
| [CT-012](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-012) | Validar o limite inferior do ano no serviço | PE e AVL |
| [CT-013](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-013) | Atualizar edital preservando seu identificador | PE |
| [CT-014](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-014) | Preservar edital após tentativa de edição inválida | PE |
| [CT-015](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-015) | Listar editais administrativos | PE |

</details>

<details>
<summary><strong>Submissão de projetos · 10 casos</strong></summary>

| Caso | Objetivo | Técnica |
| :--- | :--- | :--- |
| [CT-016](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-016) | Validar seleção de ODS na submissão | PE e AVL |
| [CT-017](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-017) | Exigir dados básicos da proposta | PE |
| [CT-018](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-018) | Salvar rascunho sem aceite do termo | Transição de estado |
| [CT-019](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-019) | Bloquear submissão sem aceite do termo | Transição de estado |
| [CT-020](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-020) | Editar rascunho | Transição de estado |
| [CT-021](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-021) | Permitir edição durante a correção | Transição de estado |
| [CT-022](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-022) | Manter projeto submetido em modo de leitura | Transição de estado |
| [CT-023](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-023) | Submeter rascunho ou reenviar após correção | Transição de estado |
| [CT-024](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-024) | Impedir reenvio de projeto já submetido | Transição de estado |
| [CT-025](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-025) | Consultar projeto inexistente no serviço | PE |

</details>

<details>
<summary><strong>Membros e planos de trabalho · 6 casos</strong></summary>

| Caso | Objetivo | Técnica |
| :--- | :--- | :--- |
| [CT-026](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-026) | Incluir membro na equipe | PE |
| [CT-027](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-027) | Remover vínculo de participante | Fluxo válido |
| [CT-028](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-028) | Vincular o primeiro plano a um voluntário | PE |
| [CT-029](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-029) | Incluir o terceiro plano abaixo do limite | PE e AVL |
| [CT-030](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-030) | Aceitar o quarto plano no limite | PE e AVL |
| [CT-031](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-031) | Bloquear o quinto plano em equipe mista | PE e AVL |

</details>

<details>
<summary><strong>Listagem administrativa · 9 casos</strong></summary>

| Caso | Objetivo | Técnica |
| :--- | :--- | :--- |
| [CT-032](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-032) | Listar todos os projetos como Administrador Geral | PE |
| [CT-033](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-033) | Filtrar projetos por edital | PE |
| [CT-034](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-034) | Filtrar projetos por campus | PE |
| [CT-035](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-035) | Filtrar projetos por área | PE |
| [CT-036](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-036) | Filtrar projetos por status | PE |
| [CT-037](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-037) | Combinar filtros com e sem resultados | PE |
| [CT-038](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-038) | Restringir a consulta por campus e etapa | Permissões |
| [CT-039](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-039) | Baixar anexo de outro autor | Permissões |
| [CT-040](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/CT-040) | Baixar plano de outro autor | Permissões |

</details>

## Como executar

Escolha uma linha de dados, restaure as pré-condições e registre o resultado daquela execução. Só marque o caso como aprovado quando todas as linhas passarem.

**PE** agrupa entradas com comportamento equivalente. **AVL** verifica os limites e seus vizinhos. Por exemplo, a tentativa de incluir o 3º, o 4º e o 5º plano usa o mesmo procedimento com três resultados registrados separadamente.

Consulte a [matriz de cobertura](https://github.com/vilmar-classes-tads/Compila-Ai/wiki/Matriz-de-Cobertura) para acompanhar pendências e resultados.

---

**IFPE · Análise e Desenvolvimento de Sistemas · Gerência de Configuração e Testes**
