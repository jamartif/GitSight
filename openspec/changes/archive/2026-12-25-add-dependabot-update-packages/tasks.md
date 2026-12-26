## 1. Implementación

- [x] 1.1 Actualizar los paquetes npm y el Node de publicación
  Requiere acceso al registro de npm y Node 22 o superior en local. No edites package-lock.json a mano: si no hay acceso al registro, detente e informa.
  
  1. Ejecuta `npm ci` y `npm test` para confirmar que se parte en verde. Guarda la salida de `npx vsce ls`.
  2. Ejecuta `npm install --save-dev typescript@latest @vscode/vsce@latest @types/node@^20 @types/vscode@~1.90.0` y después `npm update` para poner al día las dependencias transitivas dentro de sus rangos.
  3. En package.json solo pueden cambiar los rangos de `devDependencies`. `@types/vscode` debe seguir en `~1.90.0` y `@types/node` en la versión mayor 20 (el rango puede quedar en la última 20.x). No cambies `version`, `engines.vscode` ni añadas dependencias directas. No uses `--force` ni `--legacy-peer-deps`.
  4. Si la nueva versión de TypeScript no compila, aplica el ajuste mínimo. Si no encuentra los tipos de Node o de `vscode`, añade `"types": ["node", "vscode"]` a `compilerOptions` en tsconfig.json. Si marca otra opción como retirada, sustitúyela por su equivalente. Mantén `strict`, `target` ES2022, la salida CommonJS, `outDir` y `rootDir`. Si hay errores de tipos en src/, corrígelos sin cambiar el comportamiento y sin `@ts-ignore`. Si no basta con eso, detente e informa; no bajes la versión por tu cuenta.
  5. En .github/workflows/release.yml cambia `node-version: 20` por `node-version: 22`. Revisa los `engines.node` del nuevo package-lock.json: si algún paquete no opcional exige más, usa la menor versión LTS que cumpla. No cambies nada más del workflow, tampoco las versiones de las actions.
  6. Comprueba que package-lock.json conserva las entradas opcionales de Linux x64, como `@vscode/vsce-sign-linux-x64`, y las equivalentes de TypeScript si la nueva versión usa binarios por plataforma.
  
  Tests: no hace falta añadir ninguno; no elimines ni relajes los de src/test/.
  
  Verificación: borra `out/`, ejecuta `npm ci` (sin avisos EBADENGINE con la versión de Node elegida), `npm test` en verde y `npx vsce package`. La lista de `npx vsce ls` debe ser igual a la del paso 1. Borra el .vsix generado. Indica en el resumen final la versión anterior y la nueva de cada paquete directo.

- [x] 1.2 Añadir la configuración de Dependabot
  Crea .github/dependabot.yml con este contenido (los comentarios del repositorio van en inglés):
  
  ```yaml
  version: 2
  updates:
    - package-ecosystem: npm
      directory: /
      schedule:
        interval: weekly
      ignore:
        # Must match the minimum supported VS Code (engines.vscode).
        - dependency-name: '@types/vscode'
          update-types:
            - version-update:semver-major
            - version-update:semver-minor
        # Must match the Node.js major bundled with that VS Code.
        - dependency-name: '@types/node'
          update-types:
            - version-update:semver-major
  
    - package-ecosystem: github-actions
      directory: /
      schedule:
        interval: weekly
  ```
  
  No añadas fusión automática, etiquetas, revisores ni workflows nuevos. No hace falta añadir tests: el proyecto no tiene un lector de YAML como dependencia directa y no debe instalarse uno.
  
  Verificación: el YAML es válido (sangría con espacios, `version: 2`, dos entradas en `updates`), `npm test` sigue en verde y `npx vsce ls` no incluye el archivo, porque .vscodeignore ya excluye `.github/**`.

- [x] 1.3 Corregir la revisión
