# TalentoLab QA Testing

Proyecto final de **Testing QA** (Talento Tech): proceso de pruebas manuales completo sobre TalentoLab, un sitio de práctica de empleo con registro, carga de CV, login, recuperación de contraseña y formulario de contacto.

El trabajo cubre el ciclo completo: desde los requerimientos hasta el reporte final, con evidencia de cada prueba.

**Autor:** Julián Susik · [GitHub](https://github.com/JulianSusik)
**Ciclo:** Sprint 1 · **Versión probada:** v1.0 · **Última actualización:** diciembre de 2026

---

## Resultados del Sprint 1

| Indicador | Resultado |
|---|---|
| Casos de prueba diseñados | 14 |
| Casos ejecutados | 12 (86%) |
| Pass / Fail / Bloqueados | 4 / 8 / 2 |
| Tasa de defectos (Fail / Ejecutados) | 67% |
| Defectos registrados | 9 (1 crítico, 3 altos, 4 medios, 1 bajo) |
| Estado final | Condicionalmente aprobado |

Los 8 casos fallidos tienen su defecto asociado en el Bug Report. Los 2 bloqueados (TC-005 y TC-010) no se pudieron ejecutar: el entorno de pruebas no tiene servicio de correo y el botón "Olvidé mi contraseña" no existe (BUG-001).

## Qué incluye

| Carpeta | Contenido |
|---|---|
| `docs/` | Excel del proyecto con todas las hojas del proceso de QA |
| `evidencia/responsive/` | Capturas de las pruebas de responsividad en Desktop, Tablet y Móvil |
| `evidencia/test-cases/` | Capturas de la ejecución de cada caso de prueba |

## El Excel, hoja por hoja

El archivo está en [`docs/ProyectoTalentoTech-JulianSusik2.xlsx`](docs/ProyectoTalentoTech-JulianSusik2.xlsx).

| Hoja | Para qué sirve |
|---|---|
| Storytelling | Contexto del usuario y del problema que resuelve el sitio |
| Responsive | Validación de la vista en Desktop (1920x1080), Tablet (768x1024) y Móvil (390x844) |
| Requerimientos | Épicas, features, user stories y criterios de aceptación |
| Plan de Pruebas | Alcance, objetivos, estrategia, recursos y cronograma |
| Test Set | Agrupación de los casos por user story |
| Test Cases | Los 14 casos: precondiciones, datos, pasos y resultado esperado |
| Ejecución de pruebas | Resultado de cada caso, con enlace a su evidencia |
| Bug Report | Los 9 defectos con pasos para reproducir, severidad y estado |
| Cobertura | Casos diseñados y ejecutados por funcionalidad, y criterios de salida |
| Métricas | Indicadores de ejecución, defectos por severidad y propuestas de mejora |
| Reporte QA | Resumen final del ciclo y estado del sistema |
| Tipos de prueba y Metodologías | Referencia teórica usada en el proyecto |

> **Los enlaces de evidencia** del Excel abren las capturas de este repositorio. Si Excel muestra un aviso de seguridad o el enlace no abre, hacer clic en **Habilitar edición**.

## Cómo trabajé

1. Definí el alcance del Sprint 1 y los requerimientos con criterios de aceptación.
2. Diseñé casos positivos, negativos y exploratorios a partir de las user stories.
3. Ejecuté las pruebas de forma manual en Chrome, con DevTools para emular Tablet (iPad Mini) y Móvil (iPhone 12 Pro).
4. Documenté cada defecto en el Bug Report y lo vinculé con su caso y su captura.
5. Consolidé cobertura, métricas y el reporte final.

**Herramientas:** Jira + Zephyr, Excel, Chrome DevTools, GitHub.

## Alcance

**Incluido:** registro de usuario, subida de CV, verificación de email, login, recuperación de contraseña y formulario de contacto.

**Fuera del Sprint 1:** integraciones de pago, panel de administración de empresas y notificaciones push.

## Limitaciones conocidas

- **Postulación a empleo** está en el alcance, pero no tiene casos de prueba en este ciclo.
- **Contacto en Tablet y Móvil** no tiene capturas: el sitio de práctica fue rediseñado y no pude repetir esas pruebas. Las capturas de responsividad restantes son de la versión anterior al rediseño.
- Los casos **TC-005** y **TC-010** quedaron bloqueados, como se explicó arriba.
- Los datos personales de las capturas fueron tapados. Los emails que aparecen en los casos son de prueba.
