<h1 align="center">💰 Costs</h1>

<p align="center">
  Gerenciador de projetos e orçamentos feito em React: crie projetos, defina um orçamento e controle o custo de cada serviço adicionado.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white" alt="React 18" />
  <img src="https://img.shields.io/badge/React_Router-6-CA4245?logo=reactrouter&logoColor=white" alt="React Router 6" />
  <img src="https://img.shields.io/badge/JSON_Server-API_fake-000000?logo=json&logoColor=white" alt="JSON Server" />
  <img src="https://img.shields.io/badge/CSS_Modules-estilos_isolados-1572B6?logo=css3&logoColor=white" alt="CSS Modules" />
</p>

---

## 📌 Sobre o projeto

O **Costs** é uma aplicação de controle de custos de projetos. Cada projeto tem um **nome**, uma **categoria** e um **orçamento total**. Dentro dele você cadastra os **serviços** contratados, e a aplicação soma o custo de cada um e **impede que o total ultrapasse o orçamento**.

Construí o projeto para praticar os fundamentos do React: componentização, estado, rotas, formulários controlados e consumo de API REST.

## ✨ Funcionalidades

- **CRUD de projetos**: criar, listar, editar e excluir
- **Categorias** carregadas da API (Infra, Desenvolvimento, Design, Planejamento)
- **Serviços por projeto**: adicionar e remover serviços com nome, custo e descrição
- **Validação de orçamento**:
  - um serviço que faria o custo passar do orçamento é bloqueado
  - o orçamento não pode ser editado para um valor menor que o custo já utilizado
- **Recálculo automático** do custo do projeto ao adicionar ou remover serviços
- **Mensagens de feedback** (sucesso/erro) que somem sozinhas
- **Loader** enquanto os dados são carregados
- Navegação entre páginas com **React Router**: Home, Projetos, Novo Projeto, Detalhe do Projeto, Sobre e Contato

## 🛠️ Tecnologias

| Tecnologia | Uso |
|---|---|
| [React 18](https://react.dev/) | Interface e componentes (hooks `useState`, `useEffect`) |
| [React Router DOM 6](https://reactrouter.com/) | Rotas, parâmetros (`useParams`), navegação com estado (`useNavigate` / `useLocation`) |
| [JSON Server](https://github.com/typicode/json-server) | API REST fake a partir do arquivo `db.json` |
| [React Icons](https://react-icons.github.io/react-icons/) | Ícones dos cards e do rodapé |
| [uuid](https://github.com/uuidjs/uuid) | Geração de IDs para os serviços |
| CSS Modules | Estilo isolado por componente |

## 🗂️ Estrutura

```
src/
├── components/
│   ├── form/        # Input, Select e Submit reutilizáveis
│   ├── layout/      # Navbar, Footer, Container, Message, Loader, LinkButton
│   ├── pages/       # Home, Projects, Project, NewProject, About, Contact
│   ├── projects/    # ProjectForm e ProjectCard
│   └── service/     # ServiceForm e ServiceCard
├── img/
├── App.js           # Definição das rotas
└── index.js
db.json              # "Banco de dados" usado pelo JSON Server
```

## 🚀 Como rodar

**Pré-requisito:** Node.js 16+.

```bash
# 1. Clone o repositório
git clone https://github.com/DiegoReso/Costs-React.git
cd Costs-React

# 2. Instale as dependências
npm install

# 3. Suba a API fake (porta 5000)
npm run backend

# 4. Em outro terminal, rode o front-end (porta 3000)
npm start
```

Acesse **http://localhost:3000**.

> A API precisa estar rodando em `http://localhost:5000`: o front consome as rotas `/projects` e `/categories`.

## 🔌 Endpoints (JSON Server)

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/categories` | Lista as categorias |
| `GET` | `/projects` | Lista os projetos |
| `GET` | `/projects/:id` | Detalhes de um projeto |
| `POST` | `/projects` | Cria um projeto |
| `PATCH` | `/projects/:id` | Atualiza projeto / serviços / custo |
| `DELETE` | `/projects/:id` | Remove um projeto |

## 📚 O que pratiquei

- Componentização e reaproveitamento (componentes de formulário genéricos)
- Comunicação entre componentes via **props** e **funções de callback**
- Formulários controlados e reaproveitamento do mesmo form para **criar e editar**
- Rotas dinâmicas e envio de **mensagens entre páginas** pelo `state` da navegação
- Consumo de API com `fetch` (GET, POST, PATCH, DELETE)
- Regras de negócio no front (validação de orçamento × custo)

## 👨‍💻 Autor

Feito por **Diego Reis**: [GitHub](https://github.com/DiegoReso)
