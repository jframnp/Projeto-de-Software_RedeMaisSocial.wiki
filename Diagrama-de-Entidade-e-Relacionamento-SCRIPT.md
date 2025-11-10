# Modelo relacional + esquema de Banco de dados da sua aplicação

Este diagrama representa a fusão das classes identificadas nos dois principais cenários de uso da plataforma: **Solicitação de Afiliação (UC002)** e **Aprovação de Afiliação (UC003)**.


---


![Diagrama modelo entidade relacionamento](https://github.com/user-attachments/assets/9fddfd4d-62af-431f-beba-054e3d7fdc2e)
Esse é o diagrama MER que criamos em base dos diagramas anteriores.

Em seguida, o script para a construcao de banco de dados, correspondente ao MER

```sql
SET FOREIGN_KEY_CHECKS=0;
DROP TABLE IF EXISTS Recomendacao;
DROP TABLE IF EXISTS Vaga_Interesses;
DROP TABLE IF EXISTS Vaga_Habilidades;
DROP TABLE IF EXISTS Perfil_Habilidades;
DROP TABLE IF EXISTS Vaga;
DROP TABLE IF EXISTS Campanha;
DROP TABLE IF EXISTS RepresentanteONG;
DROP TABLE IF EXISTS ONG;
DROP TABLE IF EXISTS SolicitacaoAfiliacao;
DROP TABLE IF EXISTS ValidacaoAfiliacao;
DROP TABLE IF EXISTS Afiliacao;
DROP TABLE IF EXISTS Consentimento;
DROP TABLE IF EXISTS Termo;
DROP TABLE IF EXISTS ValidacaoEmail;
DROP TABLE IF EXISTS Perfil;
DROP TABLE IF EXISTS Candidato;
DROP TABLE IF EXISTS Formacao;
DROP TABLE IF EXISTS Identidade;
DROP TABLE IF EXISTS PessoaJuridica;
DROP TABLE IF EXISTS PessoaFisica;
DROP TABLE IF EXISTS InformacoesCorporativas;
DROP TABLE IF EXISTS RepresentantePlataforma;
DROP TABLE IF EXISTS Telefone;
DROP TABLE IF EXISTS Endereco;
DROP TABLE IF EXISTS InformacoesEntidade;
DROP TABLE IF EXISTS Interesse;
DROP TABLE IF EXISTS Habilidade;
DROP TABLE IF EXISTS Entidade;
SET FOREIGN_KEY_CHECKS=1;

CREATE TABLE Entidade (
    id_entidade INT AUTO_INCREMENT PRIMARY KEY,
    nome_completo VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE,
    tipo_entidade ENUM('PF', 'PJ') NOT NULL
);

CREATE TABLE InformacoesEntidade (
    id_informacao_entidade INT AUTO_INCREMENT PRIMARY KEY,
    entidade_id INT UNIQUE NOT NULL,
    FOREIGN KEY (entidade_id) REFERENCES Entidade(id_entidade) ON DELETE CASCADE
);

CREATE TABLE Endereco (
    id_endereco INT AUTO_INCREMENT PRIMARY KEY,
    informacao_entidade_id INT NOT NULL,
    cep VARCHAR(20),
    rua VARCHAR(255),
    numero VARCHAR(50),
    bairro VARCHAR(255),
    cidade VARCHAR(255),
    estado VARCHAR(100),
    FOREIGN KEY (informacao_entidade_id) REFERENCES InformacoesEntidade(id_informacao_entidade)
);

CREATE TABLE Telefone (
    id_telefone INT AUTO_INCREMENT PRIMARY KEY,
    informacao_entidade_id INT NOT NULL,
    tipo SMALLINT,
    numero VARCHAR(50),
    FOREIGN KEY (informacao_entidade_id) REFERENCES InformacoesEntidade(id_informacao_entidade)
);

CREATE TABLE Habilidade (
    id_habilidade INT AUTO_INCREMENT PRIMARY KEY,
    descricao TEXT NOT NULL,
    data DATE,
    status SMALLINT
);

CREATE TABLE Interesse (
    id_interesse INT AUTO_INCREMENT PRIMARY KEY,
    descricao TEXT NOT NULL,
    data DATE,
    status SMALLINT
);

CREATE TABLE Termo (
    id_termo INT AUTO_INCREMENT PRIMARY KEY,
    texto TEXT,
    versao VARCHAR(50) UNIQUE NOT NULL
);

CREATE TABLE InformacoesCorporativas (
    id_informacao_corporativa INT AUTO_INCREMENT PRIMARY KEY,
    razao_social VARCHAR(255) NOT NULL,
    nome_fantasia VARCHAR(255),
    representante_legal VARCHAR(255)
);

CREATE TABLE PessoaFisica (
    entidade_id INT PRIMARY KEY,
    cpf VARCHAR(11) UNIQUE NOT NULL,
    data_nascimento DATE,
    FOREIGN KEY (entidade_id) REFERENCES Entidade(id_entidade) ON DELETE CASCADE
);

CREATE TABLE PessoaJuridica (
    entidade_id INT PRIMARY KEY,
    cnpj VARCHAR(14) UNIQUE NOT NULL,
    informacao_corporativa_id INT UNIQUE,
    FOREIGN KEY (entidade_id) REFERENCES Entidade(id_entidade) ON DELETE CASCADE,
    FOREIGN KEY (informacao_corporativa_id) REFERENCES InformacoesCorporativas(id_informacao_corporativa)
);

CREATE TABLE Identidade (
    id_identidade INT AUTO_INCREMENT PRIMARY KEY,
    pessoa_fisica_id INT NOT NULL,
    sexo TINYINT,
    data_nascimento DATE,
    nacionalidade VARCHAR(100),
    profissao VARCHAR(255),
    FOREIGN KEY (pessoa_fisica_id) REFERENCES PessoaFisica(entidade_id)
);

CREATE TABLE Formacao (
    id_formacao INT AUTO_INCREMENT PRIMARY KEY,
    pessoa_fisica_id INT NOT NULL,
    tipo SMALLINT,
    curso VARCHAR(255),
    FOREIGN KEY (pessoa_fisica_id) REFERENCES PessoaFisica(entidade_id)
);

CREATE TABLE Candidato (
    id_candidato INT AUTO_INCREMENT PRIMARY KEY,
    pessoa_fisica_id INT UNIQUE NOT NULL,
    data_inicio_voluntariado DATE,
    data_cadastro DATETIME,
    detalhe_inicio INT,
    FOREIGN KEY (pessoa_fisica_id) REFERENCES PessoaFisica(entidade_id) ON DELETE CASCADE
);

CREATE TABLE Perfil (
    id_perfil INT AUTO_INCREMENT PRIMARY KEY,
    candidato_id INT UNIQUE NOT NULL,
    descricao_pessoal TEXT,
    data_atualizacao DATETIME,
    FOREIGN KEY (candidato_id) REFERENCES Candidato(id_candidato) ON DELETE CASCADE
);

CREATE TABLE Perfil_Habilidades (
    perfil_id INT NOT NULL,
    habilidade_id INT NOT NULL,
    PRIMARY KEY (perfil_id, habilidade_id),
    FOREIGN KEY (perfil_id) REFERENCES Perfil(id_perfil) ON DELETE CASCADE,
    FOREIGN KEY (habilidade_id) REFERENCES Habilidade(id_habilidade) ON DELETE CASCADE
);

CREATE TABLE ValidacaoEmail (
    id_validacao_email INT AUTO_INCREMENT PRIMARY KEY,
    candidato_id INT NOT NULL,
    codigo VARCHAR(100),
    status SMALLINT,
    enviado_em DATETIME,
    FOREIGN KEY (candidato_id) REFERENCES Candidato(id_candidato)
);

CREATE TABLE Afiliacao (
    id_afiliacao INT AUTO_INCREMENT PRIMARY KEY,
    candidato_id INT UNIQUE NOT NULL,
    data_afiliacao DATETIME,
    status SMALLINT,
    FOREIGN KEY (candidato_id) REFERENCES Candidato(id_candidato)
);

CREATE TABLE ValidacaoAfiliacao (
    id_validacao_afiliacao INT AUTO_INCREMENT PRIMARY KEY,
    afiliacao_id INT UNIQUE NOT NULL,
    link VARCHAR(512),
    status SMALLINT,
    FOREIGN KEY (afiliacao_id) REFERENCES Afiliacao(id_afiliacao)
);

CREATE TABLE Consentimento (
    id_consentimento INT AUTO_INCREMENT PRIMARY KEY,
    candidato_id INT NOT NULL,
    termo_id INT NOT NULL,
    data DATETIME,
    status SMALLINT,
    UNIQUE (candidato_id, termo_id),
    FOREIGN KEY (candidato_id) REFERENCES Candidato(id_candidato),
    FOREIGN KEY (termo_id) REFERENCES Termo(id_termo)
);

CREATE TABLE RepresentantePlataforma (
    id_representante INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL
);

CREATE TABLE SolicitacaoAfiliacao (
    id_solicitacao INT AUTO_INCREMENT PRIMARY KEY,
    entidade_id INT NOT NULL,
    representante_analise_id INT,
    data_solicitacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status_solicitacao VARCHAR(50) NOT NULL DEFAULT 'PENDENTE',
    data_decisao TIMESTAMP NULL,
    motivo_rejeicao TEXT NULL,
    FOREIGN KEY (entidade_id) REFERENCES Entidade(id_entidade),
    FOREIGN KEY (representante_analise_id) REFERENCES RepresentantePlataforma(id_representante)
);

CREATE TABLE ONG (
    id_ong INT AUTO_INCREMENT PRIMARY KEY,
    pessoa_juridica_id INT NOT NULL UNIQUE,
    missao TEXT,
    FOREIGN KEY (pessoa_juridica_id) REFERENCES PessoaJuridica(entidade_id)
);

CREATE TABLE RepresentanteONG (
    id_representante_ong INT AUTO_INCREMENT PRIMARY KEY,
    ong_id INT NOT NULL,
    nome VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    FOREIGN KEY (ong_id) REFERENCES ONG(id_ong)
);

CREATE TABLE Campanha (
    id_campanha INT AUTO_INCREMENT PRIMARY KEY,
    ong_id INT NOT NULL,
    titulo VARCHAR(255) NOT NULL,
    descricao TEXT,
    data_inicio DATE,
    data_fim DATE,
    FOREIGN KEY (ong_id) REFERENCES ONG(id_ong)
);

CREATE TABLE Vaga (
    id_vaga INT AUTO_INCREMENT PRIMARY KEY,
    campanha_id INT NOT NULL,
    descricao TEXT,
    quantidade INT,
    localizacao VARCHAR(255),
    FOREIGN KEY (campanha_id) REFERENCES Campanha(id_campanha)
);

CREATE TABLE Vaga_Habilidades (
    vaga_id INT NOT NULL,
    habilidade_id INT NOT NULL,
    PRIMARY KEY (vaga_id, habilidade_id),
    FOREIGN KEY (vaga_id) REFERENCES Vaga(id_vaga) ON DELETE CASCADE,
    FOREIGN KEY (habilidade_id) REFERENCES Habilidade(id_habilidade) ON DELETE CASCADE
);

CREATE TABLE Vaga_Interesses (
    vaga_id INT NOT NULL,
    interesse_id INT NOT NULL,
    PRIMARY KEY (vaga_id, interesse_id),
    FOREIGN KEY (vaga_id) REFERENCES Vaga(id_vaga) ON DELETE CASCADE,
    FOREIGN KEY (interesse_id) REFERENCES Interesse(id_interesse) ON DELETE CASCADE
);

CREATE TABLE Recomendacao (
    id_recomendacao INT AUTO_INCREMENT PRIMARY KEY,
    candidato_id INT NOT NULL,
    vaga_id INT NOT NULL,
    data_recomendacao DATETIME,
    status_recomendacao VARCHAR(50),
    percentual_recomendacao FLOAT,
    FOREIGN KEY (candidato_id) REFERENCES Candidato(id_candidato),
    FOREIGN KEY (vaga_id) REFERENCES Vaga(id_vaga)
);
```