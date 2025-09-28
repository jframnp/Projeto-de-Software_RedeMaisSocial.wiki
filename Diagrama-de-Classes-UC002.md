# Diagrama de Classes: Solicitação de Afiliação (UC002)

Este diagrama de classes foca exclusivamente nas entidades e estruturas de dados necessárias para o fluxo de **cadastro de um novo voluntário**. Ele detalha os atributos e métodos das classes que representam o candidato e as informações fornecidas por ele durante o processo.

---

## Diagrama Visual

![Diagrama de Classes do Cenário 1](https://github.com/user-attachments/assets/3e5c2097-0be7-4ee5-b63d-38537e6c6d12)

---

## Detalhamento das Classes

* **`Voluntario`**: Classe principal que armazena dados comuns a todos os candidatos, como nome e e-mail.
* **`PessoaFisica` e `PessoaJuridica`**: Classes que herdam de `Voluntario` para especializar o cadastro com campos únicos, como `CPF` e `CNPJ`, respectivamente.
* **`Endereco`, `Perfil`, `Credencial`**: Classes que compõem o `Voluntario`, organizando de forma modular as informações de endereço, habilidades e dados de login.
* **`SolicitacaoAfiliação`**: Modela o processo de cadastro como um todo, guardando o status (ex: "Pendente") e os dados do candidato associado.