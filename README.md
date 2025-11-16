# itis-6177-assignment-12

This application is generated using [LoopBack 4 CLI](https://loopback.io/doc/en/lb4/Command-line-interface.html) with the
[initial project layout](https://loopback.io/doc/en/lb4/Loopback-application-layout.html).

## Steps used to create this application

### 1. Create the Project

```sh
lb4 app itis-6177-assignment-12
```

### 2. Add the Todo Model

```sh
lb4 model
```

- Model name: `Todo`
- Base: `Entity`
- Properties:
  - `id` (number, id, generated)
  - `title` (string, required)
  - `description` (string)
  - `done` (boolean, default: `false`)

### 3. Create Datasource

```sh
lb4 datasource memDs
```

- Connector: `In-memory db`
- Name: `default`

### 4. Create Repository

```sh
lb4 repository
```

- Select datasource: `MemDsDatasource`
- Select model(s): `Todo`

### 5. Create Controller

```sh
lb4 controller
```

- Controller type: `REST Controller with CRUD functions`
- Select model(s): `Todo`
- Select repository: `TodoRepository`
- ID property: `id`, type `number`
- Is ID omitted when creating a new instance: `yes`
- What is the base HTTP path: `/todos`

## Install dependencies

By default, dependencies were installed when this application was generated.
Whenever dependencies in `package.json` are changed, run the following command:

```sh
npm install
```

To only install resolved dependencies in `package-lock.json`:

```sh
npm ci
```

## Run the application

```sh
npm start
```

You can also run `node .` to skip the build step.

Open http://127.0.0.1:3000 in your browser.

## Rebuild the project

To incrementally build the project:

```sh
npm run build
```

To force a full build by cleaning up cached artifacts:

```sh
npm run rebuild
```

## Fix code style and formatting issues

```sh
npm run lint
```

To automatically fix such issues:

```sh
npm run lint:fix
```

## Other useful commands

- `npm run migrate`: Migrate database schemas for models
- `npm run openapi-spec`: Generate OpenAPI spec into a file
- `npm run docker:build`: Build a Docker image for this application
- `npm run docker:run`: Run this application inside a Docker container

## Tests

```sh
npm test
```

## What's next

Please check out [LoopBack 4 documentation](https://loopback.io/doc/en/lb4/) to
understand how you can continue to add features to this application.

[![LoopBack](<https://github.com/loopbackio/loopback-next/raw/master/docs/site/imgs/branding/Powered-by-LoopBack-Badge-(blue)-@2x.png>)](http://loopback.io/)
