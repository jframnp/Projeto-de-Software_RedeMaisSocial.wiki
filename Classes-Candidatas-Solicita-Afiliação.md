## Cenário 1: Solicitação de Afiliação (Fluxo do Voluntário)

Lista de classes candidatas identificadas a partir dos requisitos de negócio (PDF) e do feedback da professora, focando nos conceitos de domínio.

* **Classe: `Entidade` (Abstrata)**
    * **Descrição:** Classe base para qualquer indivíduo ou organização que interage com o sistema.
    * **Atributos:** `email`, `celular`.
    * **Associações:** Possui 1 `Endereco`, 1 `Credencial`, 1 `Perfil` e 1+ `SolicitacaoAfiliação`.

* **Classe: `PessoaFisica` (herda de `Entidade`)**
    * **Descrição:** Representa um voluntário individual (pessoa física).
    * **Atributos:** `nomeCompleto`, `cpf`, `dataNascimento`.

* **Classe: `PessoaJuridica` (herda de `Entidade`)**
    * **Descrição:** Representa uma organização ou empresa voluntária (pessoa jurídica).
    * **Atributos:** `cnpj`, `razaoSocial`, `nomeFantasia`.
    * **Associações:** Possui 1+ `Certidao`.

* **Classe: `Certidao`**
    * **Descrição:** Representa uma certidão oficial exigida (ex: Certidão Negativa de Débitos, Comprovante de CNPJ).
    * **Atributos:** `tipoCertidao` (string), `dataEmissao`, `dataValidade`, `orgaoEmissor`.
    * **Associações:** Possui 1+ `ComprovanteDocumental`.

* **Classe: `ComprovanteDocumental`**
    * **Descrição:** O arquivo digital (PDF, imagem) da certidão enviada pela `PessoaJuridica`.
    * **Atributos:** `nomeArquivo`, `tipoArquivo` (MIME type), `urlArquivo` (ou `dadosBinarios`).

* **Classe: `SolicitacaoAfiliação`**
    * **Descrição:** Modela a solicitação formal de um voluntário para se juntar à plataforma, conforme o processo "Solicita Afiliação".
    * **Atributos:** `id`, `dataSolicitacao`, `status` ("Pendente", "Aprovado", "Rejeitado").
    * **Associações:** Solicitada por 1 `Entidade` e associada a 1 `Aceite`.

* **Classe: `Termo`**
    * **Descrição:** Representa o "Termo de Adesão" ou "Termos de Serviço" que a entidade deve aceitar para se afiliar.
    * **Atributos:** `id`, `versao`, `titulo`, `textoCompleto`, `ativo` (boolean).
    * **Associações:** Possui 1+ `ItemTermo`.

* **Classe: `ItemTermo`**
    * **Descrição:** Uma cláusula ou item específico dentro do `Termo` que pode requerer aceite individual.
    * **Atributos:** `id`, `descricao`, `obrigatorio` (boolean).

* **Classe: `Aceite`**
    * **Descrição:** O registro que comprova que uma `Entidade` aceitou um `Termo` em uma data específica.
    * **Atributos:** `id`, `dataAceite`, `ipOrigem`.
    * **Associações:** Realizado por 1 `Entidade` e refere-se a 1 `Termo`.

* **Classe: `ItemAceite`**
    * **Descrição:** O registro específico de aceite (ou não) de um `ItemTermo`.
    * **Atributos:** `aceito` (boolean).
    * **Associações:** Refere-se a 1 `ItemTermo` e pertence a 1 `Aceite`.

* **Classe: `Endereco`**
    * **Descrição:** Armazena os dados de localização da `Entidade`.
    * **Atributos:** `cep`, `rua`, `numero`, `complemento`, `bairro`, `cidade`, `estado`.
    * **Métodos:** `validarCep()`.

* **Classe: `Perfil`**
    * **Descrição:** Modela o "Perfil do Voluntário", conforme o processo "Especifica Perfil do Voluntário".
    * **Atributos:** `descricaoPessoal` (string).
    * **Associações:** Possui 0+ `Habilidade` e 0+ `Interesse`.

* **Classe: `Habilidade`**
    * **Descrição:** Uma habilidade específica que o voluntário pode cadastrar (ex: "Cozinhar", "Programação").
    * **Atributos:** `id`, `nome`, `descricao`.

* **Classe: `Interesse`**
    * **Descrição:** Uma área de atuação de interesse do voluntário (ex: "Causas Animais", "Educação").
    * **Atributos:** `id`, `nome`.

* **Classe: `Credencial`**
    * **Descrição:** Classe de implementação (separada do domínio) para gerenciar a autenticação e segurança.
    * **Atributos:** `login` (email), `senhaCriptografada`.
    * **Métodos:** `autenticar(senha)`, `alterarSenha(novaSenha)`.


