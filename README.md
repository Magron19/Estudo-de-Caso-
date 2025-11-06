# Organização do Projeto: Sistema do Quarto Bimestre

Este documento define a metodologia de trabalho (SCRUM) e a arquitetura técnica para o desenvolvimento do **Sistema do Quarto Bimestre**, utilizando **Vue.js** (Frontend) e **Spring Boot** (Backend).

## 1. Metodologia de Trabalho (SCRUM):

Adotaremos o Scrum como metodologia ágil para garantir entregas incrementais e feedback contínuo.

### 1.1. Estrutura do Sprint:

| Item | Configuração | Detalhe |
| :--- | :--- | :--- |
| **Duração do Sprint** | **2 Semanas** | Período ideal para entregas de valor e agilidade no feedback. |
| **Reunião Diária (Daily)** | 15 minutos | Sincronização, identificação de impedimentos, sempre no mesmo horário. |
| **Sprint Planning** | Dia 1 | Definição do objetivo (*Sprint Goal*) e seleção das tarefas do **Product Backlog**. |
| **Sprint Review** | Último Dia | Demonstração e validação do incremento concluído com o Product Owner (PO). |
| **Retrospective** | Último Dia | Revisão do processo, identificação de melhorias para o próximo ciclo. |

### 1.2. Controle de Tarefas (Definition of Done - DoD):

Uma tarefa (User Story) só é considerada **DONE** (Concluída) quando **TODOS** os critérios a seguir forem atendidos:

1.  **Código Escrito:** A funcionalidade está implementada.
2.  **Testes Passando:** Testes Unitários/Integração escritos e executados com sucesso.
3.  **Code Review Aprovado:** O Pull Request (PR) foi revisado e aprovado por, pelo menos, um colega.
4.  **Testado em QA:** A funcionalidade foi deployada no ambiente de QA/Staging e verificada.
5.  **Aprovação do PO:** O Product Owner validou e aceitou a entrega.

## 2. Arquitetura Técnica:

### 2.1. Repositórios (Multi-Repo):

Manteremos a separação entre Frontend e Backend para facilitar a independência dos deploys e equipes.

| Nome do Repositório | Tecnologia | Responsabilidade |
| :--- | :--- | :--- |
| **`system-backend-spring`** | Spring Boot (Java) | Lógica de Negócio, Autenticação/Segurança, Banco de Dados e API RESTful. |
| **`system-frontend-vue`** | Vue.js | Interface do Usuário (UI), Componentes, Rotas e consumo da API. |

### 2.2. Tecnologias Frontend (Vue.js):

Para o desenvolvimento em Vue, utilizaremos as ferramentas que garantem robustez e produtividade em equipe:

| Item | Escolha | Justificativa |
| :--- | :--- | :--- |
| **Ferramenta de Build** | **Vue CLI ou Vite** | **Essencial** para uso de **Single File Components (SFCs)**, gerenciamento de módulos via NPM, *Hot Module Replacement (HMR)* e otimização de *build* para produção. |
| **Formato de Código** | SFCs (`.vue`) | Facilita a separação de *Template*, *Script* e *Style* de cada componente, promovendo organização. |

### 2.3. Fluxo de Trabalho Git:

Adotaremos um fluxo simplificado para o controle de versão.

1.  **`main` (Backend) / `master` (Frontend):** Contém apenas código que está em **PRODUÇÃO**.
2.  **`develop`:** Branch principal para integração contínua. Todos os *merges* de *features* ocorrem aqui antes de ir para `main`.
3.  **`feature/nome-da-tarefa`:** Criada a partir de `develop`. Usada para desenvolver novas funcionalidades ou corrigir bugs de desenvolvimento.
4.  **Pull Requests (PRs):** Todas as *features* devem ser submetidas via PR para `develop` e requerem **Code Review** antes do *merge*.
