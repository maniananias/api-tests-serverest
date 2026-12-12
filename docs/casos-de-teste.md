# Casos de teste — API ServeRest

## Abordagem

- **Fluxo encadeado:** os IDs e tokens gerados em uma requisição são salvos em variáveis e usados nas seguintes (ex.: o `_id` do CT-01 alimenta CT-05, CT-07 e CT-21).
- **Massa de dados única:** e-mails e nomes recebem um sufixo gerado a cada execução, então a suíte pode rodar várias vezes sem conflito.
- **Limpeza ao final:** a pasta 5 exclui o que a execução criou.
- **Validação de contrato:** respostas principais são comparadas a um JSON Schema (tipos e campos obrigatórios).
- **Verificações globais:** toda resposta precisa chegar em menos de 2 s e, quando tem corpo, vir como JSON.

## Suíte de regressão (`serverest.postman_collection.json`)

| ID | Pasta | Cenário | Esperado |
|---|---|---|---|
| CT-01 | Usuários | Cadastrar administrador | 201, mensagem de sucesso, contrato |
| CT-02 | Usuários | E-mail já usado | 400, "Este email já está sendo usado" |
| CT-03 | Usuários | Sem e-mail | 400, campo `email` indicado |
| CT-04 | Usuários | E-mail com formato inválido | 400, campo `email` indicado |
| CT-05 | Usuários | Buscar por ID | 200, dados corretos, contrato |
| CT-06 | Usuários | Listar | 200, `quantidade` = tamanho da lista, contrato |
| CT-07 | Usuários | Editar | 200, "Registro alterado com sucesso" |
| CT-08 | Login | Credenciais válidas | 200, token no formato `Bearer` JWT |
| CT-09 | Login | Senha incorreta | 401, mensagem genérica, sem token |
| CT-10 | Login | Usuário inexistente | 401, mesma mensagem do CT-09 |
| CT-11 | Produtos | Cadastrar como administrador | 201 |
| CT-12 | Produtos | Cadastrar sem token | 401, produto não criado |
| CT-13 | Produtos | Cadastrar como usuário comum | 403, "Rota exclusiva para administradores" |
| CT-14 | Produtos | Nome repetido | 400, "Já existe produto com esse nome" |
| CT-15 | Produtos | Buscar por ID | 200, dados corretos, contrato |
| CT-16 | Carrinhos | Criar carrinho | 201 |
| CT-17 | Carrinhos | Estoque após o carrinho | quantidade = 10 − 3 = 7 |
| CT-18 | Carrinhos | Segundo carrinho do mesmo usuário | 400, "Não é permitido ter mais de 1 carrinho" |
| CT-19 | Carrinhos | Concluir compra | 200 |
| CT-20 | Limpeza | Excluir produto | 200 |
| CT-21 | Limpeza | Excluir usuário | 200 |
| CT-22 | Limpeza | Buscar usuário excluído | 400, "Usuário não encontrado" |

## Login orientado a dados (`login-data-driven.postman_collection.json`)

Uma única requisição executada para cada linha de [`data/login-invalido.json`](../data/login-invalido.json):

| Cenário | Status esperado |
|---|---|
| Senha incorreta | 401 |
| E-mail inexistente | 401 |
| E-mail em branco | 400 |
| Senha em branco | 400 |
| E-mail inválido | 400 |
| SQL Injection no e-mail | 400 |

Para incluir um cenário novo basta adicionar uma linha no arquivo, sem mexer na coleção.
