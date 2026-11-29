# Testes de Performance – Pets API (JMeter)

Projeto do desafio prático de testes de performance com Apache JMeter.

Arquivo do plano de testes: [`pets-performance.jmx`](pets-performance.jmx)

## API testada

[tiagotaq/api-de-pets](https://github.com/tiagotaq/api-de-pets) (Node/Express, dados em memória).

```bash
git clone https://github.com/tiagotaq/api-de-pets.git
cd api-de-pets
npm install
npm start          # http://localhost:3000
```

| Endpoint | Auth | Body | Sucesso |
|---|---|---|---|
| `POST /login` | não | `{"username":"tiago","password":"123456"}` | 200 `{"token":"<jwt>"}` |
| `POST /pets` | `Authorization: Bearer <token>` | `{"name":"...","type":"..."}` | 201 |
| `GET /pets` | `Authorization: Bearer <token>` | – | 200 |

O nome do pet precisa ser único por usuário (senão 409), por isso o teste usa `${__UUID()}` no nome.

## Requisitos

- Java 8+ (recomendado 17)
- Apache JMeter **5.5 ou superior** (o *Open Model Thread Group* foi introduzido na 5.5)
- API de pets rodando (ver acima)

## Estrutura do plano

```
Pets API - Testes de Performance   (Thread Groups executados em sequência)
├── HTTP Request Defaults          protocolo / host / porta parametrizados
├── Headers JSON                   Content-Type e Accept: application/json
├── TG01 - Modelo Fechado          N usuários fixos em loop por X segundos
│   ├── Login (Once Only)          POST /login → extrai ${token}
│   └── Se login OK                Authorization: Bearer ${token}
│       ├── POST /pets             cria um pet com nome único
│       ├── GET /pets              lista os pets
│       └── Think time 1–2 s
├── TG02 - Modelo Aberto           chegadas por minuto (Open Model Thread Group)
│   ├── POST /login → ${token}
│   └── Se login OK
│       ├── POST /pets
│       └── GET /pets
└── Summary Report / Aggregate Report / View Results Tree (desligado)
```

### Modelo fechado x modelo aberto

| | Modelo fechado (TG01) | Modelo aberto (TG02) |
|---|---|---|
| O que se controla | Quantidade de usuários simultâneos | Taxa de chegada de novos usuários |
| Comportamento | Cada usuário só envia um novo pedido quando o anterior termina | Novos usuários chegam no ritmo definido, mesmo que o sistema esteja lento |
| Elemento JMeter | Thread Group | Open Model Thread Group |
| Configuração padrão | 10 usuários, ramp-up 10 s, 60 s de duração | 0→30 chegadas/min (1 min), 30/min (2 min), 30→0 (1 min) |

Em ambos os Thread Groups o **login é feito antes** das chamadas a `/pets`: o token é extraído
da resposta (`$.token`) e enviado no header `Authorization: Bearer <token>`. Se o login falhar,
o *If Controller* impede chamadas inválidas aos endpoints. As asserções validam os códigos
exatos da API: 200 no login, 201 no `POST /pets` e 200 no `GET /pets`.

## Parâmetros

Todos podem ser sobrescritos na linha de comando com `-J<nome>=<valor>`:

| Propriedade | Padrão | Descrição |
|---|---|---|
| `protocol` | `http` | http ou https |
| `host` | `localhost` | host da API |
| `port` | `3000` | porta da API |
| `loginPath` | `/login` | endpoint de login |
| `petsPath` | `/pets` | endpoint de pets |
| `username` | `tiago` | usuário de login (seed da API) |
| `password` | `123456` | senha de login (seed da API) |
| `closedUsers` | `10` | usuários do modelo fechado |
| `closedRampup` | `10` | ramp-up (s) do modelo fechado |
| `closedDuration` | `60` | duração (s) do modelo fechado |

## Execução

Passo a passo (com a API já rodando em `http://localhost:3000`):

```bash
git clone https://github.com/alexsandermeneses/Desafio-Pr-tico-Testes-de-Performance-com-JMeter.git
cd Desafio-Pr-tico-Testes-de-Performance-com-JMeter
```

Modo GUI (para editar/depurar):

```bash
jmeter -t pets-performance.jmx
```

Modo não-GUI (recomendado para carga), com relatório HTML:

```bash
jmeter -n -t pets-performance.jmx \
  -Jhost=localhost -Jport=3000 -Jusername=tiago -Jpassword=123456 \
  -l results/resultados.jtl -e -o results/report
```

No Windows, use `jmeter.bat` no lugar de `jmeter` e escreva o comando numa única linha.

O relatório HTML fica em `results/report/index.html`. Duração total aproximada: 5 minutos
(1 min modelo fechado + 4 min modelo aberto).

## Resultado de referência

Execução com JMeter 5.6.3, Java 17 e a API rodando localmente:

| Thread Group | Requisição | Amostras | Status | Erros |
|---|---|---|---|---|
| TG01 – Fechado | POST /login | 10 | 200 | 0% |
| TG01 – Fechado | POST /pets | 182 | 201 | 0% |
| TG01 – Fechado | GET /pets | 178 | 200 | 0% |
| TG02 – Aberto | POST /login | 90 | 200 | 0% |
| TG02 – Aberto | POST /pets | 90 | 201 | 0% |
| TG02 – Aberto | GET /pets | 90 | 200 | 0% |

Total: 640 requisições, 0% de erro.
