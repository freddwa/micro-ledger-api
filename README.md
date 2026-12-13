Aqui está o README completo, com as três mudanças. É só substituir tudo:

````markdown
# Micro-Ledger API

API de processamento financeiro e micro-ledger, desenvolvida em **Node.js puro** (sem frameworks), como projeto de portfólio para praticar arquitetura em camadas, regras de negócio e construção de um servidor HTTP do zero.

## 🛠️ Tecnologias

- Node.js (módulo nativo `http`, sem Express ou outro framework)
- JavaScript (ES Modules — `import`/`export`)
- Armazenamento em memória (`Map`), sem banco de dados externo

## 📦 Como rodar

```bash
git clone https://github.com/freddwa/micro-ledger-api.git
cd micro-ledger-api
node src/services/app.js
```

O servidor sobe em `http://localhost:3000`.

## 🏗️ Arquitetura

O projeto segue uma arquitetura em camadas:

- CONTROLLERS — recebem a requisição HTTP, leem o corpo (`body`) e devolvem a resposta
- SERVICES — contêm as regras de negócio (validações, cálculos de saldo, estorno)
- REPOSITORIES — responsáveis por guardar e buscar os dados (em memória, via `Map`)

## 📋 Regras de negócio

- Uma conta nunca pode ficar com saldo negativo
- Todo depósito e saque gera uma transação, guardada no histórico
- Transações podem ser estornadas, revertendo o efeito da operação original no saldo
- Uma transação só pode ser estornada uma vez, e o estorno de um depósito exige saldo suficiente
- Transferências sacam da conta de origem e depositam na de destino, e não aceitam origem igual ao destino

## 🔌 Rotas disponíveis

### Criar conta
`POST /contas`
```json
{
  "dono": "Glass"
}
```

### Listar contas
`GET /contas`

### Depositar
`POST /contas/depositar`
```json
{
  "id": "id-da-conta",
  "valor": 100
}
```

### Sacar
`POST /contas/sacar`
```json
{
  "id": "id-da-conta",
  "valor": 50
}
```

### Transferir
`POST /contas/transferir`
```json
{
  "origemId": "id-da-conta-de-origem",
  "destinoId": "id-da-conta-de-destino",
  "valor": 30
}
```

### Estornar
`POST /contas/estornar`
```json
{
  "transacaoId": "id-da-transacao"
}
```

### Extrato
`GET /contas/extrato?id=id-da-conta`

## 🧪 Testes automatizados

O projeto tem testes automatizados escritos com o executor nativo do Node (`node:test`), sem bibliotecas externas.

Para rodar:

```bash
npm test
```

Os testes ficam em `tests/conta.test.js` e cobrem:

- **Criar conta:** dono que não é texto e dono só com espaços
- **Depositar:** depósito válido, conta inexistente, valor negativo, valor zero e valor que não é número
- **Sacar:** saque válido, conta inexistente, valor negativo, valor zero, valor que não é número e saldo insuficiente
- **Estornar:** estorno de um depósito, depósito já sacado (saldo insuficiente), mesma transação duas vezes e transação inexistente
- **Listar contas:** as contas criadas aparecem na listagem
- **Transferir:** transferência válida e conta de destino inexistente

Os testes de erro conferem a mensagem e o código de status do `AppError`, e não apenas se um erro foi lançado.
````

**Passo:** substitui o README, salva e roda:

```
git add README.md
git commit -m "Atualiza README com rotas, regras e testes"
git push
```

Depois abre o repositório no site do GitHub e confere se a página ficou formatada, com cada rota no seu bloco. Manda o resultado do `git push`.