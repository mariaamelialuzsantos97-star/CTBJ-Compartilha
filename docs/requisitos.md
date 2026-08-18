# 📋 Documento de Requisitos — CTBJ Compartilha

> Documento de requisitos da plataforma **CTBJ Compartilha**, desenvolvida para facilitar o compartilhamento e o acesso a materiais de estudo entre alunos e professores do Colégio Técnico de Bom Jesus (CTBJ).

---

## 1. Introdução

### 1.1 Objetivo

O objetivo deste documento é apresentar os requisitos necessários para o desenvolvimento do **CTBJ Compartilha**, definindo as principais funcionalidades e características que a plataforma deverá possuir.

### 1.2 Público-alvo

A plataforma será destinada principalmente a:

- **Alunos do CTBJ**;
- **Professores do CTBJ**.

---

## 2. Descrição da solução

O **CTBJ Compartilha** será uma plataforma para centralizar e facilitar o compartilhamento de materiais de estudo.

Os usuários poderão encontrar conteúdos organizados por **disciplina, assunto e tipo de material**, além de realizar buscas e compartilhar materiais.

Os professores também poderão disponibilizar conteúdos para auxiliar os alunos em seus estudos.

---

## 3. Tipos de usuários

| Usuário | Descrição |
|---|---|
| **Aluno** | Poderá pesquisar, acessar, compartilhar e avaliar materiais. |
| **Professor** | Poderá disponibilizar e organizar conteúdos para os alunos. |

---

## 4. Requisitos Funcionais

> Os requisitos funcionais descrevem as funcionalidades que o sistema deverá oferecer aos usuários.

### RF01 — Cadastro de usuário

**Descrição:** O sistema deverá permitir que novos usuários realizem seu cadastro.

**Atores:** Aluno e Professor.

### RF02 — Login

**Descrição:** O sistema deverá permitir que usuários cadastrados realizem login para acessar a plataforma.

**Atores:** Aluno e Professor.

### RF03 — Compartilhamento de materiais

**Descrição:** O sistema deverá permitir que os usuários compartilhem materiais de estudo.

**Exemplos:**

- Apostilas;
- Resumos;
- Listas de exercícios;
- Outros materiais de apoio.

**Atores:** Aluno e Professor.

### RF04 — Organização por disciplina

**Descrição:** O sistema deverá permitir que os materiais sejam organizados de acordo com suas respectivas disciplinas.

**Atores:** Aluno e Professor.

### RF05 — Busca por assunto

**Descrição:** O sistema deverá permitir que o usuário pesquise materiais utilizando assuntos ou palavras-chave.

**Atores:** Aluno e Professor.

### RF06 — Acesso aos materiais

**Descrição:** O sistema deverá permitir que os usuários visualizem e acessem os materiais disponíveis na plataforma.

**Atores:** Aluno e Professor.

### RF07 — Avaliação dos materiais

**Descrição:** O sistema deverá permitir que os usuários avaliem os materiais compartilhados.

**Objetivo:** Auxiliar outros estudantes na identificação de materiais considerados úteis.

**Ator:** Aluno.

### RF08 — Área para professores

**Descrição:** O sistema deverá disponibilizar uma área específica para que professores possam compartilhar conteúdos com os estudantes.

**Ator:** Professor.

### RF09 — Diferenciação de usuários

**Descrição:** O sistema deverá identificar os diferentes tipos de usuários e disponibilizar as funcionalidades correspondentes a cada perfil.

**Tipos de usuário:**

1. Aluno;
2. Professor.

---

## 5. Requisitos Não Funcionais

> Os requisitos não funcionais definem características de qualidade e funcionamento que a plataforma deverá apresentar.

| Código | Requisito | Descrição |
|---|---|---|
| **RNF01** | Usabilidade | A plataforma deverá possuir uma interface simples e fácil de utilizar. |
| **RNF02** | Segurança | Os dados de acesso dos usuários deverão ser protegidos. |
| **RNF03** | Desempenho | As buscas deverão apresentar os resultados de forma rápida. |
| **RNF04** | Organização | Os materiais deverão ser apresentados de maneira organizada. |
| **RNF05** | Disponibilidade | Os materiais disponibilizados deverão estar acessíveis aos usuários autorizados. |

---

## 6. Materiais disponíveis

A plataforma deverá permitir o compartilhamento de diferentes tipos de materiais, como:

- **Apostilas**;
- **Resumos**;
- **Listas de exercícios**;
- **Outros materiais de apoio aos estudos**.

---

## 7. Organização dos conteúdos

Os materiais poderão ser organizados utilizando diferentes categorias:

| Categoria | Exemplos |
|---|---|
| **Disciplina** | Matemática, Português, Informática |
| **Assunto** | Funções, Gramática, Programação |
| **Tipo de material** | Apostila, Resumo, Lista de exercícios |

Essa organização deverá facilitar a localização dos conteúdos pelos usuários.

---

## 8. Fluxo básico do sistema

O funcionamento básico da plataforma seguirá o seguinte fluxo:

1. O usuário acessa a plataforma;
2. Realiza o **cadastro** ou **login**;
3. Escolhe uma disciplina ou realiza uma **busca**;
4. Visualiza os materiais disponíveis;
5. Acessa o material desejado;
6. O aluno ou professor poderá compartilhar um novo material;
7. Os materiais poderão receber avaliações.

---

## 9. Regras gerais

- O usuário deverá possuir uma conta para utilizar as funcionalidades que exigem autenticação.
- Os materiais deverão estar relacionados ao contexto educacional.
- Os conteúdos deverão ser organizados de acordo com as categorias disponíveis.
- Cada usuário deverá possuir um perfil correspondente ao seu tipo de acesso.
- As funcionalidades disponíveis poderão variar de acordo com o tipo de usuário.

---

## 10. Relação entre solução e requisitos

| Funcionalidade da solução | Requisito relacionado |
|---|---|
| Cadastro e login | RF01 e RF02 |
| Compartilhamento de materiais | RF03 |
| Organização por disciplina | RF04 |
| Busca por assunto | RF05 |
| Acesso aos materiais | RF06 |
| Avaliação | RF07 |
| Área para professores | RF08 |
| Diferentes tipos de usuários | RF09 |

---

## 11. Considerações finais

O **CTBJ Compartilha** tem como proposta facilitar o acesso e o compartilhamento de materiais de estudo dentro da comunidade escolar do CTBJ.

Os requisitos apresentados neste documento servirão como base para as próximas etapas de desenvolvimento do projeto, orientando a construção das funcionalidades da plataforma.
