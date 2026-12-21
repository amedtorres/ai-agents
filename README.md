# ai-agents

Mi roster personal de especialistas para proyectos con [Squad](https://github.com/bradygaster/squad). Está pensado para ser pequeño y reutilizable: cinco especialistas; Squad coordina y decide a quién asignar cada petición.

## El equipo

| Rol | Se ocupa de |
|---|---|
| Desarrollador | Implementación general y cambios de código. |
| Tester | Pruebas, ejecución de validaciones y regresiones. |
| Revisor | Revisión independiente de calidad, diseño y riesgos de regresión; no modifica el trabajo revisado. |
| Seguridad | Revisión defensiva de permisos, validación y manejo de datos cuando aplique. |
| Producto/Documentación | Alcance, criterios de aceptación y documentación para usuarios. |

Squad es el coordinador, no un sexto especialista. Al inicializar Squad en un proyecto, conserva los agentes operativos y de soporte que la CLI genere; no los dupliques desde este roster.

## Clientes compatibles

El roster no depende por sí mismo de Copilot. La CLI de Squad puede preparar un coordinador nativo y la conexión MCP para VS Code con GitHub Copilot, Google Antigravity, OpenAI Codex y otros clientes compatibles, como Claude Code, Kiro, OpenCode y Cursor. Comprueba que tu versión instalada de Squad admite el cliente que quieres usar.

Para un proyecto nuevo, ejecuta el comando del cliente que uses:

```bash
# VS Code / GitHub Copilot
squad init --client copilot

# Google Antigravity
squad init --client antigravity

# OpenAI Codex
squad init --client codex

# Configurar los tres en el mismo proyecto
squad init --client copilot,antigravity,codex
```

Si Squad ya está inicializado, puedes añadir clientes al proyecto:

```bash
squad client add copilot,antigravity,codex
```

Squad también documenta soporte para Claude Code, Kiro, OpenCode y Cursor. La interfaz y las herramientas disponibles pueden variar entre clientes.

## Usarlo en un proyecto

1. Instala Squad siguiendo su [guía oficial](https://github.com/bradygaster/squad#quick-start) e inicialízalo con el comando correspondiente a tu cliente, indicado arriba.
2. Clona este repositorio en una carpeta accesible desde el proyecto:

   ```bash
   git clone https://github.com/amedtorres/ai-agents.git ../ai-agents
   ```

3. En la conversación del agente Squad, pídele que lea `../ai-agents/README.md`, `../ai-agents/.squad/team.md`, `../ai-agents/.squad/routing.md` y las cinco instrucciones en `../ai-agents/.squad/agents/*/charter.md`. Pídele que proponga la incorporación de estos roles, conserve los agentes de soporte y espere tu aprobación antes de modificar la configuración.
4. Después de probar el roster en ese proyecto, guarda un preset personal con `squad preset save mi-squad` si tu versión de la CLI ofrece ese comando. Así podrás aplicarlo a proyectos nuevos sin copiar el repositorio entero.

No reemplaces todo el directorio `.squad/` del proyecto: contiene estado y decisiones propios de ese proyecto. Este repositorio guarda solo el roster y el routing de referencia.

## Alcance y límites

- El coordinador asigna cada petición al especialista adecuado; los cinco roles no se ejecutan todos por defecto.
- Seguridad se activa para cambios que afecten datos, permisos, autenticación o validación, no como revisión automática de todo cambio.
- El Revisor informa hallazgos de forma independiente y no implementa sus propias correcciones.
- El equipo no hace deploy, publica paquetes, crea flujos de automatización ni acepta cambios por su cuenta.
- Añade roles separados solo cuando un proyecto los necesite de forma repetida (por ejemplo, frontend, base de datos o DevOps).
