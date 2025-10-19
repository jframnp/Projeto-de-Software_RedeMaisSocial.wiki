# Classes Candidatas: Aprovação de Afiliação e Recomendação (Caso 2)
Esta seção documenta as classes candidatas que modelam o **processo completo** do Caso 2:

---

* **Classe: `RepresentantePlataforma` (ou `RepresentanteRS`)**
    * **Atributos:** `id`, `nome`.
    * **Métodos:** `login()`, `logout()`, `visualizarSolicitacoes()`, `analisar(SolicitacaoAfiliação)`.

* **Classe: `SolicitacaoAfiliação`**
    * **Atributos:** `id`, `dataSolicitacao`, `status` (Pendente, Aprovado, Rejeitado), `motivoRejeicao` 
    * **Métodos:** `aprovar()`, `rejeitar()`.

* **Classe: `Entidade` (Abstrata - Reutilizada do Cenário 1)**
    * **Subclasses:** `PessoaFisica`, `PessoaJuridica`.

* **Classes: `PessoaFisica` e `PessoaJuridica` (Reutilizadas)**

* **Classe: `Certidao`**
    * **Atributos:** `nomeDocumento`, `urlArquivo`.

* **Classe: `Credencial` (Reutilizada do Cenário 1)**
    * **Atributos:** `email`, `senhaCriptografada`.

* **Classe: `Voluntario`**
    * **Atributos:** `id`, `dataInicio` (data que foi aprovado).

* **Classe: `ONG`**
    * **Atributos:** `id`, `missao`, `areaDeAtuacao`.
    * **Métodos:** `criarCampanha()`, `gerenciarVagas()`.

* **Classe: `Campanha`**
    * **Atributos:** `id`, `titulo`, `descricao`, `dataInicio`, `dataFim`.

* **Classe: `Vaga`**
    * **Atributos:** `id`, `descricao`, `quantidade`, `localizacao`.

* **Classes: `Perfil`, `Habilidade`, `Interesse` (Reutilizadas)**

* **Classe: `Recomendacao`**
    * **Atributos:** `id`, `dataRecomendacao`, `status` (Enviada, Aceita, Recusada).
