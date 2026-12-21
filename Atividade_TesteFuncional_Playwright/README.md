# Testes Funcionais com Playwright

Projeto acadêmico de testes funcionais automatizados, associado à apresentação `aula05_playwright.md`. A aplicação didática permite praticar cenários de teste para login, idade, cálculo de frete e validação de senha.

## O que é praticado

- Testes de login válido e inválido.
- Asserções de URL, conteúdo e estado da sessão.
- Classes de equivalência e valores-limite para idade.
- Testes de cálculo de frete e validação de senha.
- Execução com Chromium, Firefox e WebKit.
- Relatório HTML, screenshots em falhas e traces durante retries.

## Tecnologias

- JavaScript (Node.js)
- TypeScript
- Playwright Test

## Pré-requisitos

- Node.js LTS: https://nodejs.org/
- Terminal do Windows (PowerShell, Prompt de Comando ou outro)

Verifique as instalações:

```powershell
node --version
npm --version
```

## Instalação

Na pasta do projeto:

```powershell
npm install
npm run browsers
```

O segundo comando instala o Chromium para execução dos testes. Para instalar todos os navegadores configurados:

```powershell
npm run browsers:all
```

## Executar a aplicação

```powershell
npm run start
```

A aplicação fica disponível nos endereços:

- http://127.0.0.1:3000/login
- http://127.0.0.1:3000/idade
- http://127.0.0.1:3000/frete
- http://127.0.0.1:3000/senha

## Executar os testes

Testes no Chromium:

```powershell
npm test
```

Todos os navegadores configurados:

```powershell
npm run test:all
```

Execução com navegador visível:

```powershell
npm run test:headed
```

Interface de execução:

```powershell
npm run test:ui
```

Depuração passo a passo:

```powershell
npm run test:debug
```

Visualizar o último relatório HTML:

```powershell
npm run report
```

O Playwright inicia o servidor automaticamente quando necessário. Caso já esteja em execução, ele pode reutilizá-lo.

## Arquivos de teste

- `tests/idade.spec.ts`
- `tests/login.spec.ts`

As credenciais presentes no projeto são exclusivamente didáticas. Não devem ser reutilizadas em aplicações reais.

## Objetivo acadêmico

Praticar a criação e execução de testes funcionais, verificando cenários válidos, inválidos e valores-limite descritos nas páginas da aplicação.
