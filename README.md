Markdown
# Todo List Front-end — Interface Web

![Status do Projeto](https://img.shields.io/badge/Status-Em_Desenvolvimento-yellow)
![React](https://img.shields.io/badge/React-18%2B-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-5%2B-646CFF?logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=black)
![Instituição](https://img.shields.io/badge/SENAC%20Minas-UC03-orange)

---

## 1. Sumário

1. [Visão Geral do Projeto](#2-visão-geral-do-projeto)
2. [Objetivos Acadêmicos (UC03)](#3-objetivos-acadêmicos-uc03)
3. [Arquitetura e Fluxo de Dados](#4-arquitetura-e-fluxo-de-dados)
4. [Tecnologias Utilizadas](#5-tecnologias-utilizadas)
5. [Estrutura de Diretórios](#6-estrutura-de-diretórios)
6. [Guia de Instalação e Execução Passo a Passo](#7-guia-de-instalação-e-execução-passo-a-passo)
7. [Variáveis de Ambiente (.env)](#8-variáveis-de-ambiente-env)
8. [Camada de Serviços e Integração com Back-end](#9-camada-de-serviços-e-integração-com-back-end)
9. [Gerenciamento de Estado e Rotas](#10-gerenciamento-de-estado-e-rotas)
10. [Scripts Disponíveis](#11-scripts-disponíveis)
11. [Boas Práticas de Versionamento (Git)](#12-boas-práticas-de-versionamento-git)
12. [Roadmap de Evolução](#13-roadmap-de-evolução)
13. [Observações Importantes e Autoria](#14-observações-importantes-e-autoria)

---

## 2. Visão Geral do Projeto

O **Todo List Front-end** é a interface web de gerenciamento de tarefas e usuários desenvolvida em **React** com **Vite**. A aplicação foi projetada para oferecer uma experiência fluida, responsiva e intuitiva ao usuário, permitindo a criação, visualização e organização de tarefas, bem como a integração direta com a API RESTful do **Todo List Backend**.

O sistema conta com uma arquitetura desacoplada que separa a interface visual (componentes e páginas) da lógica de comunicação de dados (camada de serviços), suportando tanto o armazenamento local simulado (`mockStorage`) durante o desenvolvimento quanto requisições HTTP reais para o servidor back-end.

---

## 3. Objetivos Acadêmicos (UC03)

Desenvolvido como parte prática da **Unidade Curricular 03 (UC03)** no **SENAC Minas**, este projeto consolida os fundamentos modernos do desenvolvimento front-end:

- **Componentização e Reuso:** Construção de interfaces modulares utilizando componentes funcionais do React.
- **Gerenciamento de Estado Global:** Compartilhamento de dados de autenticação e tarefas entre páginas por meio da **Context API**.
- **Consumo de APIs REST:** Comunicação assíncrona com o servidor back-end utilizando cliente HTTP centralizado (`httpClient.js`).
- **Roteamento Client-Side:** Navegação dinâmica entre páginas sem recarregamento completo do navegador.
- **Padronização de Código:** Uso de linter (`ESLint`) e bundler moderno (`Vite`) para garantir qualidade e performance.

---

## 4. Arquitetura e Fluxo de Dados

A aplicação organiza o fluxo de informações em camadas bem definidas:

```text
+-----------------------------------------------------------------------+
|                       INTERFACE DO USUÁRIO (UI)                       |
|                  Páginas (Pages) e Componentes (Components)           |
+-----------------------------------------------------------------------+
                                   |
                                   | Interações e Eventos
                                   v
+-----------------------------------------------------------------------+
|                   ESTADO GLOBAL (Context API)                         |
|           Gerencia sessão do usuário e estado das tarefas             |
+-----------------------------------------------------------------------+
                                   |
                                   | Chamadas Assíncronas
                                   v
+-----------------------------------------------------------------------+
|                     CAMADA DE SERVIÇOS (Services)                     |
|             taskService.js    |    usuarioService.js                  |
+-----------------------------------------------------------------------+
                        |                             |
          Modo Integrado (API)                Modo Local (Mock)
                        v                             v
+----------------------------------+  +---------------------------------+
|      httpClient.js (Fetch/Axios) |  |         mockStorage.js          |
|   Comunicação com FastAPI Back   |  |   Persistência via LocalStorage |
+----------------------------------+  +---------------------------------+
5. Tecnologias Utilizadas
A tabela abaixo detalha as principais ferramentas e bibliotecas empregadas no projeto:

Tecnologia / Ferramenta	Finalidade no Projeto
React	Biblioteca principal para construção da interface de usuário baseada em componentes reativos.
Vite	Ferramenta de build e servidor de desenvolvimento ultrarrápido com Hot Module Replacement (HMR).
JavaScript (ES6+)	Linguagem de programação utilizada na lógica dos componentes, contextos e serviços.
CSS3	Estilização modular e responsiva das páginas e componentes da aplicação.
ESLint	Ferramenta de análise estática para identificar problemas e manter o padrão de escrita do código.
Node.js / npm	Ambiente de execução e gerenciador de pacotes responsável pelas dependências do projeto.
6. Estrutura de Diretórios
A organização de pastas e arquivos do projeto segue a estrutura abaixo:

Plaintext
todo-list-front-end/
│
├── public/                     # Arquivos estáticos públicos
├── src/                        # Código-fonte principal da aplicação
│   ├── assets/                 # Imagens, ícones e recursos visuais
│   ├── components/             # Componentes reutilizáveis da interface
│   ├── context/                # Provedores de estado global (Context API)
│   ├── pages/                  # Páginas principais (ex: TasksPage, AboutPage)
│   ├── routes/                 # Configuração de rotas e navegação da aplicação
│   ├── services/               # Camada de comunicação com API e armazenamento
│   │   ├── httpClient.js       # Cliente HTTP base para requisições ao back-end
│   │   ├── mockStorage.js      # Simulação de persistência local no navegador
│   │   ├── taskService.js      # Operações CRUD referentes às tarefas
│   │   └── usuarioService.js   # Operações referentes ao cadastro e dados de usuários
│   ├── styles/                 # Folhas de estilo globais e temas
│   ├── utils/                  # Funções utilitárias e helpers
│   ├── App.jsx                 # Componente raiz da aplicação
│   ├── index.css               # Estilos base da aplicação
│   └── main.jsx                # Ponto de entrada que renderiza o React no DOM
│
├── .env.example                # Modelo de arquivo de variáveis de ambiente
├── .gitignore                  # Lista de arquivos ignorados pelo Git (node_modules, .env)
├── eslint.config.js            # Configurações de regras do ESLint
├── index.html                  # Template HTML principal carregado pelo Vite
├── package.json                # Metadados, scripts e lista de dependências do projeto
├── vite.config.js              # Configurações do bundler Vite
└── README.md                   # Documentação técnica do projeto
7. Guia de Instalação e Execução Passo a Passo
Siga as instruções abaixo para executar o projeto em sua máquina local.

7.1. Pré-requisitos
Certifique-se de ter o Node.js (versão 18 ou superior) e o npm instalados em seu computador.

7.2. Clonar o Repositório
PowerShell
git clone <URL_DO_REPOSITORIO_FRONTEND>
cd todo-list-front-end
7.3. Instalar as Dependências
Na raiz do projeto, execute o comando abaixo para instalar todos os pacotes listados no package.json:

PowerShell
npm install
7.4. Configurar as Variáveis de Ambiente
Crie o arquivo .env a partir do modelo .env.example (no PowerShell do Windows):

PowerShell
Copy-Item .env.example .env
7.5. Iniciar o Servidor de Desenvolvimento
Execute o servidor local do Vite:

PowerShell
npm run dev
O terminal exibirá o endereço local da aplicação (geralmente http://localhost:5173). Abra esse link no navegador para visualizar o sistema.

8. Variáveis de Ambiente (.env)
O arquivo .env permite configurar o endereço da API back-end sem alterar o código-fonte. No Vite, todas as variáveis expostas ao navegador devem iniciar com o prefixo VITE_:

Snippet de código
# URL base da API Back-end (FastAPI)
VITE_API_URL=[http://127.0.0.1:8000](http://127.0.0.1:8000)
9. Camada de Serviços e Integração com Back-end
Toda a comunicação externa fica isolada dentro da pasta src/services/:

httpClient.js: Centraliza as chamadas HTTP (GET, POST, PUT, DELETE), configurando cabeçalhos padrão (Content-Type: application/json), URL base da API e tratamento uniforme de erros de rede.

usuarioService.js: Gerencia o envio de dados cadastrais para o endpoint POST /usuarios do back-end.

taskService.js: Responsável pelas operações de listagem, criação, atualização e exclusão de tarefas.

mockStorage.js: Permite testar e utilizar a interface de forma independente utilizando o localStorage do navegador enquanto endpoints específicos do back-end estão em desenvolvimento.

10. Gerenciamento de Estado e Rotas
Rotas (src/routes/): Controlam a navegação entre as telas da aplicação (como a página principal de tarefas TasksPage e a página institucional AboutPage), garantindo transições instantâneas.

Contextos (src/context/): Encapsulam estados compartilhados entre múltiplos componentes, evitando o repasse excessivo de propriedades (prop drilling) e mantendo a interface sincronizada após qualquer alteração nas tarefas ou no perfil do usuário.

11. Scripts Disponíveis
No arquivo package.json, estão configurados os seguintes comandos principais:

Comando	Descrição
npm run dev	Inicia o servidor de desenvolvimento local com atualização automática em tempo real.
npm run build	Compila e otimiza a aplicação para produção na pasta dist/.
npm run preview	Inicia um servidor local para testar a versão final gerada pelo comando de build.
npm run lint	Executa o ESLint para verificar a qualidade e padronização do código JavaScript/JSX.
12. Boas Práticas de Versionamento (Git)
Para manter o repositório organizado ao realizar novas alterações:

PowerShell
# 1. Verificar o estado dos arquivos modificados
git status

# 2. Adicionar alterações para commit
git add .

# 3. Registrar commit descritivo
git commit -m "feat: descreva sua alteração aqui"

# 4. Enviar alterações para o repositório remoto
git push origin main
13. Roadmap de Evolução
Funcionalidades planejadas para as próximas etapas do front-end:

[x] Estruturação inicial do projeto com React e Vite.

[x] Criação das páginas de tarefas (TasksPage) e informações (AboutPage).

[x] Implementação da camada de serviços (httpClient, taskService, usuarioService) e armazenamento local (mockStorage).

[ ] Criação das telas de Login e Cadastro integradas com autenticação JWT do back-end.

[ ] Implementação de filtros de tarefas por status (pendentes, em andamento, concluídas) e prioridade.

[ ] Adição de feedbacks visuais (toasts/notificações) para ações de sucesso e erro nas requisições.

14. Observações Importantes e Autoria
Arquivos Ignorados: A pasta node_modules/ e o arquivo .env não devem ser enviados ao Git, pois são gerados ou configurados localmente em cada ambiente.

Integração: Para funcionamento completo em modo integrado, certifique-se de que o servidor Todo List Backend (uvicorn app.main:app --reload) esteja em execução simultaneamente.

Desenvolvido por: Ana Luiza (@analuizasi)

Curso / Unidade: SENAC Minas — UC03


---

**Lembrete importante para os dois projetos:**
1. Esse texto acima vai no `README.md` da pasta **`todo-list-main-primeira-etapa`** (seu front-end)[cite: 6].
2. Para o seu back-end (`todo-list-backend-analuiza`), lembre-se de colar aquele outro `README.md` do back-end dentro do `README.md` da pasta de cima (**`todo-list-backend-analuiza`**), salvar (`Ctrl + S`) e rodar `git add README.md`, `git commit -m "docs: atualiza README"` e `git push -f origin main` para que apareça no seu GitHub[cite: 5, 6].#   t o d o l i s t - f r o n t e n d  
 #   t o d o l i s t - f r o n t e n d  
 