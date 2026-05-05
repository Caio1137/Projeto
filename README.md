# meu-projeto-ci

Meu primeiro pipeline de CI.

Este projeto foi criado para a atividade pratica de Build, Automacao e Integracao Continua. A pipeline usa GitHub Actions para instalar dependencias e executar os testes automaticamente a cada `push` ou `pull_request` na branch `main`.

## Arquivos principais

- `hello.js`: funcao principal de saudacao.
- `test.js`: teste automatizado executado pela pipeline.
- `package.json`: metadados e script de teste.
- `.github/workflows/ci.yml`: configuracao do GitHub Actions.

## Como executar localmente

```bash
npm install
npm test
```

## Pipeline

O workflow configurado executa:

1. Checkout do codigo.
2. Configuracao do Node.js 18.
3. Instalacao de dependencias.
4. Execucao dos testes com `npm test`.

## Entrega

O documento com evidencias de falha e sucesso da pipeline esta em `docs/Documento_Entrega.pdf`.
