# ReceivePay

Plataforma full-stack que simula um gateway de pagamentos e conta digital, desenvolvida com **Java 21 (Spring Boot)** no backend e **React + TypeScript** no frontend. O sistema realiza integração com a **API externa do Mercado Pago** em ambiente **Sandbox** para gerar e processar cobranças reais de teste.

## Funcionalidades e Objetivos

- **Pagamentos via Pix e Cartão:** Criação, simulação e processamento de cobranças utilizando a API do Mercado Pago (Sandbox).
- **Interface Responsiva:** Aplicação web adaptável para desktop e dispositivos móveis.
- **Persistência de Dados:** Registro de clientes, cobranças e histórico de transações em banco de dados relacional (**MySQL**).

## Tecnologias em uso

### Frontend
- React + TypeScript
- CSS3

### Backend
- Java JDK 21
- Spring Boot
- Integração REST com API do Mercado Pago (Sandbox)

### Banco de Dados
- MySQL

---

## Como fazer a aplicação rodar no computador?

### Pré-requisitos
Antes de começar, certifique-se de ter instalado na sua máquina:
- **Git**
- **Java JDK 21**
- **MySQL Server** (e um cliente como MySQL Workbench, se preferir)
- **Node.js** (versão LTS recomendada) e **npm**
- **IDEs recomendadas:** **IntelliJ IDEA** (para o Backend — já possui Maven integrado) e **VS Code** (para o Frontend)

> **Nota sobre o Maven:** Não é necessário instalar o Maven separadamente na máquina. O projeto já conta com o Maven Wrapper (`mvnw`) e o próprio IntelliJ IDEA já traz o Maven embutido.

---

### 1. Clone o repositório
Abra o terminal na pasta onde deseja salvar o projeto e execute:

```bash
git clone [https://github.com/Eduardo1kk/ReceivePay.git](https://github.com/Eduardo1kk/ReceivePay.git)
cd ReceivePay
```

---

### 2. Abra a pasta do Backend no IntelliJ IDEA
1. Abra o **IntelliJ IDEA** e clique em **File** > **Open...** (ou **Open** na tela inicial).
2. Selecione **apenas a pasta do backend** dentro de `ReceivePay` (ex.: `backend`) e clique em **OK**.
3. Caso apareça aviso de confiança, clique em **Trust Project** e aguarde o IntelliJ carregar as dependências do Maven.
4. **Ajuste da pasta `java` (se necessário):** Caso a pasta `src` apareça marcada em azul em vez de `java`, clique com o botão direito em `src` > **Mark Directory as** > **Unmark as Sources Root** (ou marque como **Excluded**, marque `src/main/java` como **Sources Root** e depois clique em **Cancel Exclusion** na pasta `src`).

---

### 3. Configure o banco de dados (MySQL)
1. Inicie o serviço do **MySQL** no seu computador.
2. Crie o banco de dados utilizado pela aplicação (ex.: `receivepay`):
   ```sql
   CREATE DATABASE receivepay;
   ```
3. No **IntelliJ IDEA**, abra o arquivo de configuração do backend (em `src/main/resources/application.properties` ou `application.yml`) e ajuste o nome do banco, usuário e senha do seu MySQL (além de eventuais chaves/variáveis de ambiente, se houver).

---

### 4. Execute o Backend (Java 21)
Você pode iniciar a aplicação de duas formas:

- **Pelo IntelliJ IDEA:**
  1. Localize a classe principal anotada com `@SpringBootApplication`.
  2. Clique no botão **Run** (ícone de *Play* verde) ao lado da classe ou no topo da janela.

- **Pelo Terminal (dentro da pasta do backend):**
  - **Windows:**
    ```cmd
    .\mvnw.cmd spring-boot:run
    ```
  - **Linux / macOS:**
    ```bash
    ./mvnw spring-boot:run
    ```

---

### 5. Execute o Frontend (React + TypeScript)
1. Abra a pasta do frontend no **VS Code** (ou acesse pelo terminal):
   ```bash
   cd frontend
   ```
2. Instale as dependências do projeto:
   ```bash
   npm install
   ```
3. Inicie o servidor de desenvolvimento:
   ```bash
   npm run dev
   ```
4. Abra no navegador o endereço local exibido no terminal (normalmente `http://localhost:5173` ou `http://localhost:3000`).

---

## Licença

Este projeto está sob a licença **MIT**.
