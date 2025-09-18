## Cenário 1: Solicitação de Afiliação (Fluxo do Voluntário)

Classes identificadas a partir das telas de cadastro do voluntário.

### Classe: `Voluntario`
* **Principais Atributos:** `nomeCompleto`, `email`, `celular`. Esta classe também teria associações com outras classes, como `Endereco`, `Perfil` e `Credencial`.
* **Possíveis Métodos:** `salvar()`, `validarDados()`, `atualizarPerfil()`.

### Classe: `PessoaFisica` (herda de `Voluntario`)
* **Principais Atributos:** `cpf`, `dataNascimento`.

### Classe: `PessoaJuridica` (herda de `Voluntario`)
* **Principais Atributos:** `cnpj`, `razaoSocial`, `nomeFantasia`.

### Classe: `Endereco`
* **Principais Atributos:** `cep`, `rua`, `numero`, `complemento`, `bairro`, `cidade`, `estado`.
* **Possíveis Métodos:** `validarCep()`.

### Classe: `Perfil`
* **Principais Atributos:** `listaDeHabilidades`, `listaDeInteresses`.

### Classe: `Credencial`
* **Principais Atributos:** `email` (login), `senhaCriptografada`.
* **Possíveis Métodos:** `autenticar(senha)`, `alterarSenha(novaSenha)`.

### Classe: `SolicitacaoAfiliação`
* **Principais Atributos:** `id`, `dataSolicitacao`, `status` (ex: "Pendente", "Aprovado", "Rejeitado"), `voluntarioAssociado`.


