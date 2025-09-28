# Diagrama de Classes Consolidado

Este diagrama representa a fusão das classes identificadas nos dois principais cenários de uso da plataforma: **Solicitação de Afiliação (UC002)** e **Aprovação de Afiliação (UC003)**. O objetivo é criar um modelo de domínio coeso que sirva de base para o desenvolvimento do sistema.

A estrutura foi projetada para ser extensível e organizada, utilizando herança para especializar os tipos de voluntários e compondo objetos para representar conceitos como `Endereco` e `Perfil`.

---

## Diagrama Visual Completo

O diagrama abaixo ilustra todas as classes do sistema e como elas se relacionam.

![Diagrama de Classes Consolidado](https://github.com/user-attachments/assets/8b122b8a-6439-4514-bcd1-62f75669d0e1)



---

## Detalhamento das Classes Principais

* **`Voluntario`**: É a classe central que armazena os dados comuns a todos os tipos de candidatos.
    * **`PessoaFisica` e `PessoaJuridica`**: Herdam de `Voluntario`, adicionando atributos específicos como `CPF` e `CNPJ`, respectivamente.
* **`SolicitacaoAfiliação`**: Modela o processo de cadastro, armazenando o status e os dados do candidato associado. É o objeto principal no fluxo de aprovação.
* **`RepresentanteRS`**: Representa o administrador do sistema, sendo o ator responsável por interagir com as solicitações pendentes.
* **`ONG`**: Uma entidade fundamental no sistema, que será recomendada aos voluntários após a aprovação.

Para uma análise detalhada das classes de cada cenário específico, consulte as páginas abaixo:
* [Classes Candidatas - Solicita Afiliação](Classes-Candidatas-Solicita-Afiliação)
* [Classes Candidatas - Aprova Afiliação](Classes-Candidatas-Aprova-Afiliação)