# Documento de Requisitos
## Caderneta Digital do Coordenador de Turno

### 1. Identificação do Projecto

- Instituição: ISPTEC
- Curso: Engenharia Informática
- Unidade Curricular: Engenharia de Software I
- Ano Académico: 2026/2027
- Projecto: Caderneta Digital do Coordenador de Turno
- Metodologia de desenvolvimento: Scrum

### 2. Objectivo do Sistema

A Caderneta Digital do Coordenador de Turno tem como objectivo
facilitar a gestão e o acompanhamento das actividades escolares,
permitindo centralizar informações sobre alunos, turmas,
ocorrências disciplinares e medidas aplicadas.

O sistema pretende melhorar a organização, o acesso e a consulta
das informações, permitindo ao coordenador de turno acompanhar
o histórico individual dos alunos de forma simples e eficiente.

### 3. Actores e Perfis de Utilizadores

O sistema terá os seguintes actores:

**3.1. Coordenador de Turno**

É o principal utilizador do sistema e será responsável por:
- Consultar informações dos alunos e das turmas.
- Registar e consultar ocorrências disciplinares.
- Associar um ou vários alunos a uma ocorrência.
- Registar medidas aplicadas.
- Consultar o histórico individual dos alunos.

**3.2. Administrador do Sistema**

Será responsável pela administração dos acessos à aplicação, podendo:
- Criar e gerir contas de utilizadores.
- Definir e actualizar os perfis de acesso.
- Gerir as permissões dos utilizadores.
- Administrar o sistema.

O acesso às funcionalidades deverá ser controlado através de autenticação por palavra-passe e permissões associadas ao perfil de cada utilizador.

### 4. Requisitos Funcionais

Os requisitos funcionais descrevem as funcionalidades que o sistema deverá disponibilizar aos seus utilizadores.

| Código | Requisito |
|---|---|
| RF01 | O sistema deve permitir a autenticação dos utilizadores através de palavra-passe. |
| RF02 | O sistema deve permitir o acesso às funcionalidades de acordo com o perfil e as permissões de cada utilizador. |
| RF03 | O sistema deve permitir registar, consultar, actualizar e gerir informações dos alunos. |
| RF04 | O sistema deve permitir criar, consultar e actualizar turmas. |
| RF05 | O sistema deve permitir associar alunos às respectivas turmas. |
| RF06 | O sistema deve permitir registar ocorrências disciplinares, incluindo a data e a descrição dos acontecimentos. |
| RF07 | O sistema deve permitir associar vários alunos a uma mesma ocorrência disciplinar. |
| RF08 | O sistema deve permitir registar as medidas aplicadas na sequência de uma ocorrência disciplinar. |
| RF09 | O sistema deve permitir consultar o histórico individual de cada aluno, incluindo ocorrências e medidas aplicadas. |
| RF10 | O sistema deve permitir consultar os dados registados de forma organizada. |

### 5. Requisitos Não Funcionais

Os requisitos não funcionais definem as condições de qualidade e funcionamento que o sistema deverá cumprir.

| Código | Requisito |
|---|---|
| RNF01 | O sistema deve proteger o acesso através de autenticação por palavra-passe. |
| RNF02 | As palavras-passe dos utilizadores devem ser armazenadas de forma segura, utilizando mecanismos de hash. |
| RNF03 | O sistema deve garantir que cada utilizador aceda apenas às funcionalidades autorizadas pelo seu perfil. |
| RNF04 | A interface deve ser simples, intuitiva e fácil de utilizar. |
| RNF05 | A aplicação deve adaptar-se a diferentes tamanhos de ecrã, incluindo computadores, tablets e telemóveis. |
| RNF06 | O sistema deve manter a integridade e a consistência dos dados armazenados. |
| RNF07 | A aplicação deve apresentar as informações de forma organizada e compreensível. |
| RNF08 | O sistema deve utilizar dados fictícios durante os testes e demonstrações. |
| RNF09 | A interface deve respeitar princípios de acessibilidade. |

### 6. Histórias de Utilizador

**HU01 — Autenticação**
Como utilizador, quero iniciar sessão através de uma palavra-passe, para aceder ao sistema de forma segura.

**HU02 — Gestão de alunos**
Como coordenador de turno, quero registar e consultar informações dos alunos, para manter os seus dados organizados.

**HU03 — Gestão de turmas**
Como coordenador de turno, quero criar e gerir turmas e associar alunos, para organizar a informação escolar.

**HU04 — Registo de ocorrências**
Como coordenador de turno, quero registar ocorrências disciplinares e associar vários alunos, para documentar os acontecimentos.

**HU05 — Registo de medidas**
Como coordenador de turno, quero registar as medidas aplicadas aos alunos, para acompanhar as decisões tomadas.

**HU06 — Consulta do histórico**
Como coordenador de turno, quero consultar o histórico individual dos alunos, para acompanhar as ocorrências e medidas aplicadas.

### 7. Critérios de Aceitação

| História | Critério de aceitação |
|---|---|
| HU01 | O utilizador deve conseguir iniciar sessão com credenciais válidas. Credenciais inválidas devem ser rejeitadas. |
| HU02 | O coordenador deve conseguir registar, consultar e actualizar os dados de um aluno. |
| HU03 | O coordenador deve conseguir criar turmas e associar alunos às respectivas turmas. |
| HU04 | O coordenador deve conseguir registar uma ocorrência com data e descrição, associando um ou vários alunos. |
| HU05 | O coordenador deve conseguir registar uma medida e associá-la à ocorrência correspondente. |
| HU06 | O coordenador deve conseguir consultar as ocorrências e medidas associadas a um aluno, organizadas por data. |
