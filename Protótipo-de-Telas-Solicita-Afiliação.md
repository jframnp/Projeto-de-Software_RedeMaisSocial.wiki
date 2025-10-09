# Protótipo de Telas: Solicita Afiliação (UC002)

Esta seção documenta as telas e os fluxos de interface para o cenário de um voluntário solicitando afiliação na plataforma.

---

### Fluxo Principal

**Tela 1.1: Início do Cadastro**
* **Objetivo:** Capturar o primeiro contato do candidato.
* **Elementos:** Campo para E-mail, Campo para CPF/CNPJ, Botão "Iniciar Cadastro".
* **CPF:**
* ![alt](https://github.com/user-attachments/assets/c363f4ec-a68f-45a6-9c0f-145c6638b88a)
* **CNPJ**
* ![alt](https://github.com/user-attachments/assets/6e7e69b1-f8a1-495d-b442-0b1924352abd)

**Tela 1.1.1: Verificação de Email**
* **Objetivo:** Verificar o Email do candidato.
* **Elementos:** Campo para o código, recebido pelo Email.
* ![alt](https://github.com/user-attachments/assets/a8e642d8-c073-4ccf-8984-df3806d12a56)


**Tela 1.2: Formulário de Dados Pessoais**
* **Objetivo:** Coletar as informações de identificação pessoal do voluntário.
* **Elementos:** Título "Seus Dados", Indicador de progresso, Campo "Nome Completo", Campo "E-mail", Campo "CPF", Campo "Data de Nascimento", Campo "Celular", Botão "Voltar", Botão "Próximo".
* ![Formulário de Dados Pessoais](https://github.com/user-attachments/assets/4ed4f084-b781-40d9-baed-88c3a4a64204)

**Tela 1.2.1: Formulário de Dados Jurídicos**
* **Objetivo:** Coletar as informações de identificação de uma pessoa jurídica.
* **Elementos:** Título "Dados da Empresa", Indicador de progresso, Campo "Razão Social", Campo "Nome Fantasia", Campo "CNPJ", Botão "Voltar", Botão "Próximo".
* ![Formulário de Dados Jurídicos](https://github.com/user-attachments/assets/2362bb05-961d-4e77-856b-3070904b4c48)

**Tela 1.3: Formulário de Perfil e Habilidades**
* **Objetivo:** Coletar dados sobre as competências e interesses do voluntário para futuras recomendações.
* **Elementos:** Título "Seu Perfil", Indicador de progresso, Campo "Habilidades", Campo "Áreas de Interesse", Botão "Voltar", Botão "Próximo".
* ![Formulário de Perfil e Habilidades](https://github.com/user-attachments/assets/f0cfe7e5-5306-4994-bde2-1c820c8b00ae)

**Tela 1.4: Criação de Senha**
* **Objetivo:** Permitir que o usuário crie suas credenciais de acesso seguro à plataforma.
* **Elementos:** Título "Crie sua senha", Indicador de progresso, Campo "Senha", Campo "Confirmar Senha", Botão "Finalizar Cadastro".
* ![Criação de Senha](https://github.com/user-attachments/assets/561ea46e-a276-4827-bd82-f6afb5bb8f4c)

**Tela 1.5: Termo de Compromisso**
* **Objetivo:** Apresentar as diretrizes da plataforma e obter o consentimento formal do candidato.
* **Elementos:** Título "Termo de Compromisso", Área de texto com as cláusulas, Caixa de seleção "Eu li e aceito as diretrizes", Botão "Finalizar Cadastro".
* ![Termo de Compromisso](https://github.com/user-attachments/assets/dd248362-436f-4eda-8bf9-38e538cf6c30)

**Tela 1.6: Solicitação Enviada com Sucesso**
* **Objetivo:** Confirmar ao usuário que seu cadastro foi recebido e informar sobre a etapa de análise.
* **Elementos:** Ícone de sucesso, Título "Cadastro realizado com sucesso!", Texto informativo sobre a análise da solicitação, Botão "Ir para o Login".
* ![Solicitação Enviada com Sucesso](https://github.com/user-attachments/assets/9b82bc0e-1824-451f-94fb-0592ea6f57c4)


---


### Fluxos Alternativos

**Tela A1.1: Erro - Cadastro Existente**
* **Objetivo:** Impedir a criação de cadastros duplicados e orientar o usuário a fazer login.
* **Elementos:** Mensagem de erro informando que o E-mail ou CPF/CNPJ já consta na base de dados.
* ![Erro - Cadastro Existente](https://github.com/user-attachments/assets/c49762bd-58cc-4767-a54b-da8c375b98ce)

**Tela A1.2 (Pessoais)**
* **Objetivo:** Informar ao usuário sobre campos inválidos ou obrigatórios não preenchidos, permitindo a correção.
* **Elementos:** Mensagem de erro no topo da tela, Borda do campo inválido destacada em vermelho, Texto de ajuda abaixo do campo com a descrição do erro.
* ![Erro - Dados Inválidos](https://github.com/user-attachments/assets/da4c7be9-dc9b-4753-953f-3eb6eb377020)

**Tela A1.2.1: Erro - Dados Inválidos (Jurídicos)**
* **Objetivo:** Informar ao usuário sobre campos inválidos ou obrigatórios não preenchidos, permitindo a correção.
* **Elementos:** Mensagem de erro no topo da tela, Borda do campo inválido destacada em vermelho, Texto de ajuda abaixo do campo com a descrição do erro.
* ![Erro - Dados Inválidos](https://github.com/user-attachments/assets/8f562718-90ed-4335-a000-8c8aeabf93af)

**Tela A1.4: Erro - Criação de Senha**
* **Objetivo:** Informar ao usuário que as senhas digitadas não coincidem.
* **Elementos:** Mensagem de erro, Borda do campo "Confirmar Senha" destacada em vermelho, Texto de ajuda "As senhas não conferem".
* ![Erro - Criação de Senha](https://github.com/user-attachments/assets/e8aff756-a048-4ea9-bf3b-3a08a0c026d8)

**Tela A1.5: Recusa dos Termos de Serviço**
* **Objetivo:** Encerrar o fluxo de cadastro caso o usuário não concorde com os termos.
* **Elementos:** Mensagem informativa sobre o encerramento do processo, Botão para retornar à página inicial.
* ![Recusa dos Termos de Serviço](https://github.com/user-attachments/assets/5accf8c6-d547-43f8-a582-707a15bef5f2)
