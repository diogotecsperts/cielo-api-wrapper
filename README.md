# cielo-api-wrapper

Lightweight API wrapper for **Cielo Payment Links**, built to make it easy
for small businesses and solo developers in Brazil to create payment links
programmatically — including from AI agent platforms such as
[Dify](https://dify.ai) through the included OpenAPI schema.

## Features

- Create a Cielo payment link from a product name, description and price
- Check whether a payment link has been paid
- OpenAPI schema endpoint (`/api/openapi.json`) ready to import into
  Dify or any OpenAPI-compatible tool
- Health check endpoint (`/health`)
- Runs anywhere Node.js 22 runs; includes a `vercel.json` for one-click
  deployment on Vercel

## Getting started

```bash
git clone https://github.com/diogotecsperts/cielo-api-wrapper.git
cd cielo-api-wrapper
npm install
cp .env.example .env   # then fill in your own credentials
npm start
```

## Configuration

| Variable | Description |
| --- | --- |
| `CIELO_CREDENTIALS_BASE64` | Base64-encoded Cielo API credentials (`clientId:clientSecret`) |
| `PORT` | Port the server listens on (default: `3000`) |
| `SERVER_URL` | Public base URL of this service, used in the OpenAPI schema |

Never commit real credentials to the repository. Use environment
variables in your deployment platform.

## Usage

Create or check a payment link:

```bash
curl -X POST http://localhost:3000/api/cielo \
  -H "Content-Type: application/json" \
  -d '{"productName":"Consulting session","description":"1 hour","priceInCents":15000}'
```

Import the OpenAPI schema into Dify or another agent platform:

```
GET /api/openapi.json
```

## Roadmap

- Automated tests for the payment-link flow
- Webhook receiver for payment notifications
- TypeScript types and examples for common frameworks

## License

MIT — see [LICENSE](LICENSE).
