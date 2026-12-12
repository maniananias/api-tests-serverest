# API Tests — ServeRest (Postman + Newman)

[![API Tests](https://github.com/maniananias/api-tests-serverest/actions/workflows/api-tests.yml/badge.svg)](https://github.com/maniananias/api-tests-serverest/actions/workflows/api-tests.yml)
![Postman](https://img.shields.io/badge/Postman-FF6C37?logo=postman&logoColor=white)
![Newman](https://img.shields.io/badge/Newman-CLI-FF6C37)
![GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

Testes automatizados de API REST para o [ServeRest](https://github.com/ServeRest/ServeRest), uma API de e-commerce criada para estudo de testes. As coleções do Postman rodam pelo **Newman** no GitHub Actions a cada push e toda semana, com relatório HTML detalhado.

> Projeto de portfólio para praticar testes de API com as ferramentas mais usadas por times de QA.

## Destaques

- **28 cenários:** 22 na suíte de regressão + 6 de login orientado a dados
- **Fluxo encadeado:** IDs e tokens passam de uma requisição para outra por variáveis
- **Validação de contrato** com JSON Schema
- **Regras de negócio:** baixa de estoque, limite de um carrinho por usuário, rota exclusiva de administrador
- **Autenticação e autorização:** sem token (401), usuário sem permissão (403) e mensagem de login que não revela se o e-mail existe
- **Testes orientados a dados:** novos cenários de login entram só adicionando uma linha em um arquivo JSON
- **Execução isolada:** a API sobe dentro do pipeline, com massa de dados única e limpeza ao final

Lista completa em **[Casos de teste](docs/casos-de-teste.md)**.

## Cobertura

| Recurso | Cenários | Tipos de verificação |
|---|---:|---|
| Usuários | 7 | CRUD, campos obrigatórios, formato de e-mail, duplicidade, contrato |
| Login | 3 + 6 | Token JWT, credenciais inválidas, entradas vazias, SQL Injection |
| Produtos | 5 | Autorização (401/403), duplicidade, contrato |
| Carrinhos | 4 | Fluxo de compra, baixa de estoque, regra de um carrinho |
| Limpeza | 3 | Exclusão e confirmação |

Em todas as requisições: tempo de resposta abaixo de 2 s e `Content-Type` JSON.

## Como executar

Pré-requisito: [Node.js](https://nodejs.org) 18 ou superior.

```bash
git clone https://github.com/maniananias/api-tests-serverest.git
cd api-tests-serverest
npm install

# Terminal 1: sobe a API em http://localhost:3000
npm run api

# Terminal 2: executa os testes
npm test            # suíte de regressão
npm run test:data   # login orientado a dados
```

Os relatórios HTML ficam em `reports/`.

### No aplicativo Postman

1. **Import** → selecione os arquivos de `collections/` e `environments/local.postman_environment.json`
2. Escolha o ambiente **ServeRest local**
3. Abra a coleção → **Run** (para a coleção orientada a dados, selecione o arquivo `data/login-invalido.json` no Runner)

## Estrutura

```text
├── collections/
│   ├── serverest.postman_collection.json          # Suíte de regressão (22 requisições)
│   └── login-data-driven.postman_collection.json  # Login com massa de dados
├── data/login-invalido.json        # Cenários do teste orientado a dados
├── environments/local.postman_environment.json
├── docs/casos-de-teste.md
└── .github/workflows/api-tests.yml # CI: sobe a API, roda o Newman e publica os relatórios
```

## Próximos passos

- [ ] Testes de performance com k6
- [ ] Mesmos cenários em código (Playwright `request` ou Jest + Supertest) para comparar abordagens
- [ ] Publicar o relatório HTML no GitHub Pages

## Autor

**Gabriel Mani Ananias** — Bacharel em Ciência da Computação (UNIP)
