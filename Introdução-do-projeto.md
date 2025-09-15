# Introdução ao Projeto: Rede Mais Social

## 1. Objetivo Principal

O projeto da **Rede Mais Social** tem como objetivo principal especificar e descrever os requisitos de uma plataforma digital focada na **afiliação de Voluntários e ONGs**.Este documento serve como guia para o comportamento externo do sistema, detalhando suas funcionalidades, regras e restrições de projeto.

A plataforma visa criar um ecossistema onde voluntários possam se conectar com Organizações Não Governamentais (ONGs) de forma estruturada e segura.

<img width="500" height="500" alt="Gemini_Generated_Image_m98nw4m98nw4m98n-removebg-preview" src="https://github.com/user-attachments/assets/f5e0052e-5e5a-444f-99e2-177ae9085a9f" />

---

## 2. O Modelo de Negócio

A plataforma se concentra em dois processos de afiliação centrais, que representam o coração do negócio:

* **Afiliação de Voluntários:** Indivíduos ou empresas (pessoas físicas e jurídicas) podem solicitar afiliação à rede.O sistema avalia o cadastro e, após a aprovação, especifica o perfil do voluntário para recomendar ONGs parceiras compatíveis.
* **Afiliação de ONGs:** Organizações Não Governamentais também passam por um processo de solicitação e avaliação de afiliação.A avaliação pode utilizar fontes de dados como redes sociais e dados governamentais abertos.Uma vez aprovada, a ONG pode definir suas necessidades e a capacidade de voluntários que procura.

---

## 3. Principais Atores

O sistema é projetado para a interação dos seguintes atores:

* **Voluntários (Pessoas Físicas ou Jurídicas):** O ator principal que busca se conectar com causas sociais através da plataforma.
* **ONGs (Organizações Não Governamentais):** Entidades que buscam voluntários qualificados para suas campanhas e projetos.
* **Representante da Rede Mais Social:** O ator interno da plataforma, responsável por analisar e aprovar (ou rejeitar) as solicitações de afiliação tanto de voluntários quanto de ONGs.

---

## 4. Funcionalidades Chave

Para garantir a segurança e a eficácia do processo, o sistema se baseia em regras de negócio importantes:

* **Validação de Cadastro:** As contas só são criadas após a validação do e-mail do solicitante, cujo link de verificação é válido por 24 horas.
* **Verificação de Elegibilidade:** O sistema impõe regras de conformidade, exigindo que voluntários pessoas físicas não possuam antecedentes criminais.Pessoas jurídicas e ONGs, por sua vez, devem entregar certidões negativas de probidade administrativa e ineligibilidade.

