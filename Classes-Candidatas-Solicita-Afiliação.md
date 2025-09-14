# Análise de Classes Candidatas a Partir do Protótipo Figma

## Como a Análise Foi Feita (A Metodologia)

A identificação das classes candidatas foi realizada a partir de uma análise visual das telas do protótipo no Figma, seguindo técnicas de Análise e Design Orientado a Objetos:

1.  **Identificação de Substantivos:** Foram identificados os principais conceitos e entidades ("substantivos") presentes nas telas, como `Voluntário`, `Endereço`, `Solicitação`, etc. Estes são os candidatos primários a se tornarem classes.
2.  **Agrupamento de Atributos:** Campos de formulário e informações relacionadas foram agrupados logicamente. Por exemplo, todos os campos da tela "Endereço" (`CEP`, `Rua`, `Cidade`) se tornaram atributos da classe `Endereco`.
3.  **Identificação de Ações:** Os botões e ações do usuário nas telas (ex: "Salvar", "Aprovar") foram mapeados para possíveis métodos que as classes poderiam ter (ex: `salvar()`, `aprovar()`).
4.  **Modelagem do Mundo Real:** A estrutura busca refletir as entidades do mundo real e suas relações, garantindo um modelo de software coeso e organizado.

---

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

---

## Cenário 2: Aprovação de Afiliação (Fluxo do Administrador)

Classes identificadas a partir das telas do painel administrativo.

### Classe: `RepresentanteRS`
* **Como Identifiquei:** Representa o usuário administrador que utiliza a tela de "Login" e acessa o painel de "Solicitações Pendentes". Ele é o ator que executa as ações de aprovação e rejeição.
* **Principais Atributos:** `id`, `nome`, `credencial` (reutilizando a classe `Credencial`).
* **Possíveis Métodos:** `aprovarSolicitacao(solicitacao)`, `rejeitarSolicitacao(solicitacao)`.

### Classe: `SolicitacaoAfiliação` (Reutilizada e Detalhada)
* **Como Identifiquei:** A tela do painel do administrador exibe uma lista de objetos desta classe. A tela de "Detalhes da Solicitação" mostra os dados de um único objeto `SolicitacaoAfiliação` para análise.
* **Principais Atributos:** (os mesmos do cenário anterior).
* **Possíveis Métodos:** `aprovar(representante)`, `rejeitar(representante, motivo)`. Os botões "Aprovar" e "Rejeitar" na interface seriam a forma de invocar estes métodos.

### Classe: `ONG`
* **Como Identifiquei:** Embora o protótipo não mostre o cadastro de ONGs, o objetivo final do projeto (descrito no PDF) é conectar voluntários a elas. A tela de aprovação é o ponto onde o `RepresentanteRS` poderia realizar essa conexão. A ONG é um conceito fundamental para o negócio.
* **Principais Atributos:** `nome`, `cnpj`, `areaDeAtuacao`, `endereco`, `necessidadesDeVoluntarios`.
* **Possíveis Métodos:** `adicionarVoluntario(voluntario)`.
