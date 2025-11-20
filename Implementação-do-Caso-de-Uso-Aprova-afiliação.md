# Documentação do Caso de Uso: Aprovar Afiliação (UC003)

Esta página documenta a implementação do Caso de Uso **"Aprovar Afiliação"**, conforme especificado na atividade. Aqui apresentamos os diagramas UML, a correspondência entre os modelos de projeto (análise/design) e a implementação prática em Java com Spring Boot.

## 📋 Visão Geral

O projeto traduz o modelo dinâmico do sistema para código funcional, garantindo a persistência de dados e a lógica de negócios definida.

* **Tecnologias:** Java, Spring Boot, JPA, H2 Database (SGBD).
* **Arquitetura:** `Tela (Controller)` → `Controle (Service)` → `Repositório (Repository)` → `SGBD`.
* **Padrão de Criação:** Criação implícita de instâncias via repositórios (sem `new()` explícito nas chamadas de coleção).

---

## 🎯 Objetivo da Atividade

Traduzir o modelo dinâmico (**Diagrama de Sequência UML**) em uma implementação Java que corresponda exatamente aos modelos de análise e design elaborados. A implementação cobre desde os objetos de fronteira até as entidades de domínio.

---

## 📐 Diagramas UML

### 1. Diagrama de Classes
Representa o modelo de domínio. A classe `Entidade` é central, contendo um discriminador (`tipo_entidade`) para diferenciar Pessoa Física (PF) e Pessoa Jurídica (PJ).

> **Nota de Design:** O `Perfil` está ligado 1:1 à `Entidade` (e não ao Voluntário), resolvendo o paradoxo do cadastro onde o perfil é preenchido antes da aprovação.

![Diagrama de Classes](LINK_DA_SUA_IMAGEM_AQUI)
*(Substitua pelo link da imagem no seu repositório)*

### 2. Diagrama de Sequência
Foca no fluxo de aprovação (com ênfase no Voluntário). Demonstra a interação entre o Admin (Representante RS) e o sistema.

* **Fluxo:** `listarSolicitacoesPendentes` → `verDetalhes` → `aprovar`.
* **Ações:** Mudança de status, criação de `Voluntario`, envio de e-mail.

![Diagrama de Sequência](LINK_DA_SUA_IMAGEM_AQUI)
*(Substitua pelo link da imagem no seu repositório)*

---

## 🔗 Correspondência: UML vs. Implementação Java

Abaixo detalhamos como cada componente do diagrama foi traduzido para o código-fonte.

### 🏛️ Entidades (Domínio)
Mapeiam diretamente o Diagrama de Classes usando JPA annotations.

* **`Entidade.java`**: Mapeada com `@Entity`. Possui campos como `tipoEntidade` (String 'PF'/'PJ'), email, senha, nome e documento.
* **`Perfil.java`**: Mapeado com `@OneToOne` apontando para `entidade_id`.
* **`SolicitacaoAfilicao.java`**: Contém o status da solicitação (Enum: `PENDENTE`, `APROVADO`, `REJEITADO`).
* **`Voluntario.java` / `Ong.java`**: Criados apenas no momento da aprovação.

### 🗄️ Repositórios (Persistence)
Representam as "Collections" do diagrama de sequência.

* **`SolicitacaoAfilicaoRepository`**: Implementa métodos como `findByStatus()` para listar pendentes.
* **Criação Implícita**: As instâncias "nascem" no banco de dados através do método `.save()`. Ex: `voluntarioRepository.save(voluntario)`.

### ⚙️ Serviços (Controllers/Control)
Contêm a lógica principal do diagrama de sequência (`ServicoAprovacao.java`).

* **`listarSolicitacoesPendentes()`**: Busca no repositório.
* **`verDetalhes()`**: Busca Entidade e Perfil associados.
* **`aprovar()`**: Altera o status da solicitação, instancia o `Voluntario` (ou ONG), executa o *matching* de interesses e simula o envio de e-mail.
* **`rejeitar()`**: Fluxo alternativo que define o status como "REJEITADO" e registra o motivo.

### 🖥️ Controllers (Fronteira/Boundary)
Simulam as telas e a interação do usuário (`AprovacaoController.java`).

* `GET /pendentes`: Lista as solicitações.
* `GET /detalhes/{id}`: Exibe dados completos.
* `POST /aprovar/{id}`: Dispara o fluxo de aprovação.
* `POST /rejeitar/{id}`: Dispara o fluxo de rejeição.

---

## 💻 Exemplos de Código

### Criação de Voluntário (No método `aprovar`)
```java
// Após mudar o status da solicitação
Voluntario voluntario = new Voluntario();
voluntario.setEntidade(entidade);
// A instância é persistida aqui (Criação Implícita)
voluntarioRepository.save(voluntario);

---

## 🎥 Vídeo de Explicação

Vídeo demonstrando a relação entre os diagramas e o código, além da execução do fluxo principal (listagem, detalhes, aprovação e rejeição).

[**👉 Assistir ao Vídeo de Explicação**](LINK_DO_VIDEO_AQUI)
*(Substitua este link pelo URL do seu vídeo)*

---

## 🚀 Instruções de Execução

### Clonar e Rodar
Execute o comando abaixo na raiz do projeto:

```bash
mvn spring-boot:run