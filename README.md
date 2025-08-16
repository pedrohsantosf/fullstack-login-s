<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/pedrohsantosf/fullstack-login-s">
    <img src="login-page/src/assets/svg/logo.svg" alt="Logo" width="80" height="80">
  </a>

  <h3 align="center">Fullstack Login Project</h3>

  <p align="center">
    Projeto de estudo focado em <strong>Backend com Spring Boot</strong>
    <br />
    <em>Sistema de autenticação para aprendizado de tecnologias Java/Spring</em>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Índice</summary>
  <ol>
    <li>
      <a href="#sobre-o-projeto">Sobre o Projeto</a>
      <ul>
        <li><a href="#tecnologias-utilizadas">Tecnologias Utilizadas</a></li>
      </ul>
    </li>
    <li>
      <a href="#como-executar">Como Executar</a>
      <ul>
        <li><a href="#pré-requisitos">Pré-requisitos</a></li>
        <li><a href="#instalação-e-execução">Instalação e Execução</a></li>
      </ul>
    </li>
    <li><a href="#funcionalidades">Funcionalidades</a></li>
    <li><a href="#aprendizados">Aprendizados</a></li>
    <li><a href="#fontes">Fontes</a></li>    
    <li><a href="#contato">Contato</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## Sobre o Projeto

Este é um projeto fullstack desenvolvido para fins de **estudo e aprendizado**, com **foco principal no desenvolvimento backend** utilizando Spring Boot e tecnologias Java.

### Objetivo do Projeto
O objetivo principal foi aprender e praticar conceitos de **desenvolvimento backend**, incluindo:

* **🎯 Backend Spring Boot** (Foco Principal) - APIs RESTful, autenticação JWT e segurança
* **📊 Gerenciamento de Dados** - JPA, validações e persistência
* **🔐 Segurança** - Spring Security, autenticação e autorização
* **🏗️ Arquitetura** - Separação de responsabilidades, DTOs e boas práticas
* **Frontend Angular** (Suporte) - Interface para testar as funcionalidades backend

> **Nota:** Embora seja um projeto fullstack, o frontend foi desenvolvido principalmente como uma **ferramenta de teste** para validar as funcionalidades do backend, não sendo o foco principal do estudo.

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

### Tecnologias Utilizadas

**🎯 Backend (Foco Principal):**
* [![Spring Boot][SpringBoot]][SpringBoot-url] - Framework principal do projeto
* [![Java][Java]][Java-url] - Linguagem de programação (Java 21)
* [![Spring Security][SpringSecurity]][SpringSecurity-url] - Autenticação e autorização
* [![JPA][JPA]][JPA-url] - Persistência e mapeamento de dados
* [![Maven][Maven]][Maven-url] - Gerenciamento de dependências

**Frontend (Suporte para testes):**
* [![Angular][Angular.io]][Angular-url] - Interface para testar o backend
* [![TypeScript][TypeScript]][TypeScript-url] - Linguagem de programação
* [![SCSS][SCSS]][SCSS-url] - Estilização básica

**Ferramentas:**
* [![Angular CLI][AngularCLI]][AngularCLI-url] - Geração da interface de teste

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

<!-- GETTING STARTED -->
## Como Executar

### Pré-requisitos

Para executar este projeto localmente, você precisa ter instalado:

* **Java** (versão 21 ou superior) - **Obrigatório**
* **Maven** - **Obrigatório** (para gerenciamento de dependências do backend)
* **Node.js** (versão 18 ou superior) - Para executar o frontend de teste
  ```sh
  npm install npm@latest -g
  ```
* **Angular CLI** - Para o frontend de teste
  ```sh
  npm install -g @angular/cli
  ```

### Instalação e Execução

1. Clone o repositório
   ```sh
   git clone https://github.com/pedrohsantosf/fullstack-login-s.git
   cd fullstack-login-s
   ```

2. **🎯 Executar o Backend (Principal)**
   ```sh
   cd login-auth-api
   ./mvnw clean install
   ./mvnw spring-boot:run
   ```
   > ✅ O backend estará rodando na porta 8080
   
   > 📋 **APIs disponíveis:** 
   > - POST `/auth/login` - Autenticação
   > - POST `/auth/register` - Cadastro
   > - GET `/user` - Dados do usuário (protegida)

3. **Frontend de Teste (Opcional)** - Em outro terminal
   ```sh
   cd login-page
   npm install
   ng serve
   ```
   > 🌐 Interface de teste disponível em http://localhost:4200

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

