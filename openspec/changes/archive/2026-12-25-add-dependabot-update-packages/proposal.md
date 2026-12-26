## Why

El repositorio no tiene ningún mecanismo que avise de versiones nuevas: en `.github/` solo existe `workflows/release.yml`. Las dependencias se actualizan a mano.

Además, el lockfile y el workflow de publicación ya no encajan: `package-lock.json` incluye paquetes `@azure/*` y `@typespec/ts-http-runtime` (dependencias de `@vscode/vsce`) que declaran `node >=22.0.0`, mientras que `.github/workflows/release.yml` instala y empaqueta con Node 20.

## What Changes

- Se añade `.github/dependabot.yml` con revisión semanal de los paquetes npm y de las GitHub Actions.
- Se actualizan a su última versión `typescript` (hoy `^5.9.3`, instalado 5.9.3) y `@vscode/vsce` (hoy `^3.0.0`, instalado 3.9.2), incluidos los saltos de versión mayor, y se regenera `package-lock.json` con las dependencias transitivas al día dentro de sus rangos.
- `@types/node` se actualiza solo dentro de la versión 20 y `@types/vscode` se mantiene en `~1.90.0`. Describen el entorno mínimo donde corre la extensión (`engines.vscode: ^1.90.0`), así que subirlos permitiría usar API que ese entorno no tiene. Dependabot tampoco propondrá esos saltos.
- `release.yml` pasa de Node 20 a Node 22, la versión que ya exigen los paquetes instalados.
- `tsconfig.json` o el código solo se ajustan si la nueva versión de TypeScript lo exige para compilar, sin cambiar el comportamiento.

No cambian los comandos, ajustes, vistas, la versión de la extensión ni la versión mínima de VS Code. No se añaden dependencias directas nuevas.

## Capabilities

### New Capabilities

Ninguna.

### Modified Capabilities

Ninguna. `openspec/specs/` está vacío y el comportamiento de la extensión no cambia.

## Impact

- `.github/dependabot.yml` (nuevo), `package.json` (`devDependencies`), `package-lock.json` y `.github/workflows/release.yml` (`node-version`).
- Posible ajuste de `tsconfig.json`, que hoy no define `types`, o de tipos en `src/`.
- Los cuatro paquetes directos son `devDependencies` y `.vscodeignore` excluye `node_modules/**` y `.github/**`: ninguno llega al `.vsix`. Lo que sí puede variar es el JavaScript que genera TypeScript.
- Verificación: `npm ci`, `npm test` y empaquetado local con `vsce`.