# AGENTS.md — 03-anylist

API GraphQL de listas de compra con usuarios, roles y JWT.

## Stack

- NestJS 11.0.1
- TypeScript 5.7.3
- RxJS 7.8.1
- TypeORM 0.3.25
- PostgreSQL (pg) 8.16.3
- GraphQL 16.11.0
- Apollo Server 4.12.2
- Jest 29.7.0

## Comandos

Gestor de paquetes: `yarn`.

| Comando | Ejecuta |
|---|---|
| `yarn build` | `nest build` |
| `yarn format` | `prettier --write "src/**/*.ts" "test/**/*.ts"` |
| `yarn start` | `nest start` |
| `yarn start:dev` | `nest start --watch` |
| `yarn start:debug` | `nest start --debug --watch` |
| `yarn start:prod` | `node dist/main` |
| `yarn lint` | `eslint "{src,apps,libs,test}/**/*.ts" --fix` |
| `yarn test` | `jest` |
| `yarn test:watch` | `jest --watch` |
| `yarn test:cov` | `jest --coverage` |
| `yarn test:debug` | `node --inspect-brk -r tsconfig-paths/register -r ts-node/register node_modules/.bin/jest --runInBand` |
| `yarn test:e2e` | `jest --config ./test/jest-e2e.json` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/auth/` | Signup/login, guard, strategy, `@CurrentUser` |
| `src/users/ · src/items/ · src/lists/ · src/list-item/` | Resolvers, services, entities |
| `src/common/` | Args de paginación y búsqueda |
| `src/seed/` | Mutation de seed |

## Arquitectura

- GraphQL code-first + TypeORM/PostgreSQL.
- El contexto GraphQL valida el JWT antes de exponer el esquema.

## Convenciones

- No editar `schema.gql`.
- Guard JWT y decorador de roles en resolvers protegidos.

## Precauciones

- Llenar datos con la mutation `executeSeed`.
- `STATE=prod` activa SSL de base de datos.
- Variables de entorno: `STATE`, `DB_PASSWORD`, `DB_NAME`, `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `JWT_SECRET`, `PORT`. No versionar valores reales.

Más detalle en [README.md](./README.md).
