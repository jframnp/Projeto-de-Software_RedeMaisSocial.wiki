## Cenário 1: Solicitação de Afiliação (Fluxo do Voluntário)

Lista de classes candidatas identificadas a partir dos requisitos de negócio (PDF) e do feedback da professora, focando nos conceitos de domínio.

* **Classe: `Entidade` (Abstrata)**
    * **Atributos:** `email`, `celular`.

* **Classe: `PessoaFisica` (herda de `Entidade`)**
    * **Atributos:** `nomeCompleto`, `cpf`, `dataNascimento`.

* **Classe: `PessoaJuridica` (herda de `Entidade`)**
    * **Atributos:** `cnpj`, `razaoSocial`, `nomeFantasia`.

* **Classe: `Certidao`**
    * **Atributos:** `tipoCertidao` (string), `dataEmissao`, `dataValidade`, `orgaoEmissor`.

* **Classe: `ComprovanteDocumental`**
    * **Atributos:** `nomeArquivo`, `tipoArquivo` (MIME type), `urlArquivo` (ou `dadosBinarios`).

* **Classe: `SolicitacaoAfiliação`**
    * **Atributos:** `id`, `dataSolicitacao`, `status` ("Pendente", "Aprovado", "Rejeitado")..

* **Classe: `Termo`**
    * **Atributos:** `id`, `versao`, `titulo`, `textoCompleto`, `ativo` (boolean).

* **Classe: `ItemTermo`**
    * **Atributos:** `id`, `descricao`, `obrigatorio` (boolean).

* **Classe: `Aceite`**
    * **Atributos:** `id`, `dataAceite`, `ipOrigem`.

* **Classe: `ItemAceite`**
    * **Atributos:** `aceito` (boolean).

* **Classe: `Endereco`**
    * **Atributos:** `cep`, `rua`, `numero`, `complemento`, `bairro`, `cidade`, `estado`.
    * **Métodos:** `validarCep()`.

* **Classe: `Perfil`**
    * **Atributos:** `descricaoPessoal` (string)..

* **Classe: `Habilidade`**
    * **Atributos:** `id`, `nome`, `descricao`.

* **Classe: `Interesse`**
    * **Atributos:** `id`, `nome`.

* **Classe: `Credencial`**
    * **Atributos:** `login` (email), `senhaCriptografada`.
    * **Métodos:** `autenticar(senha)`, `alterarSenha(novaSenha)`.


