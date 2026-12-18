# DSMeta

**English** · [Português](./README.pt-BR.md)

## About

Browse paginated sales by date range, compare seller performance, and request an SMS for a sale. The dashboard can be explored with seeded data before configuring a messaging account.

## Screenshots across devices

![DSMeta · Desktop](https://user-images.githubusercontent.com/15272145/202828325-6b26add0-ce9a-4883-8ddd-23e539cd9518.png)

| Tablet | Mobile |
| --- | --- |
| ![DSMeta · Tablet](https://user-images.githubusercontent.com/15272145/202828436-15062822-5680-43b4-b1f9-351e060a6be2.png) | ![DSMeta · Mobile](https://user-images.githubusercontent.com/15272145/202828534-39b496d3-218d-4cbf-be78-a922fcdccd1a.png) |

## Technologies and structure

| Location | Responsibility |
| --- | --- |
| [`frontend/src`](./frontend/src) | React and TypeScript send date filters to the sales endpoint. VITE_BACKEND_URL overrides the local API address. |
| [`backend/src/main`](./backend/src/main) | Spring Boot queries H2 through JPA. The separate notification endpoint calls Twilio using server-side configuration. |

```mermaid
flowchart LR
  React -->|GET /sales| Sales --> H2
  React -->|GET /sales/id/notification| SMS --> Twilio
```

[Original project notes and acknowledgments](https://github.com/paulfms/dsmeta/blob/254dfd08911ef5b3696df6c4e122f4293216c6bb/README.md)

## How to test locally

Use JDK 17, Node.js 26 LTS and Yarn Classic. The placeholders below let you browse sales locally. To send an actual SMS, supply your own Twilio account and phone numbers.

In one terminal, start the local API.

```sh
cd backend
TWILIO_SID=demo TWILIO_KEY=demo TWILIO_PHONE_FROM=demo TWILIO_PHONE_TO=demo sh ./mvnw spring-boot:run
```

In a second terminal, start the interface and open the address printed by the development server.

If you use nvm, run `nvm install` from `frontend/` to select the version in `.nvmrc`.

```sh
cd frontend
yarn install --frozen-lockfile
yarn dev
```

For a read-only check, request `http://localhost:8080/sales?minDate=2022-01-01&maxDate=2022-12-31`. The seed file includes the invalid date 2022-02-29, so H2 skips that row during initialization.
