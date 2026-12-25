## Decisiones

- **«Todos los paquetes» incluye versiones mayores de las herramientas.** `typescript` y `@vscode/vsce` suben a `latest`. Limitarse a los rangos actuales dejaría fuera los saltos mayores.
- **Los tipos siguen al entorno mínimo, no a la última versión.** `@types/vscode` se queda en 1.90 porque `engines.vscode` es `^1.90.0`; `@types/node` se queda en la 20. Alternativa descartada: subir también `engines.vscode`, porque dejaría sin actualizaciones a quien use un VS Code antiguo y nadie lo ha pedido.
- **Node 22 en la publicación.** Es el mínimo que declaran los paquetes `@azure/*` del lockfile. Si la versión nueva de alguna herramienta exige más, se usa la menor versión LTS que cumpla. Esto afecta a las herramientas, no al Node en el que corre la extensión.
- **Las GitHub Actions no se suben a mano.** El workflow solo se ejecuta al publicar una versión o al lanzarlo manualmente, así que no se puede comprobar en local. Dependabot propondrá cada subida por separado.

## Riesgos

- Una versión mayor de TypeScript puede cambiar valores por defecto o retirar opciones. Se detecta con `npm test`, que compila antes de probar, y se corrige con el ajuste mínimo.
- Un lockfile generado en macOS puede perder binarios opcionales de Linux, donde se publica. Se comprueba expresamente en la tarea.
- `npm test` usa un `vscode` simulado; conviene abrir la extensión una vez en VS Code antes de publicar.