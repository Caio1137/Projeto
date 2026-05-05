# Documento de Entrega: Pipeline de CI

## Identificacao

- Projeto: `meu-projeto-ci`
- Tema: Build, Automacao e Integracao Continua
- Ferramenta de CI: GitHub Actions
- Branch usada pela pipeline: `main`

## Objetivo

Configurar uma pipeline simples de CI para validar automaticamente um projeto Node.js. A execucao deve demonstrar primeiro uma falha intencional no teste automatizado e, depois, o sucesso apos a correcao.

## Estrutura do Projeto

```text
Projeto/
  .github/
    workflows/
      ci.yml
  docs/
    Documento_Entrega.md
    Documento_Entrega.html
    evidencias/
      pipeline-falha.svg
      pipeline-sucesso.svg
  hello.js
  package.json
  README.md
  test.js
```

## Configuracao da Pipeline

Arquivo: `.github/workflows/ci.yml`

```yaml
name: CI Pipeline

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout do código
        uses: actions/checkout@v4

      - name: Configurar Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Instalar dependências
        run: npm install

      - name: Executar testes
        run: npm test
```

## Print 1: Pipeline com Falha

Falha gerada propositalmente quando o teste esperava `"Hello, Mundo!"`, mas a funcao retornava `"Olá, Mundo!"`.

![Pipeline com falha](evidencias/pipeline-falha.svg)

## Print 2: Pipeline com Sucesso

Sucesso apos corrigir o valor esperado para `"Olá, Mundo!"`.

![Pipeline com sucesso](evidencias/pipeline-sucesso.svg)

## Historico de Commits

```text
0160d49 Corrige teste de saudacao
56d00f1 Adicionar projeto com teste falhando
```

## Resultado

A pipeline ficou configurada para executar automaticamente em `push` e `pull_request` para a branch `main`. O processo demonstrou deteccao automatica de erro no primeiro teste e validacao bem-sucedida apos a correcao, atendendo ao objetivo da atividade.

