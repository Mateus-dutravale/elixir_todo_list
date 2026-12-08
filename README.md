# Todo List — Elixir + Phoenix LiveView

> 🎥 **Vídeo de Apresentação:** [Assista à demonstração completa da dupla aqui]([http://google.com](https://drive.google.com/file/d/1VYCh0W0rac817MZexNQtzTXPjrImMM40/view?usp=sharing))

**Integrantes da Dupla:**
- Emerson Paulo Pinheiro Muniz
- Mateus Dutra Vale

**Tutorial Original:** [Como Criar um App "Todo List" com Elixir e LiveView do Zero](https://lambdageo-edu.github.io/lambdageo-tutorials/elixir/)

---

## Descrição

Aplicação web de lista de tarefas (**Todo List**) desenvolvida de forma incremental em dupla para explorar o paradigma funcional reativo com estado no servidor utilizando o ecossistema **Elixir** e **Phoenix LiveView**:

- **Linguagem & VM:** Elixir rodando sobre a BEAM (Erlang/OTP), garantindo concorrência leve e tolerância a falhas.
- **Framework Web:** Phoenix 1.8 + Phoenix LiveView — toda a lógica de estado e renderização ocorre no servidor, atualizando o DOM em tempo real via WebSockets sem necessidade de escrever JavaScript manual.
- **Persistência de Dados:** Ecto + SQLite (`ecto_sqlite3`), utilizando schemas, migrations e validação declarativa com `Ecto.Changeset`.
- **Interface & Estilização:** Tailwind CSS v4 + DaisyUI para componentes reativos, feedbacks visuais (`flash`) e tema consistente.

### Funcionalidades Implementadas
- Criação de tarefas com validação de campo obrigatório via `Changeset` e `to_form/2`.
- Listagem reativa em tempo real diretamente do banco SQLite.
- Marcação e desmarcação de tarefas concluídas (`toggle_complete`) com atualização visual imediata.
- Exclusão permanente de tarefas (`delete`).
- Persistência garantida mesmo após recarregar a página ou reiniciar o servidor web.

---

## Pré-requisitos

Certifique-se de ter instalado em sua máquina:
- **Erlang/OTP:** versão 26 ou superior
- **Elixir:** versão 1.17 ou superior
- **Git**

*(Nota: A partir do Phoenix 1.6+, não é necessário instalar o Node.js separadamente, pois os assets de Tailwind e esbuild são gerenciados diretamente pelo Mix).*

---

## Instruções de Execução Local

Siga os passos abaixo no terminal para clonar e rodar o projeto:

```bash
# 1. Clone o repositório
git clone [https://github.com/Mateus-dutravale/elixir_todo_list.git](https://github.com/Mateus-dutravale/elixir_todo_list.git)
cd elixir_todo_list

# 2. Instale as dependências do Elixir e configure os assets
mix deps.get
mix assets.setup

# 3. Crie o banco de dados SQLite local e execute as migrations
mix ecto.setup
# (Alternativamente, você pode rodar: mix ecto.create && mix ecto.migrate)

# 4. Inicie o servidor web Phoenix
mix phx.server
```
Após iniciar o servidor, abra o navegador e acesse: http://localhost:4000


## Estrutura Principal do Projeto

```text
elixir_todo_list/
├── config/
│   ├── config.exs                # Configurações gerais da aplicação e do Ecto
│   ├── dev.exs                   # Configuração do banco SQLite e servidor em desenvolvimento
│   └── runtime.exs               # Configurações carregadas em tempo de execução
├── lib/
│   ├── elixir_todo_list/
│   │   ├── application.ex        # Árvore de supervisão OTP (Supervisor) da aplicação
│   │   ├── repo.ex               # Repositório Ecto responsável pela conexão com o SQLite
│   │   └── task.ex               # Schema Ecto `Task` e validações via `changeset/2`
│   └── elixir_todo_list_web/
│       ├── components/
│       │   ├── core_components.ex        # Componentes reutilizáveis de UI (<.form>, <.input>, <.button>)
│       │   └── layouts/
│       │       └── root.html.heex        # Layout HTML base com tema claro do DaisyUI (`data-theme="light"`)
│       ├── live/
│       │   └── todo_live.ex              # Módulo LiveView principal (mount, eventos CRUD e renderização HEEx)
│       ├── endpoint.ex                   # Ponto de entrada HTTP/WebSockets do Phoenix
│       └── router.ex                     # Definição da rota raiz (`/`) apontando para `TodoLive`
├── priv/
│   └── repo/
│       └── migrations/
│           └── *_create_tasks_table.exs  # Migration responsável por criar a tabela `tasks` no SQLite
├── assets/
│   ├── css/
│   │   └── app.css                       # Configuração do Tailwind CSS v4 e temas do DaisyUI
│   └── js/
│       └── app.js                        # Cliente JavaScript padrão do Phoenix LiveView (LiveSocket)
└── mix.exs                               # Definição do projeto, dependências (Phoenix, LiveView, Ecto, SQLite) e aliases
```

| Arquivo / Diretório | Responsabilidade |
| :--- | :--- |
| `lib/elixir_todo_list_web/live/todo_live.ex` | Módulo LiveView principal (`mount`, `handle_event` para criar/concluir/excluir e `render` em HEEx) |
| `lib/elixir_todo_list/task.ex` | Schema Ecto `Task` (`title`, `completed`) e regras de validação no `changeset/2` |
| `lib/elixir_todo_list/repo.ex` | Repositório Ecto responsável pela comunicação com o banco de dados SQLite |
| `priv/repo/migrations/` | Migrations estruturais da tabela `tasks` no banco de dados |
| `lib/elixir_todo_list_web/router.ex` | Definição da rota raiz (`/`) apontando diretamente para o `TodoLive` |
| `lib/elixir_todo_list_web/components/layouts/root.html.heex` | Layout base configurado com o tema claro do DaisyUI (`data-theme="light"`) |
| `mix.exs` | Gerenciamento de dependências e scripts de automação (`mix setup`, `mix ecto.setup`) |
