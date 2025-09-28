# Diagrama de Classes: Aprovação de Afiliação (UC003)

Este diagrama de classes foca nas entidades e interações do fluxo de **aprovação de uma solicitação de afiliação** pelo administrador do sistema. Ele destaca a classe que representa o administrador e como ela se relaciona com as solicitações pendentes.

---

## Diagrama Visual

![Diagrama de Classes do Cenário 2](https://github.com/user-attachments/assets/8ad08771-cc8e-408c-add2-c1799d7c8ddd)


---

## Detalhamento das Classes

* **`RepresentanteRS`**: Representa o administrador logado no sistema, responsável por analisar e gerenciar as solicitações. É o ator principal deste fluxo.
* **`SolicitacaoAfiliação`**: É a classe central deste cenário, representando cada cadastro pendente. O administrador interage diretamente com os objetos desta classe para aprovar ou rejeitar um candidato.
* **`Voluntario` e `ONG`**: Classes que representam os tipos de candidatos. Os dados contidos nestas classes são lidos pelo `RepresentanteRS` durante a análise da `SolicitacaoAfiliação`.