# PortClinic

Sistema web para gestão clínica composto por uma API REST em Java (Spring Boot) e uma aplicação frontend em Angular, desenvolvido no contexto da residência tecnológica do Porto Digital.

---

## Sumário

1. [O que é](#1-o-que-é)
2. [Funcionalidades](#2-funcionalidades)
3. [Estrutura dos repositórios](#3-estrutura-dos-repositórios)
4. [Arquitetura e camadas](#4-arquitetura-e-camadas)
5. [Tecnologias e ferramentas](#5-tecnologias-e-ferramentas)
6. [Notas sobre o uso de IA Generativa (IAG)](#6-notas-sobre-o-uso-de-ia-generativa-iag)

---

## 1. O que é

O **PortClinic** é uma aplicação voltada ao gerenciamento de clínicas, dividida entre um serviço backend (`Backend-Portclinic-main`) e uma interface web (`front-portclinic-main`). O projeto organiza entidades do domínio clínico — **Pacientes**, **Profissionais** e **Agendamentos** — integrando formulários, listagens, rotas de navegação e serviços HTTP.

---

## 2. Funcionalidades

Com base na estrutura de módulos, modelos, páginas e controladores presentes nos dois projetos, o sistema contempla:

* **Gestão de Pacientes:**
* Backend com modelo (`Paciente`), repositório (`PacienteRepository`), regra de negócio (`PacienteService`) e controlador REST (`PacienteController`).


* Frontend com modelo (`paciente.ts`), serviço (`paciente.service.ts`), listagem (`paciente-lista`), formulário de cadastro/edição (`pacientes-form`) e pipe de formatação de CPF (`cpf-pipe.ts`).




* **Gestão de Profissionais:**
* Backend com modelo (`Profissional`), repositório (`ProfissionalRepository`), regra de negócio (`ProfissionalService`) e controlador REST (`ProfissionalController`).


* Frontend com modelo (`profissional.ts`), serviço (`profissional.service.ts`), listagem (`profissional-lista`) e formulário (`profissional-form`).




* **Gestão de Agendamentos (Frontend):**
* Modelo (`agendamento.ts`), serviço (`agendamento.service.ts`), listagem (`agendamento-lista`) e formulário (`agendamento-form`).




* **Interface e Utilitários (Frontend):**
* Tela inicial/painel (`dashboard`).


* Componente reutilizável de ícones (`icone`).


* Serviço de notificações (`notificacao.service.ts`).


* Configuração de roteamento (`app.routes.ts`) e estilos globais (`styles.css`).





---

## 3. Estrutura dos repositórios

### Backend (`Backend-Portclinic-main`)

```text
Backend-Portclinic-main/
├── pom.xml
├── mvnw / mvnw.cmd
└── src/
    ├── main/
    │   ├── java/br/com/api/
    │   │   ├── ApiResidenciaApplication.java
    │   │   ├── config/
    │   │   │   └── CorsConfig.java
    │   │   ├── controller/
    │   │   │   ├── PacienteController.java
    │   │   │   └── ProfissionalController.java
    │   │   ├── model/
    │   │   │   ├── Paciente.java
    │   │   │   └── Profissional.java
    │   │   ├── repository/
    │   │   │   ├── PacienteRepository.java
    │   │   │   └── ProfissionalRepository.java
    │   │   └── service/
    │   │       ├── PacienteService.java
    │   │       └── ProfissionalService.java
    │   └── resources/
    │       └── application.properties
    └── test/
        └── java/br/com/api/
            └── ApiResidenciaPortodigitalApplicationTests.java

```



### Frontend (`front-portclinic-main`)

```text
front-portclinic-main/
├── angular.json
├── package.json
├── tsconfig.json
├── AGENTS.md
├── CLAUDE.md
├── README.md
├── public/
│   └── favicon.ico
└── src/
    ├── index.html
    ├── main.ts
    ├── styles.css
    ├── environments/
    │   └── environments.ts
    └── app/
        ├── app.ts / app.html / app.css / app.routes.ts / app.config.ts
        ├── components/
        │   └── icone/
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
        │   └── cpf-pipe.ts
        └── services/
            ├── agendamento.service.ts
            ├── notificacao.service.ts
            ├── paciente.service.ts
            └── profissional.service.ts

```



---

## 4. Arquitetura e camadas

* **Backend (Arquitetura em Camadas):**
* **Configuração (`config`):** Gerenciamento de políticas de CORS (`CorsConfig.java`) para permitir comunicação com o cliente web.


* **Controladores (`controller`):** Exposição dos endpoints REST para pacientes e profissionais.


* **Serviços (`service`):** Camada intermediária de regras de negócio (`PacienteService`, `ProfissionalService`).


* **Repositórios (`repository`):** Interfaces de acesso e persistência de dados (`PacienteRepository`, `ProfissionalRepository`).


* **Modelos (`model`):** Representação das entidades (`Paciente`, `Profissional`).




* **Frontend (Arquitetura Angular Modular / Standalone):**
* **Pages:** Componentes de página separados por domínio e operação (listagem e formulário para pacientes, profissionais e agendamentos, além do dashboard).


* **Services:** Camada de comunicação com a API e gerenciamento de notificações.


* **Models:** Tipagem das estruturas de dados (`Paciente`, `Profissional`, `Agendamento`).


* **Pipes & Components:** Elementos compartilhados para exibição visual (`icone`) e transformação de dados (`cpf-pipe`).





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

## 6. Notas sobre o uso de IA Generativa (IAG)

O repositório `front-portclinic-main` contém arquivos de configuração e contexto voltados a agentes de IA (`AGENTS.md`, `CLAUDE.md`, `.mcp.json` e `.vscode/mcp.json`), indicando suporte a ferramentas de desenvolvimento assistido por IA no fluxo do frontend.
