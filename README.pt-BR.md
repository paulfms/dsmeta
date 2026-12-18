# DSMeta

[English](./README.md) · **Português**

## Sobre

Consulte vendas paginadas por intervalo de datas, compare o desempenho dos vendedores e solicite um SMS sobre uma venda. Os dados iniciais permitem explorar o painel antes de configurar o serviço de mensagens.

## Capturas em diferentes dispositivos

![DSMeta · Desktop](https://user-images.githubusercontent.com/15272145/202828325-6b26add0-ce9a-4883-8ddd-23e539cd9518.png)

| Tablet | Celular |
| --- | --- |
| ![DSMeta · Tablet](https://user-images.githubusercontent.com/15272145/202828436-15062822-5680-43b4-b1f9-351e060a6be2.png) | ![DSMeta · Celular](https://user-images.githubusercontent.com/15272145/202828534-39b496d3-218d-4cbf-be78-a922fcdccd1a.png) |

## Tecnologias e estrutura

| Local | Responsabilidade |
| --- | --- |
| [`frontend/src`](./frontend/src) | React e TypeScript enviam o filtro de datas ao endpoint de vendas. VITE_BACKEND_URL permite trocar o endereço local da API. |
| [`backend/src/main`](./backend/src/main) | O Spring Boot consulta o H2 via JPA. Um endpoint separado aciona o Twilio com a configuração do servidor. |

```mermaid
flowchart LR
  React -->|GET /sales| Sales --> H2
  React -->|GET /sales/id/notification| SMS --> Twilio
```

[Notas e agradecimentos originais do projeto](https://github.com/paulfms/dsmeta/blob/254dfd08911ef5b3696df6c4e122f4293216c6bb/README.md)

## Como testar localmente

Use JDK 17, Node.js 26 LTS e Yarn Classic. Os valores de exemplo permitem consultar as vendas localmente. Para enviar um SMS real, configure sua conta Twilio e os telefones.

Em um terminal, inicie a API local.

```sh
cd backend
TWILIO_SID=demo TWILIO_KEY=demo TWILIO_PHONE_FROM=demo TWILIO_PHONE_TO=demo sh ./mvnw spring-boot:run
```

Em outro terminal, inicie a interface e abra o endereço indicado pelo servidor de desenvolvimento.

Se você usa nvm, execute `nvm install` na pasta `frontend/` para selecionar a versão indicada no `.nvmrc`.

```sh
cd frontend
yarn install --frozen-lockfile
yarn dev
```

Para testar a consulta, acesse `http://localhost:8080/sales?minDate=2022-01-01&maxDate=2022-12-31`. A carga inicial contém a data inválida 2022-02-29, e o H2 ignora essa linha ao iniciar.