<!-- FEATURES -->
## Funcionalidades

### 🎯 Backend - Funcionalidades Principais ✅
- [x] **API de Autenticação JWT** - Geração e validação de tokens
- [x] **Cadastro de Usuários** - Endpoint para registro com validações
- [x] **Login Seguro** - Autenticação com credenciais
- [x] **Proteção de Rotas** - Middleware de autorização
- [x] **Validação de Dados** - DTOs e validações de entrada
- [x] **Configuração CORS** - Comunicação frontend/backend
- [x] **Tratamento de Erros** - Respostas padronizadas
- [x] **Persistence com JPA** - Mapeamento e persistência de dados

### Frontend - Interface de Teste
- Interface simples para cadastro e login
- Visualização de dados do usuário autenticado
- Feedback visual para ações (sucesso/erro)
- Redirecionamentos automáticos

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

## Aprendizados

Durante o desenvolvimento deste projeto, foram explorados os seguintes conceitos:

### 🎯 Backend (Foco Principal)
- **Spring Boot** - Configuração, auto-configuração e starter dependencies
- **Spring Security** - Configuração de segurança, filtros e autenticação
- **JWT (JSON Web Tokens)** - Geração, validação e gerenciamento de tokens
- **JPA/Hibernate** - Mapeamento objeto-relacional e consultas
- **DTOs (Data Transfer Objects)** - Transferência segura de dados
- **Controllers REST** - Criação de endpoints RESTful
- **Validation** - Validação de dados de entrada com Bean Validation
- **Exception Handling** - Tratamento centralizado de erros
- **CORS Configuration** - Configuração para comunicação cross-origin
- **Spring Profiles** - Configurações por ambiente

### Integração e Arquitetura
- **Arquitetura em Camadas** - Separação de responsabilidades
- **Dependency Injection** - Inversão de controle com Spring
- **Configuration Classes** - Configuração via anotações
- **HTTP Status Codes** - Códigos de resposta apropriados
- **API Design** - Boas práticas para APIs REST

### Frontend (Suporte para Testes)
- **HTTP Client** - Comunicação com APIs
- **Guards** - Proteção de rotas no frontend
- **Interceptors** - Manipulação automática de requests

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

<!-- SOURCES -->
## Fontes

🔗 **[PROJETO FULLSTACK COM LOGIN USANDO SPRING SECURITY + JWT | BACKEND - Fernanda Kipper | Dev](https://www.youtube.com/watch?v=tJCyNV1G0P4)**

🔗 **[PROJETO FULLSTACK APP DE LOGIN ANGULAR 17 + JAVA SPRING | FRONTEND - Fernanda Kipper | Dev](https://www.youtube.com/watch?v=6qbuuPM_de4&t=10s)**

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

<!-- CONTACT -->
## Contato

🔗 **GitHub:** [Pedro Santos](https://github.com/pedrohsantosf)
💼 **LinkedIn:** [Pedro Santos](https://linkedin.com/in/pedrohsantosf)

🔗 **Link do Projeto:** [https://github.com/pedrohsantosf/fullstack-login-s](https://github.com/pedrohsantosf/fullstack-login-s)

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

---

<div align="center">
  <em>Projeto desenvolvido com ☕ para aprendizado de tecnologias <strong>Java/Spring Boot</strong></em>
</div>

<!-- MARKDOWN LINKS & IMAGES -->
[Angular.io]: https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white
[Angular-url]: https://angular.io/
[SpringBoot]: https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white
[SpringBoot-url]: https://spring.io/projects/spring-boot
[Java]: https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white
[Java-url]: https://www.oracle.com/java/
[TypeScript]: https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white
[TypeScript-url]: https://www.typescriptlang.org/
[SCSS]: https://img.shields.io/badge/SCSS-CC6699?style=for-the-badge&logo=sass&logoColor=white
[SCSS-url]: https://sass-lang.com/
[SpringSecurity]: https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=spring-security&logoColor=white
[SpringSecurity-url]: https://spring.io/projects/spring-security
[JPA]: https://img.shields.io/badge/JPA-6DB33F?style=for-the-badge&logo=spring&logoColor=white
[JPA-url]: https://spring.io/projects/spring-data-jpa
[Maven]: https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white
[Maven-url]: https://maven.apache.org/
[AngularCLI]: https://img.shields.io/badge/Angular_CLI-DD0031?style=for-the-badge&logo=angular&logoColor=white
[AngularCLI-url]: https://cli.angular.io/
