## Arquivos principais

- `hello.js`: funcao principal de saudacao.
- `test.js`: teste automatizado executado pela pipeline.
- `package.json`: metadados e script de teste.
- `.github/workflows/ci.yml`: configuracao do GitHub Actions.

## Como executar localmente

No PowerShell do Windows:

```powershell
cd C:\Users\caio.marques\Desktop\Gerencias_de_Software\Projeto
npm.cmd install
npm.cmd test
```

No GitHub Actions, Linux, macOS ou Prompt de Comando:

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
