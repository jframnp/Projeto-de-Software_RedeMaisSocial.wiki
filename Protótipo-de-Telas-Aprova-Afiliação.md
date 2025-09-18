## Protótipo de Telas: Aprovação de Afiliação (UC003)

Esta seção documenta as telas e os fluxos de interface para o cenário de um administrador aprovando ou reprovando solicitações de afiliação, com base nas imagens do protótipo.

---

### Fluxo Principal (Aprovação de um Candidato)

Esta é a sequência de telas para o "caminho feliz", onde o administrador aprova um candidato com sucesso.

**Tela 2.1: Login do Administrador**
* **Objetivo:** Autenticar o Representante da Rede Mais Social para que ele possa acessar o painel de gerenciamento.
* **Elementos:** Logo, Título "Faça login como administrador", Subtítulo de apoio, Campo para E-mail, Campo para Senha, Botão "Login".
* ![Tela de Login do Administrador](https://github.com/user-attachments/assets/1e52375d-5664-4622-8ce6-534719e8d9bd)

<img width="647" height="386" alt="anarossi" src="https://github.com/user-attachments/assets/1e52375d-5664-4622-8ce6-534719e8d9bd" />


**Tela 2.2: Painel de Candidatos**
* **Objetivo:** Apresentar ao administrador uma lista de todos os candidatos (ONGs e Voluntários) que aguardam análise, permitindo ações rápidas.
* **Elementos:** Título "Bem vindo", Botões de filtro ("Ongs", "Voluntários"), Lista de candidatos pendentes, Ícone de aprovação (check verde) para cada candidato, Ícone de rejeição (X vermelho) para cada candidato, Seta para expandir detalhes.
* ![Painel de Candidatos](/assets/Cenário%202-Aprovação%20de%20Afiliação-UC003/Fluxo%20Principal/TELA%202.2-PAINEL-DE-CANDIDATOS.png)

**Tela 2.3: Detalhes do Candidato (Vista Expandida)**
* **Objetivo:** Exibir todas as informações de um candidato para que o administrador possa tomar uma decisão informada antes de aprovar ou reprovar.
* **Elementos:** (Exemplo para Voluntário) Telefone, Sexo, Data de Nascimento, Nacionalidade, Endereço, Profissão, Perfil, Interesses, Habilidades. (Exemplo para Ong) Telefone, Nome do Responsável, Área de Atuação, links para Certidões em PDF.
* ![Detalhes do Candidato](/assets/Cenário%202-Aprovação%20de%20Afiliação-UC003/Fluxo%20Principal/TELA%202.3-DETALHES-DO-CANDIDATO.png)

**Tela 2.4: Candidato Aprovado**
* **Objetivo:** Confirmar ao administrador que a aprovação do candidato foi processada com sucesso.
* **Elementos:** Ícone de check verde, Título "Candidato aprovado!", Mensagem de confirmação ("Candidato foi aprovado e o e-mail já foi enviado."), Link "VOLTAR PARA A PÁGINA INICIAL".
* ![Candidato Aprovado](/assets/Cenário%202-Aprovação%20de%20Afiliação-UC003/Fluxo%20Principal/TELA%202.4-CANDIDATO-APROVADO.png)

---

### Fluxos Alternativos

Esta seção descreve os caminhos que não seguem a aprovação direta, como a rejeição de um candidato ou um painel sem solicitações.

**Tela A2.1: Rejeição de Candidato (Ação)**
* **Objetivo:** Permitir que o administrador rejeite um candidato diretamente do painel ou da tela de detalhes.
* **Como Acontece:** A ação ocorre na **Tela 2.2** ou **Tela 2.3**, quando o administrador clica no ícone de **X vermelho**.

**Tela A2.2: Candidato Rejeitado (Confirmação)**
* **Objetivo:** Confirmar ao administrador que a rejeição do candidato foi processada com sucesso.
* **Elementos:** Ícone de X vermelho, Título "Candidato rejeitado.", Mensagem de confirmação ("Infelizmente o candidato não tinha os requisitos necessários."), Link "VOLTAR PARA A PÁGINA INICIAL".
* ![Candidato Rejeitado](/assets/Cenário%202-Aprovação%20de%20Afiliação-UC003/Fluxo%20Alternativo/TELA%20A2.2-CANDIDATO-REJEITADO.png)

**Tela A2.3: Painel Vazio**
* **Objetivo:** Informar ao administrador de forma clara que não há tarefas pendentes.
* **Elementos:** Título "Bem vindo", Botões de filtro ("Ongs", "Voluntários"), Mensagem central na área da lista: "Não há candidatos pendentes para análise.".
* ![Painel Vazio](/assets/Cenário%202-Aprovação%20de%20Afiliação-UC003/Fluxo%20Alternativo/TELA%20A2.3-PAINEL-VAZIO.png)
