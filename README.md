# PortClinic

Sistema web para gestão clínica composto por uma API REST em Java (Spring Boot) e uma aplicação frontend em Angular, desenvolvido no contexto da residência tecnológica do Porto Digital


---

## Sumário

1. [O que é](#1-o-que-é)
2. [Funcionalidades](#2-funcionalidades)
3. [Estrutura dos repositórios](#3-estrutura-dos-repositórios)
4. [Arquitetura e camadas](#4-arquitetura-e-camadas)
5. [Tecnologias e ferramentas](#5-tecnologias-e-ferramentas)
6. [Equipe](#6-equipe)
7. [Notas sobre o uso de IA Generativa (IAG)](#7-notas-sobre-o-uso-de-ia-generativa-iag)

---

## 1. O que é

O **PortClinic** é uma aplicação voltada ao gerenciamento de clínicas, dividida entre um serviço backend (`Backend-Portclinic-main`) e uma interface web (`front-portclinic-main`). O projeto organiza entidades do domínio clínico — **Pacientes**, **Profissionais** e **Agendamentos** — integrando formulários, listagens, rotas de navegação, componentes visuais e serviços HTTP.

---

## 2. Funcionalidades

O sistema divide suas responsabilidades entre o processamento e exposição de endpoints no backend e a interação visual no frontend, abrangendo os seguintes módulos:

* **Gestão de Pacientes:** O módulo cobre todo o fluxo de dados do paciente, estruturado no backend através da entidade `Paciente`, do repositório `PacienteRepository`, da camada de serviço `PacienteService` e do controlador REST `PacienteController`. Na interface web, o gerenciamento ocorre por meio das telas de listagem (`paciente-lista`) e formulário (`pacientes-form`), apoiadas pelo modelo `paciente.ts`, pelo serviço HTTP `paciente.service.ts` e pelo pipe de formatação de CPF (`cpf-pipe.ts`).
* **Gestão de Profissionais:** Assim como os pacientes, o cadastro e a consulta de profissionais contam com persistência e exposição de rotas no servidor (`Profissional`, `ProfissionalRepository`, `ProfissionalService` e `ProfissionalController`), integrados no cliente web às páginas `profissional-lista` e `profissional-form`, utilizando `profissional.ts` e `profissional.service.ts`.
* **Gestão de Agendamentos:** O fluxo completo de marcações também está integrado de ponta a ponta, contando com a entidade `Agendamento`, o repositório `AgendamentoRepository`, a camada de serviço `AgendamentoService` e o controlador REST `AgendamentoController` no backend. No frontend, o controle é realizado através do modelo `agendamento.ts`, do serviço `agendamento.service.ts`, das telas de consulta (`agendamento-lista`) e preenchimento (`agendamento-form`), além do utilitário de regras de agenda (`agenda.ts`).

No cliente web, o sistema também disponibiliza recursos específicos para a rotina operacional, visualização e navegação da clínica:

* **Painel e Utilitários de Interface:** Tela inicial (`dashboard`), componentes visuais reutilizáveis (`icone`, `painel-lateral` e `status-badge`), pipes de formatação (`cpf-pipe.ts` e `iniciais-pipe.ts`), serviço de alertas/avisos (`notificacao.service.ts`), massa de dados para testes (`dados-de-teste.ts`), além de roteamento centralizado em `app.routes.ts` e estilização global em `styles.css`.


---


## 3. Estrutura dos repositórios

### Backend [(Acesse aqui o repositório)](https://github.com/thurzzinho/Backend-Portclinic):

```text
Backend-Portclinic-main/
├── README.md
├── pom.xml
├── mvnw / mvnw.cmd
└── src/
    ├── main/
    │   ├── java/br/com/api/
    │   │   ├── ApiResidenciaApplication.java
    │   │   ├── config/
    │   │   │   └── CorsConfig.java
    │   │   ├── controller/
    │   │   │   ├── AgendamentoController.java
    │   │   │   ├── PacienteController.java
    │   │   │   └── ProfissionalController.java
    │   │   ├── model/
    │   │   │   ├── Agendamento.java
    │   │   │   ├── Paciente.java
    │   │   │   └── Profissional.java
    │   │   ├── repository/
    │   │   │   ├── AgendamentoRepository.java
    │   │   │   ├── PacienteRepository.java
    │   │   │   └── ProfissionalRepository.java
    │   │   └── service/
    │   │       ├── AgendamentoService.java
    │   │       ├── PacienteService.java
    │   │       └── ProfissionalService.java
    │   └── resources/
    │       └── application.properties
    └── test/
        └── java/br/com/api/
            └── ApiResidenciaPortodigitalApplicationTests.java

```



### Frontend [(Acesse aqui o repositório)](https://github.com/laizalay/front-portclinic):

```text
front-portclinic-main/
├── angular.json
├── package.json
├── tsconfig.json
├── AGENTS.md
├── CLAUDE.md
├── README.md
├── public/
│   ├── favicon.ico
│   ├── favicon.png
│   └── logo.png
└── src/
    ├── index.html
    ├── main.ts
    ├── styles.css
    ├── environments/
    │   └── environments.ts
    └── app/
        ├── app.ts / app.html / app.css / app.routes.ts / app.config.ts
        ├── dados-de-teste.ts
        ├── components/
        │   ├── icone/
        │   ├── painel-lateral/
        │   └── status-badge/
        ├── models/
        │   ├── agendamento.ts
        │   ├── paciente.ts
        │   └── profissional.ts
        ├── pages/
        │   ├── agendamento-form/
        │   ├── agendamento-lista/
        │   ├── dashboard/
        │   ├── paciente-lista/
        │   ├── pacientes-form/
        │   ├── profissional-form/
        │   └── profissional-lista/
        ├── pipes/
        │   ├── cpf-pipe.ts
        │   └── iniciais-pipe.ts
        ├── services/
        │   ├── agendamento.service.ts
        │   ├── notificacao.service.ts
        │   ├── paciente.service.ts
        │   └── profissional.service.ts
        └── utils/
            └── agenda.ts
```



---

## 4. Arquitetura e camadas

* **Backend (Arquitetura em Camadas):**
  * **Configuração (`config`):** Gerenciamento de políticas de CORS (`CorsConfig.java`) para permitir comunicação com o cliente web.
  * **Controladores (`controller`):** Exposição dos endpoints REST para agendamentos, pacientes e profissionais (`AgendamentoController`, `PacienteController`, `ProfissionalController`).
  * **Serviços (`service`):** Camada intermediária de regras de negócio (`AgendamentoService`, `PacienteService`, `ProfissionalService`).
  * **Repositórios (`repository`):** Interfaces de acesso e persistência de dados (`AgendamentoRepository`, `PacienteRepository`, `ProfissionalRepository`).
  * **Modelos (`model`):** Representação das entidades (`Agendamento`, `Paciente`, `Profissional`).
* **Frontend (Arquitetura Angular Modular / Standalone):**
  * **Pages:** Componentes de página separados por domínio e operação (listagem e formulário para pacientes, profissionais e agendamentos, além do dashboard).
  * **Services:** Camada de comunicação com a API e gerenciamento de notificações.
  * **Models:** Tipagem das estruturas de dados (`Paciente`, `Profissional`, `Agendamento`).
  * **Pipes, Components & Utils:** Elementos compartilhados para exibição visual (`icone`, `painel-lateral`, `status-badge`), transformação de dados (`cpf-pipe`, `iniciais-pipe`) e lógica auxiliar de agendamento.



---

## 5. Tecnologias e ferramentas

* **Backend:**
* Java com Spring Boot (`ApiResidenciaApplication.java`).
* Apache Maven (com Maven Wrapper `mvnw` / `mvnw.cmd` e `pom.xml`).


* **Frontend:**
* Angular (`angular.json`, `package.json`, componentes `.ts`/`.html`/`.css`).
* TypeScript (`tsconfig.json`).
* Prettier (`.prettierrc`) e EditorConfig (`.editorconfig`) para padronização de código.
* Testes unitários configurados via arquivos `.spec.ts`.



---

## 6. Equipe

* [Arthur Andrey](https://github.com/thurzzinho)
* [Gabriel Roberto](https://github.com/GABRIELR48O)
* [Ibson Gomes](https://github.com/ibsongomes)
* [Jean Phillip](https://github.com/jean-jpss)
* [Joao Victor Mendes](https://github.com/jvsantino)
* [Laiza Maria](https://github.com/laizalay)

---

## 7. Notas sobre o uso de IA Generativa (IAG)

O repositório `front-portclinic-main` contém arquivos de configuração e contexto voltados a agentes de IA (`AGENTS.md`, `CLAUDE.md`, `.mcp.json` e `.vscode/mcp.json`), indicando suporte a ferramentas de desenvolvimento assistido por IA no fluxo do frontend.
