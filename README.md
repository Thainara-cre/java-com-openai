# Java + OpenAI

Projeto de estudo em Java para explorar integração com modelos da OpenAI e processamento de texto, incluindo contagem de tokens, análise de sentimentos, categorização e geração de conteúdo.

## O que o projeto demonstra

- integração de uma aplicação Java com a API da OpenAI
- leitura segura da chave da API por variável de ambiente
- criação de mensagens de sistema e usuário para chat completions
- contagem de tokens com JTokkit
- exercícios de análise de sentimentos e classificação de conteúdo
- processamento de arquivos de avaliações e listas de compras presentes em `src/main/resources`

## Tecnologias

- Java 23
- Maven
- OpenAI GPT-3 Java Service `0.18.2`
- JTokkit `0.5.1`

## Estrutura principal

```text
src/main/java/br/com/
├── AnaliseDeSentimentos.java
├── CategorizadorDeProdutos.java
├── ContadorDeTokens.java
├── IdentificaPerfil.java
└── TestaIntegracao.java
```

Os arquivos em `src/main/resources` são utilizados como dados de apoio para os exercícios do projeto.

## Pré-requisitos

- JDK 23
- Maven
- uma chave de API da OpenAI para os exemplos que realizam chamadas externas

## Configuração da chave

A aplicação lê a credencial pela variável de ambiente `OPENAI_API_KEY`. **Não coloque a chave diretamente no código nem faça commit dela.**

Linux/macOS:

```bash
export OPENAI_API_KEY="sua-chave"
```

Windows PowerShell:

```powershell
$env:OPENAI_API_KEY="sua-chave"
```

## Build

```bash
mvn clean package
```

Depois do build, os exemplos podem ser executados pela IDE a partir das classes com método `main`.

## Exemplo de integração

`TestaIntegracao.java` cria uma conversa com mensagens de sistema e usuário e envia a requisição usando a chave obtida de `OPENAI_API_KEY`.

## Segurança

- chaves e tokens não são versionados
- credenciais devem ser fornecidas apenas por variáveis de ambiente ou mecanismos equivalentes
- nunca publique uma chave real em exemplos, logs ou screenshots

## Objetivo

Este repositório faz parte dos meus estudos sobre integração entre aplicações Java e recursos de Inteligência Artificial, com foco em compreender consumo de APIs, prompts, tokens e processamento de texto.

## Autora

**Thainara da Silva Gomes**  
Portfólio: https://thainara-cre.github.io/
