## Protótipo de Telas: Aprovação de Afiliação (UC003)

Esta seção documenta as telas e os fluxos de interface para o cenário de um administrador aprovando ou reprovando solicitações de afiliação, com base nas imagens do protótipo.

---


### Fluxo Principal (Aprovação de um Candidato)

Esta é a sequência de telas para o "caminho feliz", onde o administrador aprova um candidato com sucesso.

**Tela 2.1: Login do Administrador**
* **Objetivo:** Autenticar o Representante da Rede Mais Social para que ele possa acessar o painel de gerenciamento.
* **Elementos:** Logo, Título "Faça login como administrador", Subtítulo de apoio, Campo para E-mail, Campo para Senha, Botão "Login".
* ![Tela de Login do Administrador](https://github.com/user-attachments/assets/a5fe39ad-374d-4ffd-bde8-27093c1bd649)


**Tela 2.2: Painel de Candidatos**
* **Objetivo:** Apresentar ao administrador uma lista de todos os candidatos (ONGs e Voluntários) que aguardam análise, permitindo ações rápidas.
* **Elementos:** Título "Bem vindo", Botões de filtro ("Ongs", "Voluntários"), Lista de candidatos pendentes, Ícone de aprovação (check verde) para cada candidato, Ícone de rejeição (X vermelho) para cada candidato, Seta para expandir detalhes.
* ![Painel de Candidatos](https://github.com/user-attachments/assets/56171c5e-848c-48fb-81c1-7e10acd78395)

**Tela 2.3: Detalhes do Candidato (Vista Expandida)**
* **Objetivo:** Exibir todas as informações de um candidato para que o administrador possa tomar uma decisão informada antes de aprovar ou reprovar.
* **Elementos:** (Exemplo para Voluntário) Telefone, Sexo, Data de Nascimento, Nacionalidade, Endereço, Profissão, Perfil, Interesses, Habilidades. (Exemplo para Ong) Telefone, Nome do Responsável, Área de Atuação, links para Certidões em PDF.
* ![Detalhes do Candidato](https://github.com/user-attachments/assets/13672d93-db63-46db-8fab-a732584a893b)

**Tela 2.4: Candidato Aprovado**
* **Objetivo:** Confirmar ao administrador que a aprovação do candidato foi processada com sucesso.
* **Elementos:** Ícone de check verde, Título "Candidato aprovado!", Mensagem de confirmação ("Candidato foi aprovado e o e-mail já foi enviado."), Link "VOLTAR PARA A PÁGINA INICIAL".
* ![Candidato Aprovado](https://github.com/user-attachments/assets/6a800a9b-d26e-46e2-a99a-29e3418176d5)

---

### Fluxos Alternativos

Esta seção descreve os caminhos que não seguem a aprovação direta, como a rejeição de um candidato ou um painel sem solicitações.

**Tela A2.1: Rejeição de Candidato (Ação)**
* **Objetivo:** Permitir que o administrador rejeite um candidato diretamente do painel ou da tela de detalhes.
* **Como Acontece:** A ação ocorre na **Tela 2.2** ou **Tela 2.3**, quando o administrador clica no ícone de **X vermelho**.

**Tela A2.2: Candidato Rejeitado (Confirmação)**
* **Objetivo:** Confirmar ao administrador que a rejeição do candidato foi processada com sucesso.
* **Elementos:** Ícone de X vermelho, Título "Candidato rejeitado.", Mensagem de confirmação ("Infelizmente o candidato não tinha os requisitos necessários."), Link "VOLTAR PARA A PÁGINA INICIAL".
* ![Candidato Rejeitado](https://github.com/user-attachments/assets/72cbe7d8-4303-45a6-8639-4d539d397347)
