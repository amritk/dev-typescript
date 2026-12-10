# Scalar Galaxy

This library provides convenient access to the Scalar Galaxy REST API from TypeScript or JavaScript.

The full API of this library can be found in [api.md](./api.md).

<br />

## Contents

- [Installation](#installation)
- [Usage](#usage)
- [API Reference](./api.md)
- [Authentication](#authentication)
- [File uploads](#file-uploads)
- [Errors](#errors)
- [Client Options](#client-options)
- [Request Options](#request-options)
- [Retries and Timeouts](#retries-and-timeouts)
- [Webhooks](#webhooks)
- [Raw responses](#raw-responses)
- [Undocumented requests](#undocumented-requests)
- [Helpers](#helpers)
- [Logging](#logging)
- [Requirements](#requirements)

<br />

## Installation

```sh
npm install @amritk/galaxy-dev-ts
```

<br />

## Usage

```ts
import ScalarGalaxy from '@amritk/galaxy-dev-ts';

const client = new ScalarGalaxy({
  bearerAuth: process.env['BEARER_AUTH'], // defaults to the BEARER_AUTH env var
  environment: 'production',
});

const planet = await client.planets.list({
  limit: 10,
  offset: 0,
});

console.log(planet);
```

The examples in the following sections assume a `client` configured as shown above.

See the [API reference](./api.md) for every available operation.

<br />

## Authentication

Pass credentials to the generated client constructor. Environment variables are read automatically when supported by the target runtime.

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `bearerAuth` | `string \| AuthTokenProvider \| null` | - | JWT Bearer token authentication Defaults to BEARER_AUTH. |
| `basicAuthUsername` | `string \| AuthTokenProvider \| null` | - | Basic HTTP authentication Defaults to BASIC_AUTH_USERNAME. |
| `basicAuthPassword` | `string \| AuthTokenProvider \| null` | - | Basic HTTP authentication Defaults to BASIC_AUTH_PASSWORD. |
| `apiKeyHeader` | `string \| AuthTokenProvider \| null` | - | API key request header Defaults to API_KEY_HEADER. |
| `apiKeyQuery` | `string \| AuthTokenProvider \| null` | - | API key query parameter Defaults to API_KEY_QUERY. |
| `apiKeyCookie` | `string \| AuthTokenProvider \| null` | - | API key browser cookie Defaults to API_KEY_COOKIE. |
| `oAuth2` | `string \| AuthTokenProvider \| null` | - | OAuth 2.0 authentication Defaults to O_AUTH2. |
| `openIDConnect` | `string \| AuthTokenProvider \| null` | - | OpenID Connect Authentication Defaults to OPEN_ID_CONNECT. |

Declared schemes:

- `bearerAuth` bearer token
- `basicAuth` basic authentication
- `apiKeyHeader` API key in header `X-API-Key`
- `apiKeyQuery` API key in query `api_key`
- `apiKeyCookie` API key in cookie `api_key`
- `oAuth2` OAuth2/OpenID Connect
- `openIdConnect` OAuth2/OpenID Connect

<br />

## File uploads

A file parameter is typed `Uploadable`: a `File`, a `Blob`, a fetch `Response`, or a Node.js `fs.ReadStream` such as `fs.createReadStream(path)`.

For anything else — a `Buffer`, a `Uint8Array`, an `ArrayBuffer` or an async iterable of chunks — `await toFile(contents, name)` from `@amritk/galaxy-dev-ts` wraps it in a `File` with the name the part is sent under.

<br />

## Errors

Non-success responses throw generated API errors. Error objects expose status, headers, response body, and request metadata where the target runtime supports it.

```ts
import { APIError } from '@amritk/galaxy-dev-ts';

try {
  const planet = await client.planets.list({
    limit: 10,
    offset: 0,
  });
} catch (err) {
  if (err instanceof APIError) {
    console.log(err.status, err.name, err.headers);
  }
  throw err;
}
```

Documented error statuses: `400`, `401`, `403`, `404`, `409`, `422`.

<br />

## Client Options

Configure the generated client by setting any of these options when you create it.

```ts
import ScalarGalaxy from '@amritk/galaxy-dev-ts';

const client = new ScalarGalaxy({
  timeout: 60000,
  maxRetries: 2,
  logLevel: 'debug',
});
```

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `bearerAuth` | `string \| AuthTokenProvider \| null` | `process.env["BEARER_AUTH"]` | JWT Bearer token authentication |
| `basicAuthUsername` | `string \| AuthTokenProvider \| null` | `process.env["BASIC_AUTH_USERNAME"]` | Basic HTTP authentication |
| `basicAuthPassword` | `string \| AuthTokenProvider \| null` | `process.env["BASIC_AUTH_PASSWORD"]` | Basic HTTP authentication |
| `apiKeyHeader` | `string \| AuthTokenProvider \| null` | `process.env["API_KEY_HEADER"]` | API key request header |
| `apiKeyQuery` | `string \| AuthTokenProvider \| null` | `process.env["API_KEY_QUERY"]` | API key query parameter |
| `apiKeyCookie` | `string \| AuthTokenProvider \| null` | `process.env["API_KEY_COOKIE"]` | API key browser cookie |
| `oAuth2` | `string \| AuthTokenProvider \| null` | `process.env["O_AUTH2"]` | OAuth 2.0 authentication |
| `openIDConnect` | `string \| AuthTokenProvider \| null` | `process.env["OPEN_ID_CONNECT"]` | OpenID Connect Authentication |
| `environment` | `Environment` | - | Select one of the configured API environments. |
| `baseURL` | `string \| null` | `process.env["SCALAR_BW0GP_BASE_URL"]` | Override the default API base URL. Pass `null` when selecting a configured environment. |
| `timeout` | `number` | `60000` | Maximum time in milliseconds to wait for a response before aborting a request. |
| `maxRetries` | `number` | `2` | Number of retries for temporary failures. |
| `defaultHeaders` | `HeadersInit` | - | Headers sent with every request. |
| `defaultQuery` | `Record<string, string \| undefined>` | - | Query parameters sent with every request. |
| `fetchOptions` | `RequestInit` | - | Additional fetch options sent with every request. |
| `fetch` | `Fetch` | - | Custom fetch implementation. |
| `logLevel` | `"off" \| "error" \| "warn" \| "info" \| "debug"` | `process.env["SCALAR_BW0GP_LOG"] ?? "warn"` | Controls request and retry debug logging. `"off"` turns logging off. |
| `logger` | `Logger` | `console` | Custom logger implementation. |

<br />

## Request Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `headers` | `HeadersInit` | - | Per-request headers. |
| `query` | `Record<string, unknown>` | - | Per-request query parameters. |
| `body` | `unknown` | - | Override the generated request body. |
| `timeout` | `number` | - | Per-request timeout in milliseconds. |
| `maxRetries` | `number` | - | Per-request retry count. |
| `signal` | `AbortSignal` | - | Abort an in-flight request. |
| `fetchOptions` | `RequestInit` | - | Per-request fetch options. |
| `idempotencyKey` | `string` | - | Idempotency key for retry-safe operations. Applies to this request and its retries. |

<br />

## Retries and Timeouts

Generated clients support request timeouts and retry temporary failures such as network errors, 408, 409, 429, and 5xx responses. Retry delays honor `Retry-After` headers when present. Tune the retry and timeout client options shown above, or override them per request.

<br />

## Webhooks

The webhook helper verifies the signature of each delivery your server receives, then decodes its body into a typed event. Pass it the request body exactly as it arrived, before any JSON parsing, together with the request headers: the signature covers the raw body, so one that was parsed and re-serialized fails verification. A delivery whose signature does not verify is rejected before it is decoded.

```ts
// `body` is the raw request body as a string; `headers` holds the request headers.
const event = client.webhooks.unwrap(body, { headers });
```

The signing secret comes from the client's `webhookSecret` option, which defaults to the `SCALAR_BW0GP_WEBHOOK_SECRET` environment variable. Pass `key` to use a different secret for one call.

A delivery that fails verification throws `WebhookVerificationError`, exported from the package root. Check for it with `isWebhookVerificationError(error)`, exported beside it:

```ts
import { isWebhookVerificationError } from '@amritk/galaxy-dev-ts';

try {
  const event = client.webhooks.unwrap(body, { headers });
} catch (error) {
  if (!isWebhookVerificationError(error)) throw error;
  // Not a genuine delivery: reject it, for example with a 400 response.
}
```

The guard needs no setup: it matches the SDK's class and its subclasses, and the `standardwebhooks` class of the same name from any copy of that library, in every runtime. `WebhookVerificationError` extends `Error`, not the SDK's base error class, so a handler that catches the SDK's API errors does not also catch a forged or stale delivery.

A handler that still imports `WebhookVerificationError` from `standardwebhooks` and checks `instanceof` against it matches the SDK's refusals as follows:

| Where the handler runs | `instanceof` against the `standardwebhooks` class |
| --- | --- |
| Node or Bun, loading `standardwebhooks` from the application's `node_modules` (CommonJS or ES modules) | Matches on its own |
| A Jest test with Jest's default CommonJS modules | Matches on its own |
| An application bundled with webpack, esbuild or Vite | Needs `registerWebhookErrorClass` |
| A browser | Needs `registerWebhookErrorClass` |
| An edge runtime | Needs `registerWebhookErrorClass` |
| A Jest test that runs as ES modules | Needs `registerWebhookErrorClass` |

Register the class your application imports once, at startup, and `instanceof` matches everywhere:

```ts
import { WebhookVerificationError } from 'standardwebhooks';
import { registerWebhookErrorClass } from '@amritk/galaxy-dev-ts';

registerWebhookErrorClass(WebhookVerificationError);
```

Registering is safe to repeat, and it only adds the SDK's refusals to what the class matches.

The same resource also has:

- `client.webhooks.verifySignature(body, headers)` checks a delivery's signature, and fails when it does not verify.
- `client.webhooks.parseUnsafe(body)` decodes a body into a typed event without checking its signature. Use it only for a body verified elsewhere, or in tests.

<br />

## Raw responses

Chain `.withResponse()` onto a call to get the parsed value together with the fetch `Response` it came from:

```ts
const { data: planet, response: httpResponse } = await client.planets
  .list({
    limit: 10,
    offset: 0,
  })
  .withResponse();
console.log(httpResponse.status, httpResponse.headers);
```

`.asResponse()` returns the `Response` without reading its body, so you can read it yourself, for example as a stream. The request timeout stops applying once it resolves, so a slow body is read at your own pace.

<br />

## Undocumented requests

For an endpoint the SDK has no method for, call the client’s `get`, `post`, `put`, `patch` or `delete` with a path relative to the base URL and a request options object (`body`, `query`, `headers` and the rest). These calls go through the client’s authentication, retries and timeouts:

```ts
const result = await client.post<{ id: string }>('/undocumented/endpoint', {
  body: { name: 'value' },
  query: { dry_run: true },
});
```

The type argument names what the response body is parsed as; the SDK does not check it.

<br />

## Helpers

- Every operation returns an `APIPromise`, so you can `await` it directly or chain `.withResponse()`.

<br />

## Logging

- Set `logLevel: "debug"` to log request URLs, options, response status, response headers, and retry attempts.
- Pass a custom `logger` to route logs into your own observability pipeline.
- Set `logLevel: "off"` to turn logging off, whatever `SCALAR_BW0GP_LOG` says. Without `logLevel`, the client reads that environment variable, then defaults to `"warn"`.

<br />

## Requirements

- Node.js 20+, a modern browser, or any runtime with `fetch` support
- TypeScript 5.8+ for type checking, with `moduleResolution` set to `node16` or `nodenext` (from CommonJS or ES modules) or `bundler`

Powered by Scalar.
