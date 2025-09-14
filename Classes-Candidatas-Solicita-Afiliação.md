## Cenário 1: Solicitação de Afiliação (Fluxo do Voluntário)

Classes identificadas a partir das telas de cadastro do voluntário.

### Classe: `Voluntario`
* **Como Identifiquei:** Representa a entidade principal que está se afiliando. As telas de cadastro de dados pessoais são a fonte primária de informações para esta classe.
* **Principais Atributos:** `nomeCompleto`, `email`, `celular`. Esta classe também teria associações com outras classes, como `Endereco`, `Perfil` e `Credencial`.
* **Possíveis Métodos:** `salvar()`, `validarDados()`, `atualizarPerfil()`.

### Classe: `PessoaFisica` (herda de `Voluntario`)
* **Como Identifiquei:** A tela "Como você deseja se cadastrar?" cria uma clara divisão. O formulário específico para Pessoa Física solicita dados únicos.
* **Principais Atributos:** `cpf`, `dataNascimento`.

### Classe: `PessoaJuridica` (herda de `Voluntario`)
* **Como Identifiquei:** É a outra opção de cadastro, representando uma empresa ou organização voluntária, com seus próprios dados e regras de negócio.
* **Principais Atributos:** `cnpj`, `razaoSocial`, `nomeFantasia`.

### Classe: `Endereco`
* **Como Identifiquei:** A tela "Endereço" é dedicada exclusivamente a este conjunto de informações. Agrupar estes campos em uma classe própria torna o sistema mais organizado.
* **Principais Atributos:** `cep`, `rua`, `numero`, `complemento`, `bairro`, `cidade`, `estado`.
* **Possíveis Métodos:** `validarCep()`.

### Classe: `Perfil`
* **Como Identifiquei:** A tela "Seu Perfil" existe para coletar dados sobre as competências do voluntário. Separar estas informações dos dados de identificação é uma boa prática.
* **Principais Atributos:** `listaDeHabilidades`, `listaDeInteresses`.

### Classe: `Credencial`
* **Como Identifiquei:** As telas "Crie sua senha" e "Login" lidam diretamente com a autenticação do usuário. Separar as credenciais dos dados pessoais é uma prática de segurança padrão.
* **Principais Atributos:** `email` (login), `senhaCriptografada`.
* **Possíveis Métodos:** `autenticar(senha)`, `alterarSenha(novaSenha)`.

### Classe: `SolicitacaoAfiliação`
* **Como Identifiquei:** Todo o fluxo de cadastro representa uma "solicitação" que precisa ser analisada. A tela de "Sucesso" e, principalmente, o painel do administrador ("Solicitações Pendentes") confirmam a necessidade de uma classe para gerenciar o estado deste processo.
* **Principais Atributos:** `id`, `dataSolicitacao`, `status` (ex: "Pendente", "Aprovado", "Rejeitado"), `voluntarioAssociado`.


