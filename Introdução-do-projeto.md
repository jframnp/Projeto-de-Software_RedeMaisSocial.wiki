# Introdução ao Projeto: Rede Mais Social

## 1. Objetivo Principal

[cite_start]O projeto da **Rede Mais Social** tem como objetivo principal especificar e descrever os requisitos de uma plataforma digital focada na **afiliação de Voluntários e ONGs**[cite: 2]. [cite_start]Este documento serve como guia para o comportamento externo do sistema, detalhando suas funcionalidades, regras e restrições de projeto[cite: 11, 12].

A plataforma visa criar um ecossistema onde voluntários possam se conectar com Organizações Não Governamentais (ONGs) de forma estruturada e segura.

---

## 2. O Modelo de Negócio

A plataforma se concentra em dois processos de afiliação centrais, que representam o coração do negócio:

* [cite_start]**Afiliação de Voluntários:** Indivíduos ou empresas (pessoas físicas e jurídicas) podem solicitar afiliação à rede[cite: 25]. [cite_start]O sistema avalia o cadastro e, após a aprovação, especifica o perfil do voluntário para recomendar ONGs parceiras compatíveis[cite: 30, 32, 33].
* [cite_start]**Afiliação de ONGs:** Organizações Não Governamentais também passam por um processo de solicitação e avaliação de afiliação[cite: 37, 38]. [cite_start]A avaliação pode utilizar fontes de dados como redes sociais e dados governamentais abertos[cite: 40, 41]. [cite_start]Uma vez aprovada, a ONG pode definir suas necessidades e a capacidade de voluntários que procura[cite: 45, 47].

---

## 3. Principais Atores

O sistema é projetado para a interação dos seguintes atores:

* [cite_start]**Voluntários (Pessoas Físicas ou Jurídicas):** O ator principal que busca se conectar com causas sociais através da plataforma[cite: 56, 61].
* [cite_start]**ONGs (Organizações Não Governamentais):** Entidades que buscam voluntários qualificados para suas campanhas e projetos[cite: 14, 59].
* [cite_start]**Representante da Rede Mais Social:** O ator interno da plataforma, responsável por analisar e aprovar (ou rejeitar) as solicitações de afiliação tanto de voluntários quanto de ONGs[cite: 76].

---

## 4. Funcionalidades Chave

Para garantir a segurança e a eficácia do processo, o sistema se baseia em regras de negócio importantes:

* [cite_start]**Validação de Cadastro:** As contas só são criadas após a validação do e-mail do solicitante, cujo link de verificação é válido por 24 horas[cite: 51].
* [cite_start]**Verificação de Elegibilidade:** O sistema impõe regras de conformidade, exigindo que voluntários pessoas físicas não possuam antecedentes criminais[cite: 51]. [cite_start]Pessoas jurídicas e ONGs, por sua vez, devem entregar certidões negativas de probidade administrativa e ineligibilidade[cite: 51].

---

## 5. Premissas e Restrições Técnicas

O desenvolvimento do projeto está sujeito às seguintes restrições técnicas e de design:

* [cite_start]**Modelagem:** O sistema deve ser modelado utilizando a linguagem de modelagem UML (Unified Modeling Language), seguindo os princípios do paradigma orientado a objetos[cite: 96].
* [cite_start]**Implementação:** A linguagem de programação definida para o desenvolvimento do sistema é o **Java, versão 8**[cite: 98].