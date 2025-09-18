# Classes Candidatas: Aprovação de Afiliação (UC003)

Esta seção documenta as classes de software candidatas identificadas a partir do protótipo do painel administrativo.

---

### Classe: `RepresentanteRS`
* **Como Identifiquei:** A tela "Faça login como administrador" define claramente a existência de um ator administrador. Esta classe representa esse usuário logado.
* **Principais Atributos:** `id`, `nome`, `credencial` (que conteria o email e a senha).
* **Possíveis Métodos:** `login()`, `logout()`, `visualizarSolicitacoes()`.

### Classe: `SolicitacaoAfiliação`
* **Como Identifiquei:** Esta é a classe central do cenário. A tela do painel exibe uma lista de solicitações pendentes. Cada linha daquela lista (seja de ONG ou Voluntário) é um objeto desta classe. Os ícones de aprovar e rejeitar são ações diretas sobre esses objetos.
* **Principais Atributos:** `id`, `candidato` (um objeto que pode ser do tipo `Voluntario` ou `ONG`), `status` (ex: "Pendente", "Aprovado", "Rejeitado"), `dataSolicitacao`.
* **Possíveis Métodos:** `aprovar()`, `rejeitar()`.

### Classe: `Voluntario` (Reutilizada do Cenário 1)
* **Como Identifiquei:** A tela de detalhes expandidos para um "Voluntário" exibe todos os atributos que seriam armazenados nesta classe.
* **Principais Atributos:** `nome`, `telefone`, `sexo`, `dataDeNascimento`, `nacionalidade`, `endereco`, `profissao`, `perfil`, `interesses`, `habilidades`.

### Classe: `ONG`
* **Como Identifiquei:** O painel permite filtrar por "Ongs" e a tela de detalhes expandidos mostra os dados específicos de uma ONG candidata.
* **Principais Atributos:** `nome`, `telefone`, `nomeDoResponsavel`, `areaDeAtuacao`, `listaDeCertidoes`.
* **Possíveis Métodos:** `verificarCertidoes()`.

### Classe: `Certidao`
* **Como Identifiquei:** Na tela de detalhes da ONG, a seção "CERTIDÕES" mostra múltiplos documentos (Certidão 1, Certidão 2). Isso sugere a necessidade de uma classe para representar cada documento individualmente.
* **Principais Atributos:** `nomeDocumento`, `linkParaArquivo`.

### Classe: `Credencial` (Reutilizada do Cenário 1)
* **Como Identifiquei:** A tela de login do administrador pede "EMAIL" e "SENHA", que são os atributos desta classe, confirmando sua reutilização para diferentes tipos de usuários.
* **Principais Atributos:** `email`, `senhaCriptografada`.
* **Possíveis Métodos:** `autenticar(senha)`.