# Cómo contribuir

## Flujo

1. Abre un issue (o toma uno existente).
2. Trabaja en una rama aparte. Como sugerencia: `feat/…`, `fix/…`, `chore/…`, y `hotfix/…` para arreglos urgentes sobre producción.
3. Abre un PR con `Closes #n` en la descripción.
4. Al mezclar en la rama principal, el issue se cierra solo.

`Closes` solo cierra issues del mismo repo. Si el cambio toca dos repos, crea un issue por repo y enlázalos.

`main` se actualiza solo por PR, sin push directo. Hoy se cumple por acuerdo: el plan actual de GitHub no permite bloquearlo en repos privados.

## Pull requests

- Un tema por PR.
- Describe qué cambia y por qué.

## Mensajes de commit

Que digan con claridad qué se hizo. El formato lo define cada proyecto.

## Seguridad

No subas contraseñas, tokens ni archivos `.env`. Si expones un secreto, avisa y cámbialo. Más detalle en `SECURITY.md`.

## Para agentes y automatizaciones

Los formularios de issues solo se muestran en la web. Si creas un issue por consola o por API, sigue esta estructura a mano y asigna las etiquetas.

| Tipo | Etiqueta | Secciones del cuerpo |
|---|---|---|
| Bug | `bug` | Pasos para reproducir, resultado esperado, resultado obtenido, entorno |
| Funcionalidad o mejora (historia de usuario, requisito) | `enhancement` | Qué se necesita y para quién, criterios de aceptación, notas |
| Deuda técnica | `deuda-técnica` | Qué se limpia o refactoriza, por qué |

- Una tarea de una historia va como sub-issue de esa historia, con el mismo tipo.
- Si el proyecto usa campos (Módulo, Prioridad), asígnalos en el proyecto después de crear el issue.
- En el PR, enlaza el issue con `Closes #n`.
