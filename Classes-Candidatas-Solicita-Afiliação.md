# Classes Candidatas: Solicita Afiliação (UC002)

Esta seção documenta as classes de software candidatas identificadas para o cenário de solicitação de afiliação.

### `Voluntario`
* **Descrição:** Classe central que representa a pessoa ou entidade que está se candidatando.
* **Atributos Principais:** `nome`, `email`, `sexo`, `dataNascimento`, `profissao`.

### `PessoaFisica` (herda de `Voluntario`)
* [cite_start]**Descrição:** Especialização para voluntários pessoa física, sujeita a regras específicas como a de antecedentes criminais[cite: 51].
* **Atributos Principais:** `CPF`.

### `PessoaJuridica` (herda de `Voluntario`)
* [cite_start]**Descrição:** Especialização para voluntários pessoa jurídica, que devem entregar certidões negativas[cite: 51].
* **Atributos Principais:** `CNPJ`, `representanteLegal`.

**(Continue para as outras classes: `SolicitacaoAfiliação`, `Endereco`, `PerfilVoluntario`, `CertidaoNegativa`)**