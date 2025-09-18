# Classes Candidatas: Aprovação de Afiliação (UC003)

Esta seção documenta as classes de software candidatas identificadas a partir do protótipo do painel administrativo.

---

### Classe: `RepresentanteRS`
* **Principais Atributos:** `id`, `nome`, `credencial` (que conteria o email e a senha).
* **Possíveis Métodos:** `login()`, `logout()`, `visualizarSolicitacoes()`.

### Classe: `SolicitacaoAfiliação`
* **Principais Atributos:** `id`, `candidato` (um objeto que pode ser do tipo `Voluntario` ou `ONG`), `status` (ex: "Pendente", "Aprovado", "Rejeitado"), `dataSolicitacao`.
* **Possíveis Métodos:** `aprovar()`, `rejeitar()`.

### Classe: `Voluntario` (Reutilizada do Cenário 1)
* **Como Identifiquei:** A tela de detalhes expandidos para um "Voluntário" exibe todos os atributos que seriam armazenados nesta classe.
* **Principais Atributos:** `nome`, `telefone`, `sexo`, `dataDeNascimento`, `nacionalidade`, `endereco`, `profissao`, `perfil`, `interesses`, `habilidades`.

### Classe: `ONG`
* **Principais Atributos:** `nome`, `telefone`, `nomeDoResponsavel`, `areaDeAtuacao`, `listaDeCertidoes`.
* **Possíveis Métodos:** `verificarCertidoes()`.

### Classe: `Certidao`
* **Principais Atributos:** `nomeDocumento`, `linkParaArquivo`.

### Classe: `Credencial` (Reutilizada do Cenário 1)
* **Principais Atributos:** `email`, `senhaCriptografada`.
* **Possíveis Métodos:** `autenticar(senha)`.