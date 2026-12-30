# Plataforma curricular · Colegio Montessori

**URL pública:** https://TU_USUARIO.github.io/NOMBRE_DEL_REPOSITORIO/  

**Equipo:** Laura  
**Programa:** Maestría en Innovación Docente  
**Materia de referencia:** Proyectos Institucionales y Concreción Curricular

> El Colegio Montessori de este proyecto es una institución **ficticia** de nivel Superior. Todos los datos son inventados y se usan con fines académicos.

## ¿Qué es?

Es una plataforma web para **analizar, diseñar y evaluar** el currículo. Reúne en un solo sitio la información de alumnos, plan de estudios, estrategias pedagógicas, evaluación y formación docente.

## Módulos

| Módulo | Archivo | Qué hace | Clave |
|---|---|---|---|
| Inicio | `index.html` | Menú para entrar a cada módulo. | No |
| Alumnos | `alumnos.html` | Muestra desempeño por competencia, necesidad de atención y adaptación curricular. Permite buscar, filtrar, agregar y editar. | Para ver y editar |
| Plan de estudios | `plan-estudios.html` | Muestra competencias, asignaturas y la matriz competencia × asignatura. Permite editar. | Solo para editar |
| Estrategias | `estrategias.html` | Consulta estrategias pedagógicas por competencia, asignatura y tipo de actividad. Permite agregar y editar. | Solo para editar |
| Evaluación | `evaluacion.html` | Muestra un tablero de barras, los resultados y la rúbrica de cuatro niveles. Permite capturar y editar resultados. | Solo para editar |
| Formación docente | `formacion.html` | Muestra los cursos para el profesorado. Permite agregar y editar. | Solo para editar |

## ¿Cómo se conectan?

### Conexión técnica

```
Páginas web (GitHub Pages)  <-->  Google Apps Script  <-->  Hoja de cálculo de Google
```

- **GitHub Pages** publica las páginas.
- **Google Apps Script** recibe las peticiones, lee los datos y guarda los cambios.
- **La hoja de cálculo de Google** es la base de datos. Los cambios hechos en ella se ven en la web al actualizar.

### Conexión curricular

Los módulos comparten identificadores:

| Identificador | Representa | Relaciona |
|---|---|---|
| `ID_COMPETENCIA` | Competencia | Plan de estudios, estrategias, evaluación y formación |
| `ID_ASIGNATURA` | Asignatura | Plan de estudios, estrategias, evaluación y formación |
| `ID_ALUMNO` | Alumno | Alumnos y evaluación |
| `ID_INDICADOR` | Indicador | Rúbrica y resultados |

La secuencia es: **necesidad → competencia → asignatura y estrategia → evaluación → mejora y formación docente**.

## Cómo usarla

1. Abre la URL pública.
2. Elige un módulo en el menú.
3. Para modificar información, pulsa **Editar** o **Agregar** y escribe la clave.
4. Guarda los cambios y verifica el mensaje de confirmación.

## Privacidad y limitaciones

- La clave **no** se publica en este repositorio.
- Los módulos abiertos, incluidos los resultados con ID de alumno, pueden verlos todas las personas con el enlace.
- Es un prototipo académico. **No debe usarse con datos personales reales.**

## Declaración de uso de inteligencia artificial

Se utilizó Claude, de Anthropic, para generar el código, los datos ficticios y la documentación. El equipo es responsable de revisar y validar el contenido.

## Fuentes

Anthropic. (2026). *Claude* [Modelo de lenguaje grande]. https://claude.ai

GitHub. (s. f.). *What is GitHub Pages?* GitHub Docs. https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages

Google. (s. f.-a). *Content Service*. Google for Developers. https://developers.google.com/apps-script/guides/content

Google. (s. f.-b). *Web Apps*. Google for Developers. https://developers.google.com/apps-script/guides/web
