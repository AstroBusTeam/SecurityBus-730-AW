## Capítulo V: Product Implementation, Validation & Deployment

### 5.1. Software Configuration Management

#### 5.1.1. Software Development Environment Configuration

Para establecer el entorno de desarrollo del software, se han seleccionado diferentes herramientas, plataformas y guías de trabajo. La siguiente tabla muestra cada recurso utilizado, junto con la finalidad que cumple dentro del proyecto y el medio mediante el cual se puede acceder a este.

| Proceso | Recurso o plataforma | Finalidad | Medio de acceso o Enlace |
|---------|----------------------|-----------|--------------------------|
|Especificación de requisitos|Convenciones Gherkin|Definir condiciones de aceptación y criterios funcionales de manera clara y precisa| [Guía Gherkin](https://cucumber.io/docs/gherkin/)
|Desarrollo Landing Page| Visual Studio Code | Desarrollar, modificar y optimizar el código fuente de la aplicación web|[Visual Studio Code](https://code.visualstudio.com/)|
|Administrador de versiones| Git | Controlar las modificaciones realizadas y administrar las diferentes versiones del proyecto|[Git](https://git-scm.com/)|
|Diseño de experiencia e interfaz| Figma | Elaborar prototipos y organizar visualmente la interfaz de usuario|[Figma](https://figma.com)|
|Publicación y despliegue| Github Pages | Publicar y alojar la página web para permitir su acceso en línea|[Github Pages](https://pages.github.com/)|
|Planificación y gestión del proyecto| Jira Software | Administrar el Product Backlog, planificar los Sprints y realizar el seguimiento de las actividades mediante una metodología ágil|[Jira](https://www.atlassian.com/es/software/jira)|
|Diagramas| PlantUML | Crear representaciones UML relacionadas con la estructura y funcionamiento del sistema|[PlantUML](https://plantuml.com/)|
|Modelado de procesos| UXPressia | Desarrollar herramientas de análisis UX enfocadas en las necesidades y experiencia del usuario|[UXPressia](https://uxpressia.com/)|

#### 5.1.2. Source Code Management

El control del código fuente se realizará mediante GitHub, utilizado como repositorio central para almacenar el proyecto y facilitar el trabajo colaborativo. Además de permitir que los integrantes trabajen sobre una misma base de código, esta plataforma proporciona un historial de las modificaciones realizadas, lo que permite identificar los cambios efectuados durante el desarrollo y mantener su trazabilidad.

Para organizar el proceso de desarrollo, el equipo ha establecido un flujo de trabajo que combina elementos de Git Flow con prácticas de GitHub Flow. Esta organización busca separar adecuadamente el desarrollo de nuevas funcionalidades, la integración de cambios y la gestión de versiones estables, permitiendo que el proyecto pueda incorporar progresivamente nuevas características sin perder el control sobre el código existente.

La estrategia de ramas definida para el proyecto se distribuye de la siguiente manera:

**main:** mantiene la versión estable del sistema que está preparada para ser desplegada.<br>
**develop:** funciona como rama de integración de los avances antes de incorporarlos a la versión estable.<br>
**feature/:** se emplea para desarrollar funcionalidades nuevas o realizar mejoras específicas.<br>
**hotfix/:** se utiliza para solucionar problemas urgentes encontrados en la versión desplegada.

El desarrollo de una nueva funcionalidad comienza creando una rama independiente a partir de develop. Esta forma de trabajo permite que cada modificación sea desarrollada de manera aislada, reduciendo la posibilidad de afectar otras partes del proyecto mientras se encuentra en proceso de implementación.

Una vez que la funcionalidad o corrección ha sido completada, el resultado se incorpora mediante un Pull Request. Antes de realizar la fusión, los demás integrantes pueden revisar los cambios efectuados. De esta manera, la integración no depende únicamente del desarrollador que realizó la modificación, sino que también incorpora una instancia de revisión colaborativa.

**Convención para los commits**

Como complemento al manejo de ramas, se utilizará Conventional Commits para mantener una estructura uniforme en los mensajes de confirmación. Esto permite reconocer rápidamente qué tipo de modificación se realizó y facilita la consulta posterior del historial del proyecto.

Los prefijos considerados son:

| Prefijo | Uso |
|---------|-----|
| **feat** | Incorporación de una nueva funcionalidad. |
| **fix** | Corrección de un error existente. |
| **docs** | Actualización o modificación de documentación. |
| **refactor** | Reorganización o mejora interna del código sin modificar su funcionalidad. |
| **style** | Cambios relacionados con el formato o estilo del código. |
| **test** | Creación o modificación de pruebas. |

**Esquema de versionado**

El proyecto también empleará Semantic Versioning, representado mediante el formato MAJOR.MINOR.PATCH. Este mecanismo permitirá identificar de forma ordenada la evolución de las versiones y diferenciar los cambios realizados según su impacto sobre el sistema.

En conjunto, el uso de GitHub, la estrategia de ramas, los Pull Requests, Conventional Commits y Semantic Versioning proporciona una estructura de trabajo que facilita el control de las modificaciones y la colaboración entre los integrantes. Asimismo, estas prácticas contribuyen a que el código pueda mantenerse y ampliarse de forma organizada durante las siguientes iteraciones del proyecto.

#### 5.1.3. Source Code Style Guide & Conventions
Para evitar diferencias innecesarias en la forma de desarrollar los distintos componentes del sistema, se establecen criterios comunes de programación. Estas reglas serán aplicadas a los lenguajes empleados en el proyecto: HTML, CSS, JavaScript y C#.

Una de las reglas generales consiste en utilizar el inglés para nombrar variables, clases, archivos, comentarios técnicos y elementos de la documentación interna. Con ello se busca mantener una nomenclatura uniforme y facilitar la comprensión del código independientemente del integrante que lo revise o modifique.

Las convenciones adoptadas toman como referencia buenas prácticas provenientes de Google Style Guides, MDN JavaScript, MDN JavaScript Guidelines y Microsoft C# Coding Conventions. También se consideran criterios relacionados con la accesibilidad y la legibilidad del código.

**HTML**

La construcción de la interfaz se realizará mediante HTML5 semántico, buscando que los elementos del documento tengan una organización lógica y que el contenido sea accesible.

Para ello, se tendrán en cuenta las siguientes reglas:

+ Las secciones principales utilizarán etiquetas semánticas como &lt;header&gt;, &lt;nav&gt;, &lt;main&gt;, &lt;section&gt;, &lt;article&gt; y &lt;footer&gt;.
+ Las etiquetas y atributos HTML se escribirán en minúsculas.
+ Todas las etiquetas deberán cerrarse correctamente.
+ Las imágenes incluirán el atributo alt para proporcionar información alternativa y favorecer la accesibilidad.
+ Cuando corresponda, las imágenes definirán sus dimensiones mediante width y height.
+ El documento HTML establecerá lang="en" en la etiqueta &lt;html&gt;.
+ Se incluirán elementos básicos de metadatos, entre ellos &lt;title&gt; y &lt;meta name="descripcion"&gt;.
+ Se evitará incorporar estilos y scripts directamente dentro del HTML cuando no sea necesario.

Ejemplo:
```HTML
<section class="hero-banner">
    <img src="banner.jpg" alt="Main promotional banner" width="1200" height="600">
</section>
```

**CSS**

Los estilos estarán organizados de manera modular, procurando que puedan reutilizarse y mantenerse con facilidad. Para la nomenclatura de las clases se utilizará kebab-case y se aplicará la metodología BEM (Block Element Modifier) para establecer una estructura coherente.

También se seguirán estos criterios:

+ Utilizar nombres de clases descriptivos.
+ Organizar las propiedades CSS siguiendo una secuencia lógica relacionada con el layout, box model, tipografía y apariencia visual.
+ Priorizar unidades relativas como rem, %, vh y vw.
+ No especificar unidades cuando el valor establecido sea cero.
+ Diseñar bajo un enfoque mobile-first para facilitar la adaptación a diferentes tamaños de pantalla.
+ Centralizar las variables reutilizables dentro de :root.

Ejemplo: 

```CSS
:root{ 
--primary-color: #2563eb; 
--secondary-color: #64748b; 
} 
.main-header{ 
    padding: 1rem; 
    background-color: var(--primary-color); 
}
```

**JavaScript**

En el caso de JavaScript, las convenciones estarán orientadas a mantener una estructura clara y facilitar la reutilización y modificación del código.

Se aplicarán las siguientes reglas:

+ Las variables y funciones utilizarán camelCase.
+ Las clases y constructores utilizarán PascalCase.
+ Para declarar variables se emplearán const y let, evitando var.
+ Las funcionalidades se distribuirán en archivos independientes de acuerdo con su responsabilidad.
+ Los eventos se gestionarán mediante addEventListener() en lugar de utilizar eventos directamente en el HTML.
+ Los comentarios se reservarán principalmente para explicar fragmentos cuya lógica sea compleja o poco evidente.
+ Los nombres de las funciones deberán describir la acción que realizan.

Ejemplo:

```JavaScript
const submitButton = document.querySelector("#submit-button"); 
function validateForm(){ 
    return true; 
}
```

**C#**

Para los componentes relacionados con el backend y la lógica de negocio se seguirán las convenciones recomendadas para C# por Microsoft.

Entre los principales criterios se encuentran:

+ Aplicar PascalCase a clases, métodos y propiedades.
+ Utilizar camelCase para variables locales y parámetros.
+ Nombrar los métodos mediante expresiones descriptivas que representen acciones.
+ Considerar el principio Single Responsibility Principle (SRP) para distribuir adecuadamente las responsabilidades.
+ Evitar líneas excesivamente extensas para facilitar la lectura.
+ Incorporar comentarios breves en métodos críticos cuando sea necesario.
+ Organizar los componentes utilizando las capas controllers, services, repositories y models.

Ejemplo:
```C#
public class UserService { 
    public bool ValidateCredentials(string userEmail, string password) { 
        return true; 
        } 
    }
```

**Gherkin**

Para expresar los criterios de aceptación y estructurar las pruebas funcionales se empleará Gherkin. Su utilización permitirá describir el comportamiento esperado del sistema mediante una estructura comprensible tanto para los integrantes técnicos como para los stakeholders.

Los escenarios deberán cumplir con las siguientes condiciones:

Seguir la estructura Given-When-Then.
Utilizar un lenguaje comprensible para personas sin conocimientos técnicos.
Contar con títulos específicos que permitan identificar fácilmente el escenario.
Emplear Scenario Outline cuando sea necesario representar diferentes casos que mantengan una estructura similar.

Ejemplo:

```gherkin
Feature: User Login 
Scenario: Sucessful login 
    Given the user is on the login page 
    When the user enters valid credential 
    Then the system should redirect to the dashboard
```

**Principios generales de codificación**

Además de las reglas específicas para cada lenguaje, el desarrollo se orientará mediante cinco principios generales:

+ Readability First: priorizar que el código pueda entenderse fácilmente.
+ Consistency: conservar criterios de desarrollo uniformes en toda la solución.
+ Modularity: separar las responsabilidades en módulos claramente definidos.
+ Scalability: mantener una estructura que pueda soportar el crecimiento futuro del sistema.
+ Maintainability: facilitar la corrección, modificación y evolución del código.

#### 5.1.4. Software Deployment Configuration

**Despliegue de la Landing Page**

La Landing Page será desarrollada utilizando HTML, CSS y JavaScript y posteriormente publicada mediante GitHub Pages. Para ello, primero será necesario mantener correctamente organizados los archivos dentro del repositorio remoto.

**Organización del repositorio**

El archivo index.html deberá encontrarse directamente en la raíz del repositorio, debido a que será utilizado como archivo inicial durante el proceso de publicación. Los recursos complementarios se distribuirán en carpetas independientes según su función, permitiendo diferenciar los estilos, scripts e imágenes y facilitando el mantenimiento posterior.

La estructura prevista será la siguiente:

```
/ 
|---index.html 
|---css/ 
|   |__ styles.css 
|---js/ 
|  |__ main.js 
|---assets/ 
|       |__ images/
```
**Configuración de GitHub Pages**

Una vez que los archivos se encuentren disponibles en el repositorio, se configurará GitHub Pages como servicio de publicación de la Landing Page.

La configuración contempla las siguientes acciones:

1. Acceder al repositorio del proyecto en GitHub.
2. Ingresar a Settings.
3. Seleccionar la sección Pages.
4. Establecer la rama main como fuente de publicación.
5. Seleccionar la carpeta raíz /root como directorio de despliegue.
6. Guardar la configuración.

Después de completar la configuración, GitHub realizará automáticamente el proceso necesario para generar y publicar el sitio.

**Acceso a la versión publicada**

Cuando el despliegue haya finalizado, GitHub proporcionará una dirección pública desde la cual será posible acceder a la Landing Page.

La estructura esperada de la dirección será:

```
https://<usernanme>.github.io/<repository-name>/
```

Esta dirección corresponderá al acceso público de la versión oficial del producto.

**Actualización del sitio**

El proceso de despliegue también contempla las futuras modificaciones realizadas por el equipo. Cada cambio efectuado en la Landing Page deberá registrarse mediante un nuevo commit y enviarse al repositorio.

Cuando los cambios sean incorporados a la rama principal, GitHub Pages actualizará automáticamente el contenido publicado. Así, la versión disponible en línea podrá mantenerse sincronizada con la versión estable más reciente del código fuente.


### 5.2. Landing Page, Services & Applications Implementation

#### 5.2.1. Sprint 1

##### 5.2.1.1. Sprint Planning 1
Para este primer Sprint, el equipo estableció como objetivo principal la implementación y despliegue de la primera versión de la Landing Page.

| Campo | Detalle |
|-------|---------|
| Sprint # | Sprint 1 |
| Date | 2026-09-06 |
| Time | 05:00 PM |
| Location | Reunión virtual vía Google Meet |
| Prepared By | Pillaca Gonzales, Andy Saúl |
| Attendees | Justo Yauricasa, Alexander Paolo / Pillaca Gonzales, Andy Saúl /Alvarado Millan, Boris / Martinez Ramos, Bryan Felix / Nawrocki Loureiro, Ian Andre |
| Sprint N-1 Review Summary | Dado que este es el Sprint inicial del proyecto, no se cuenta con un ciclo anterior para revisión. En consecuencia, la implementación del producto comienza formalmente desde sus cimientos. |
| Sprint N-1 Retrospective Summary | Al tratarse de la iteración inicial, no se cuenta con un proceso de retrospectiva previo. No obstante, el equipo estableció el compromiso de asegurar una comunicación fluida y acatar los plazos previstos. |
| Sprint 1 Goal | Nos enfocamos en el desarrollo y lanzamiento de la primera versión de la Landing Page, orientada a comunicar nuestra propuesta de valor: mejorar la seguridad y monitorieo en el transporte público. Consideramos que transmite con claridad los beneficios del sistema a potenciales clientes, lo cual se validará cuando el sitio esté en línea, cuente con todas las secciones clave y permita una navegación fluida. |
| Sprint N Velocity | 09 |
| Sum of Story Points | 09 |

##### 5.2.1.2. Aspect Leaders and Collaborators

| Team Member | GitHub Username | Configuración del Repositorio y CI/CD (L/C) | Estructura Base del Landing Page (L/C) | Funcionalidades Interactivas (L/C) | Corrección de Contenido (L/C) |
|------------|-----------------|---------------------------------------------|----------------------------------------|-----------------------------------|-------------------------------|
| Alvarado Millan, Boris | borisalvaradomillanPE | L | C | C | C |
| Justo Yauricasa, Alexander Paolo | AlexanderrJusto | C | C | C | L |
| Martinez Ramos, Bryan Felix | BryanMR1 | C | L | L | C |
| Pillaca Gonzales, Andy Saúl | apillacag | C | C | C | L |
| Nawrocki Loureiro, Ian Andre | IanNaw | C | C | C | L |

##### 5.2.1.3. Sprint Backlog 1
Se presenta el desglose tecnico de las historias seleccionadas para esta iteracion inicial. El proposito prioritario del Sprint abarca el despliegue de la pagina de aterrizaje y el cimiento de la arquitectura tecnologica del proyecto. Seguidamente, se incluye la imagen del tablero de Trello y la tabla de estados correspondiente a los elementos de trabajo.

<img src="docs/assets/Cap5/EvidenciaTrello.png">

link: https://trello.com/invite/b/6aada76451c89821aa1c576d/ATTI9ede0c7d6fa24ae911466aeadaa1cec5C94715BC/sprint-1-astrobusteam 

| Sprint # | Sprint 1 | | | | | | |
|----------|----------|-|-|-|-|-|-|
| **User Story** | | **Work-item / Task** | | | | | |
| Story Id | Story Title | Task Id | Task Title | Task Description | Estimation (Hours) | Assigned To | Status (To-do / In-Process / To-Review / Done) |
| US29 | Segmento al que apunta la solución | T-01 | Segmento al que apunta | Mostramos a como y andonde apunta nuestro sistema. | 2 | Alvarado Millan, Boris | Done |
| US37 | Problemática del transporte en la landing page | T-02 | Problematica | Mostrar la desbentajas del traspodte publico sin nuestro aplicacativo. | 2 | Justo Yauricasa, Alexander Paolo | Done |
| US38 | Propuesta de valor en la landing page | T-03 | Propuesta de valor | Mostrar los valores que tiene nuestra aplicativo en el trasporte publico. | 1 | Martinez Ramos, Bryan Felix | Done |
| US45 | Beneficios del sistema en la landing page | T-04 | Beneficios | Mostrar los beneficios que tiene nuestra aplicativo en el trasporte publico. | 1 | Pillaca Gonzales, Andy Saúl | Done |
| US46 | Equipo detrás de la solución | T-05 | Equipo | Mostramos las soluciones que tene nuestro aplicatico en el traspote publico | 2 | Nawrocki Loureiro, Ian Andre | Done |
| US30 | Mision y vision de la startup | T-06 | Mision y vision | Mostromos la vision y mision en la Landing Page. | 1 | Pillaca Gonzales, Andy Saúl | Done |


##### 5.2.1.4. Development Evidence for Sprint Review

En este primer Sprint el equipo implementó la landing page. Todo el trabajo se desarrolló sobre ramas feature/* que se integraron a develop mediante Pull Requests revisados. A continuación se listan los commits más representativos del sprint.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SecurityBus-730-AW | feature/00-chapter-01 | ce1b67ea7c64e009aa307b91b9498b2e4d3211fd | docs: Merge chapter 1 | Merge branch 'feature/00-chapter-01' of https://github.com/AstroBusTeam/SecurityBus-730-AW into feature/00-chapter-01 | 10/09/2026 |
| SecurityBus-730-AW | feature/10-chapter-02 | e4c0da51c90fd37c8a59aa353c58aa894d881e12 | fix: fix a litle problem in the document | - | 11/09/2026 |
| SecurityBus-730-AW | feature/chapter-3 | 0e8fbc867149f98f4a5e1b9058293ccb81b53b93 | docs: Merge chapter 3 | Merge branch 'feature/chapter-3' into develop| 10/09/2026 |
| SecurityBus-730-AW | feature/chapter-04 | 9063bdf2ee33ae22be820af08c69f8ebb2443b58 | Docs: Create Event Storming | -| 10/09/2026 |
| SecurityBus-730-AW | feature/chapter-05 | 8d75682360fd891997329ce480af8349b238b4a8 | Docs:Event Storming folder created | -| 11/09/2026 |

##### 5.2.1.5. Execution Evidence for Sprint Review

Durante el primer Sprint, la prioridad del equipo fue la implementación y el lanzamiento de la primera versión de la página. El propósito central fue posicionar la propuesta de valor en materia de seguridad para el transporte público mediante una estructura que abarca desde la presentación general y los beneficios, hasta testimonios, funcionalidades clave y canales de contacto. 

La Landing Page incluye las siguientes secciones:

- **Hero:** Sección inicial que presenta el mensaje principal "Protege tu ruta, asegura tu futuro" e incorpora los accesos "Empezar ahora" y "Ver características" para orientar al usuario hacia las principales opciones de la plataforma.

![Hero](docs/assets/Cap5/LP_Evidencia/Hero2.png)

- **Caracteristicas:** Presenta las funciones principales de SecurityBus, como la validación del conductor mediante código QR, el botón de pánico para situaciones de emergencia, el control de pasajeros a bordo y el seguimiento de la unidad durante el recorrido.

![Hero](docs/assets/Cap5/LP_Evidencia/Caracteristicas.png)

- **Funcionalidad** Expone de forma resumida el funcionamiento de SecurityBus, abarcando desde la verificación del conductor hasta las acciones previstas ante una situación de emergencia.

![Hero](docs/assets/Cap5/LP_Evidencia/Funcionalidad.png)

- **Navegacion:** Barra de navegación que facilita el acceso a las distintas secciones disponibles en la Landing Page de SecurityBus.

![Hero](docs/assets/Cap5/LP_Evidencia/Navegacion.png)

- **Estadistica:** Muestra datos relevantes que permiten contextualizar los principales problemas relacionados con la seguridad en el transporte público.

![Hero](docs/assets/Cap5/LP_Evidencia/Estadistica.png)

- **Interfaz:** Utiliza una apariencia moderna en modo oscuro, acompañada de elementos visuales y tonalidades contrastantes que refuerzan la identidad de SecurityBus.

![Hero](docs/assets/Cap5/LP_Evidencia/Interfaz.png)

Link a la Landing Page: [SecurityBus Landing Page](https://astrobusteam.github.io/SecurityBus-landing-page-aw/)

##### 5.2.1.6. Services Documentation Evidence for Sprint Review

En el Sprint 1 de SecurityBus, el desarrollo estuvo centrado únicamente en la construcción de la Landing Page estática. Durante esta etapa no se implementaron servicios web, por lo que aún no se dispone de endpoints que requieran documentación. El desarrollo y la documentación de estos servicios se abordarán en los siguientes Sprints.

##### 5.2.1.7. Software Deployment Evidence for Sprint Review

Las funcionalidades desarrolladas durante este Sprint comprenden tanto la estructura principal de navegación como distintos elementos destinados a mejorar la experiencia del usuario en la Landing Page de SecurityBus. Para su construcción se estableció una organización basada en componentes reutilizables, un sistema de enrutamiento y estilos globales alineados con la identidad visual definida previamente para el proyecto.

El proceso de desarrollo se gestionó mediante Git Flow, utilizando ramas específicas para trabajar las diferentes funcionalidades antes de incorporarlas al proyecto mediante pull requests. Esta metodología permitió mantener una adecuada organización del código y facilitar el trabajo colaborativo entre los integrantes del equipo de AstroBus, quienes participaron en las distintas actividades relacionadas con el desarrollo front-end.

Asimismo, se realizaron ajustes orientados al diseño responsive, buscando que la Landing Page pueda visualizarse correctamente en distintos tamaños de pantalla. También se consideraron aspectos relacionados con el rendimiento y la accesibilidad web, tomando como referencia los estándares WCAG para ofrecer una interfaz más accesible a los diferentes usuarios vinculados con la propuesta de SecurityBus.

- 1: Primera funcionalidad: Implementación de la sección Hero, encargada de presentar el propósito principal de SecurityBus, acompañada de indicadores relacionados con el impacto de la propuesta y botones de llamada a la acción.
- 2: Segunda funcionalidad: Desarrollo de la sección de Características, donde se presentan las seis funcionalidades principales del sistema: Verificación QR, Botón de Pánico, Conteo de Pasajeros, Monitoreo Real, Alertas Inteligentes y Soporte 24/7.
- 3: Tercera funcionalidad: Incorporación de la sección ¿Cómo funciona SecurityBus?, en la que se explica el funcionamiento general de la propuesta mediante cuatro etapas: Inicio de Turno, Monitoreo Constante, Alerta Inmediata e Intervención.

---

### Despliegue en GitHub Pages

1. Se creó el repositorio público en la organización de GitHub del equipo SecurityBus y se subió el código fuente de la landing page construida con React + Vite.
   
2. En el repositorio. Dentro de **Pages**, como origen de publicación, se guardaron los cambios para activar la publicación automática.
   
3. Se configuraron los archivos necesarios para que los assets funcionen correctamente bajo el subdominio de GitHub Pages.
   
4. Se creó el archivo de workflow para automatizar el build y despliegue mediante GitHub Actions cada vez que se realice un push a la rama
   
5. Una vez activado el despliegue, GitHub Pages generó la URL pública del sitio desde donde cualquier usuario puede acceder a la landing page de SecurityBus sin necesidad de credenciales.
    
---

##### 5.2.1.8. Team Collaboration Insights during Sprint

Durante el Sprint 1, los integrantes del equipo AstroBus participaron de manera conjunta en el desarrollo de la Landing Page de SecurityBus, quedando sus aportes registrados mediante los commits realizados en el repositorio del proyecto. Las actividades fueron distribuidas entre los miembros del equipo, permitiendo avanzar de forma organizada en la implementación de las diferentes secciones, funcionalidades, contenido y aspectos visuales de la página.

Para administrar los cambios realizados durante el desarrollo, el equipo utilizó GitFlow como estrategia de control de versiones. El trabajo se realizó principalmente sobre la rama develop, utilizando ramas específicas para cada capitulo. 
Posteriormente, los cambios fueron integrados mediante Pull Requests, permitiendo revisar las modificaciones antes de incorporarlas a las ramas principales del proyecto.

![Contribuciones](docs/assets/Cap5/Contributions.png)


#### 5.2.2. Sprint 2

##### 5.2.2.1. Sprint Planning 2

| Sprint # | Sprint 2 |
| :--- | :--- |
| **Sprint Planning Background** | |
| Date | 27/09/2026 |
| Time | 5:30 PM |
| Location | Virtual |
| Prepared By | Justo Yauricasa, Alexander Paolo |
| Attendees (to planning meeting) | Pillaca Gonzales, Andy Saúl<br>Justo Yauricasa, Alexander Paolo |
| **Sprint 1 Review Summary** | Durante este sprint, el equipo se enfocó en el desarrollo e implementación de la interfaz de usuario (UI) de la aplicación web SecurityBus y en una Fake API RESTful que simula el backend. Se logró maquetar, diseñar e integrar la experiencia visual, que incluyó componentes interactivos, vistas de reportes, mapa de alertas, flujos de navegación y el monitoreo de velocidad de los servicios con evaluación de conducta del conductor, sentando la base frontend de la plataforma. Además, se expusieron por API los servicios técnicos de validación de conductores (TS01), apertura de servicio (TS02), emisión de alertas (TS03), actualización del conteo (TS04), consulta del estado de la unidad (TS06) y cierre de servicio (TS08), verificados con 29 pruebas sobre los siete recursos de la API|
| **Sprint 1 Retrospective Summary** | El equipo demostró una gran capacidad de ejecución para manejar el alto volumen de tareas visuales, y el uso de componentes reutilizables agilizó significativamente el desarrollo. Como punto de mejora, identificamos que en los próximos sprints debemos optimizar la coordinación entre los integrantes para el desarrollo. |
| **Sprint Goal & User Stories** | |
| **Sprint 2 Goal** | Completar el diseño y la maquetación frontend de la aplicación web SecurityBus, incluyendo el monitoreo de velocidad de los servicios, y exponer mediante una Fake API RESTful desplegada los servicios técnicos (Technical Stories) de validación de conductores, apertura y cierre de servicio, actualización del conteo de pasajeros, consulta del estado de la unidad y emisión de alertas, garantizando que las interfaces sean funcionales a nivel visual, responsivas y alineadas con la guía de estilos, y dejando el proyecto listo para la integración con los servicios del backend. |
| **Sprint 2 Velocity** | 125 |
| **Sum of Story Points** | 125 |

##### 5.2.2.2. Aspect Leaders and Collaborators

Durante el desarrollo del Sprint 2, se han identificado distintos aspectos funcionales relacionados al diseño y construcción de la aplicación web de SecurityBus. Con el objetivo de organizar el trabajo del equipo de manera eficiente, se ha elaborado una matriz de Liderazgo y Colaboración (LACX), donde se asigna a cada integrante el rol de líder (L) en los módulos clave del desarrollo que se le han asignado, y el rol de colaborador (C) en otros aspectos. 

Los aspectos definidos para este Sprint, son:

1. **Apartado de Login:** Registro e inicio de sesión.
2. **Apartado de Dashboard:** Monitoreo de distancia, tiempo, pasajeros, dinero recaudado, ruta y botón de finalizar.
3. **Gestión de flota:** Creación de conductor y buses. Además, la vinculación del conductor con el bus.
4. **Botón de alarma:** Botón que muestra el peligro de un conductor, su ubicación y su estado.
5. **Registros de alarma:** Visualización de registros de alarmas y sus estados.
6. **Mapa:** Mostrar las alertas en el mapa.
7. **Sistema de notificaciones:** Envío de alerta a los busces cercanos.
8. **Fake API y Technical Stories:** Servicios por API (TS01, TS02, TS03, TS04, TS06 y TS08) y su despliegue.

A continuación, se presenta la matriz de responsabilidades del equipo:

| Team Member (Last Name, First Name) | GitHub Username | Login | Dashboard | Fleet management | Alarm button | Alarm Logs | Map | Notification system | Fake API y TS |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Justo Yauricasa, Alexander Paolo | AlexanderrJusto | L | L | L | C | C | C | C | L (conductores, turnos) |
| Pillaca Gonzales, Andy Saúl | apillacag | C | C | C | L | L | L | L | L (alertas, vehículos) | 

**Nota:** Distribución de responsabilidades de los integrantes del equipo durante el Sprint 2, indicando el liderazgo (L) y la colaboración (C) en cada funcionalidad desarrollada.

##### 5.2.2.3. Sprint Backlog 2

| User Story Id | User Story Title | Work Item/Task Id | Work Item/Task Title | Description | Estimation | Assigned To | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| US-01 | Autenticación del conductor al iniciar la jornada | T01 | UI Autenticación Conductor | Maquetación e ingreso de código. | 3h | Alexander Justo | To Do |
| US-14 | Verificación de habilitación del conductor | T08 | Lógica Verificación Habilitación | Validación de permisos del conductor. | 3h | Alexander Justo | To Do |
| US-15 | Vínculo entre conductor y unidad | T09 | Registro Asignación Conductor | Asociación del conductor a la unidad. | 3h | Alexander Justo | To Do |
| US-02 | Apertura del registro de servicio | T02 | UI Apertura Servicio | Botón para iniciar el servicio. | 2h | Alexander Justo | To Do |
| US-03 | Envío de alerta desde la unidad | T03 | UI Botón de Alerta | Botón de pánico silencioso. | 3h | Andy Pillaca | To Do |
| US-04 | Notificación de la alerta a la central | T04 | Servicio Recepción Alerta | Envío de alerta a la central. | 4h | Andy Pillaca | To Do |
| US-42 | Ubicación asociada al evento | T20 | Captura GPS en Alerta | Captura de ubicación GPS. | 3h | Andy Pillaca | To Do |
| US-05 | Persistencia del evento de emergencia | T05 | Persistencia de Alertas | Guardado del evento de alerta. | 3h | Andy Pillaca | To Do |
| US-23 | Acuse de recepción de la alerta | T11 | Módulo Acuse de Recibo | Registro de confirmación de alerta. | 3h | Andy Pillaca | To Do |
| US-24 | Reenvío de alertas sin confirmar | T12 | Mecanismo Reintentos Alerta | Reintento de envío no confirmado. | 4h | Andy Pillaca | To Do |
| US-40 | Clasificación de alertas por gravedad | T19 | Priorización de Alertas | Asignación de nivel de prioridad. | 3h | Andy Pillaca | To Do |
| US-33 | Difusión de la alerta a varios destinatarios | T17 | Servicio Multidifusión Alertas | Envío a múltiples destinatarios. | 4h | Andy Pillaca | To Do |
| US-43 | Seguimiento de la unidad asignada | T21 | UI Mapas y Seguimiento GPS | Visualización GPS en mapa. | 5h | Andy Pillaca | To Do |
| US-06 | Conteo automático de ocupantes | T06 | Integración Sensores Pasajeros | Conteo de pasajeros a bordo. | 4h | Alexander Justo | To Do |
| US-07 | Disponibilidad del conteo para reportes | T07 | API Consulta Ocupación | Consulta del número de ocupantes. | 2h | Alexander Justo | To Do |
| US-25 | Cierre del registro de servicio | T13 | UI Cierre Servicio | Botón para finalizar el servicio. | 2h | Alexander Justo | To Do |
| US-26 | Consulta del estado del propio servicio | T14 | UI Estado de Servicio Conductor | Vista del estado actual del viaje. | 3h | Alexander Justo | To Do |
| US-27 | Tablero de estado de la flota | T15 | Dashboard Flota | Panel general de la flota. | 5h | Alexander Justo | To Do |
| US-16 | Revisión del historial de emergencias | T10 | UI Historial Emergencias | Listado de emergencias pasadas. | 4h | Andy Pillaca | To Do |
| US-28 | Seguimiento de la ocupación en operación | T16 | UI Reporte Ocupación Flota | Monitoreo del nivel de carga. | 4h | Alexander Justo | To Do |
| US-35 | Promedio de pasajeros por viaje | T18 | Cálculo Estadístico Ocupación | Cálculo promedio de pasajeros. | 3h | Alexander Justo | To Do |
| TS01 | Servicio de validación de conductores | T22 | API Validación Conductor | GET /drivers?employeeCode={código}: verifica identidad y estado del conductor. | 3h | Alexander Justo | To Do |
| TS02 | Servicio de apertura de servicio | T23 | API Apertura Servicio | POST /shifts: registra el turno y devuelve su identificador. | 3h | Alexander Justo | To Do |
| TS03 | Servicio de emisión de alertas | T24 | API Emisión Alertas | POST /alerts: registra la alerta con su ubicación y devuelve su identificador. | 3h | Andy Pillaca | To Do |
| TS04 | Servicio de actualización del conteo | T25 | API Actualización Conteo | PUT /shifts/{id}: actualiza pasajeros y velocidad del turno. | 2h | Alexander Justo | To Do |
| TS06 | Servicio de consulta del estado de la unidad | T26 | API Estado Unidad | GET /vehicles/{id}: devuelve estado y posición de la unidad. | 3h | Andy Pillaca | To Do |
| TS08 | Servicio de cierre de servicio | T27 | API Cierre Servicio | PUT /shifts/{id}: cierra el turno (estado finished) y registra su hora de término. | 2h | Alexander Justo | To Do |


**Nota:** Relación entre las historias de usuario y las Technical Stories (TS) del Sprint 2 y las tareas planificadas para su implementación incluyendo su estimación, responsable asignado y estado de ejecución

##### 5.2.2.4. Development Evidence for Sprint Review

En este segundo Sprint hemos realizado la implementación del frontend, donde todo el equipo ha aportado mediante la gestión de ramas. En la siguiente tabla se muestran los commits realizados.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| AstroBusTeam-FrontEnd | feature/iam | 2317a3abf7b753f4b52e65aed1632721b0c10258 | feature: add iam | -- | [06/10/2026] |
| AstroBusTeam-FrontEnd | feature/fleet | b4b01276395f339487e1b7b3fdb1e36e9536ef05 | feature: create the fleet component and functions | -- | [06/10/2026] |
| AstroBusTeam-FrontEnd | feature/operations | 830f93a480adb5f957ff975f007e2058a0b2fd88 | Merge pull request #3 from AstroBusTeam/feature/operations | -- | [06/10/2026] |
| AstroBusTeam-FrontEnd | feature/alerts | 5c51e4912c9308f6e14fa750d7a1e1316efe779d | Merge pull request #2 from AstroBusTeam/feature/alerts | -- | [06/10/2026] |
| AstroBusTeam-FrontEnd | feature/shared | 0a53309b6b74c59fb78f26beb44be9cb3cff9339 | Merge pull request #1 from AstroBusTeam/feature/shared | -- | [06/10/2026] |

##### 5.2.2.5. Execution Evidence for Sprint Review

En este Sprint se logró la primera versión funcional de la Web Application de SecurityBus. La aplicación permite que el conductor ingrese con su código de empleado, inicie y cierre su servicio, vea el mapa de su unidad y emita una alerta de emergencia con un solo botón. Del lado de la empresa, permite supervisar la flota desde el centro de control, administrar conductores, vehículos y asignaciones, revisar las alertas y consultar los destinatarios notificados. La interfaz está disponible en español e inglés mediante el selector de idioma del toolbar y se adapta a distintos tamaños de pantalla.

Verificación de identidad del conductor. El conductor ingresa su código de empleado (por ejemplo, SF-90210). El sistema valida que el conductor esté habilitado y tenga una asignación activa, y luego lo redirige al dashboard. Las demás rutas quedan protegidas si no existe una sesión.

![verificación de identidad del conductor](docs/assets/Cap5/sprint02/identity-verification.png)

Dashboard e inicio de servicio. Muestra la unidad y la ruta asignadas, permite iniciar el servicio y, al finalizar el turno, presenta el protocolo de cierre y el resumen del turno.

![dashboard](docs/assets/Cap5/sprint02/dashboard.png)

Mapa del servicio y centro de control. El mapa dibuja la posición de las unidades y las alertas activas sobre los tiles de OpenStreetMap. El conductor ve su unidad y la empresa ve toda la flota.

![control-center](docs/assets/Cap5/sprint02/control-center.png)

Botón de pánico. Disponible en el toolbar, envía la alerta con la ubicación de la unidad y abre una ventana de 5 segundos para cancelarla.

![panic-signal](docs/assets/Cap5/sprint02/panic-signal.png)

Registro y detalle de alertas. El registro lista las alertas por fecha y estado y permite reenviar las pendientes. El detalle muestra la línea de tiempo de la alerta, el número de intentos y su confirmación.

![alert-details](docs/assets/Cap5/sprint02/alert-details.png)

Notificaciones. Presenta los destinatarios activos con su rol y canal, y el registro de entregas con su prioridad y estado.

![notifications](docs/assets/Cap5/sprint02/notifications.png)

Gestión de conductores, vehículos y asignaciones. Tablas con formularios para crear, editar y eliminar registros, y una vista para asociar conductores con unidades y rutas.

![vehicles](docs/assets/Cap5/sprint02/vehicles.png)

![drivers](docs/assets/Cap5/sprint02/drivers.png)

Historial de turnos e impacto en números. El historial lista los turnos con su ruta, distancia, pasajeros e incidentes. La vista de impacto resume indicadores y gráficos de pasajeros y alertas.

![shift-history](docs/assets/Cap5/sprint02/shift-history.png)

Para evidenciar las funcionalidades implementadas, se adjunta un video donde se muestra la navegación entre las vistas, la interacción con el botón de pánico y la comunicación con la Fake API desplegada.

URL del video de ejecución de la Web Application: [https://upcedupe-my.sharepoint.com/:v:/g/personal/u202418823_upc_edu_pe/IQC9xqrLUfGBTKetm5mY0sOrAQ1vPREJ-m9pPR_8LgcypCI?e=u1aGF4&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202418823_upc_edu_pe/IQC9xqrLUfGBTKetm5mY0sOrAQ1vPREJ-m9pPR_8LgcypCI?e=u1aGF4&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

##### 5.2.2.6. Services Documentation Evidence for Sprint Review

Durante el Sprint 2, el equipo implementó y desplegó una Fake API RESTful con json-server, que simula el comportamiento del backend de SecurityBus mientras se desarrollan los servicios reales. La API expone siete recursos (conductores, vehículos, asignaciones, turnos, alertas, destinatarios y entregas) y soporta operaciones CRUD con los verbos GET, POST, PUT y DELETE. Su configuración de rutas redirige el prefijo /api/v1 a los recursos de la base de datos, de forma que la aplicación consume la misma estructura de URL que tendrá el servicio definitivo. Esto permitió desacoplar la aplicación web de datos locales y realizar pruebas colaborativas sobre una API pública.

URL base del servicio: [https://astro-bus-team-fake-api-aw-730.vercel.app](https://astro-bus-team-fake-api-aw-730.vercel.app)


Dado que json-server no genera documentación OpenAPI automáticamente, en este Sprint los endpoints se documentan en las siguientes tablas. La especificación OpenAPI formal se elaborará con los Web Services definitivos en los siguientes Sprints.

|Endpoint|Acciones implementadas|Descripción|
|--------|----------------------|-----------|
|/drivers|GET,POST,PUT,DELETE|Gestión de conductores|
|/vehicles|GET,POST,PUT,DELETE|Gestión de vehículos de la flota|
|/assignments|GET,POST,DELETE|Asociación entre conductor, vehículo y ruta|
|/shifts|GET,POST,PUT|Registro de turnos de servicio|
|/alerts|GET,POST,PUT,DELETE|Emisión, consulta, actualización y reenvío de alertas|
|/recipients|GET,PUT|Destinatarios de las alertas|
|/deliveries|GET,POST|Registro de entregas de notificaciones|

|Acción|Verbo HTTP|Sintaxis de llamada|Parámetros|Response|
|------|---------|-------------------|------------|-------|
|Listar recursos|GET|/{recurso}|Opcionales: filtros por campo, por ejemplo ?employeeCode=SF-90210 o ?driverId=1&status=active|200 OK con un arreglo JSON.|
|Obtener por id|GET|/{recurso}/{id}|id en la ruta|200 OK con el recurso. 404 si no existe.|
|Crear|POST|/{recurso}|Cuerpo JSON con los campos del recurso|201 Created con el recurso y su id.|
|Actualizar|PUT|/{recurso}/{id}|id en la ruta y cuerpo JSON completo|200 OK con el recurso actualizado.|
|Eliminar|DELETE|/{recurso}/{id}|id en la ruta|	200 OK con un objeto vacío.|

Ejemplo 1. Verificación del conductor por código de empleado (US01 y US14).

```
GET /api/v1/drivers?employeeCode=SF-90210
```

El response es un arreglo con el conductor que coincide, junto con los datos de su licencia y su estado:

```
[
  {
    "id": 1,
    "employeeCode": "SF-90210",
    "firstName": "Marcos",
    "lastName": "Silva",
    "dni": "77443322",
    "category": "A-IIIb",
    "licenseNumber": "Q77443322",
    "licenseExpiry": "2027-05-12",
    "points": 14,
    "rating": 4.9,
    "yearsExperience": 12,
    "status": "active"
  }
]
```

Ejemplo 2. Consulta de la asignación vigente del conductor (US14 y US15).

```
GET /api/v1/assignments?driverId=1&status=active
```

```
[
  {
    "id": 1,
    "driverId": 1,
    "vehicleId": 1,
    "route": "R-42 Terminal Norte - Estación Central",
    "startTime": "05:30",
    "status": "active"
  }
]
```

Ejemplo 3. Emisión de una alerta de pánico con la ubicación de la unidad (US03, US05 y US42).

```
POST /api/v1/alerts
Content-Type: application/json
```

```
{
  "code": "AL-9928",
  "vehicleId": 4,
  "type": "Botón de pánico",
  "receiver": "UNIDAD_MOVIL_04",
  "attempts": 1,
  "status": "pending",
  "createdAt": "2026-10-04T14:22:05",
  "latitude": -12.042,
  "longitude": -77.034
}
```

El response es 201 Created con el mismo objeto y el id generado. Mientras la alerta no sea confirmada, puede reenviarse con PUT /alerts/{id}, que incrementa attempts hasta un máximo de 3.

La Fake API implementa los siguientes servicios técnicos (Technical Stories) de la épica EPNN05:

| TS | Servicio | Verbo y Endpoint | Respuesta de éxito | Respuesta de fracaso |
|----|----------|------------------|--------------------|----------------------|
| TS01 | Validación de conductores | GET /drivers?employeeCode={código} | 200 con 1 conductor y su estado | 200 con arreglo vacío si el código no existe |
| TS02 | Apertura de servicio | POST /shifts | 201 con el turno y su id | No valida datos(limitación de json-server) |
| TS03 | Emisión de alertas | POST /alerts | 201 con la alerta y su id | No valida datos (limitación de json-server) |
| TS04 | Actualización del conteo | PUT /shifts/{id} | 200 con pasajeros y velocidad actualizados | 404 si el turno no existe |
| TS06 | Estado de la unidad | GET /vehicles/{id} | 200 con status, latitude y longitude | 404 si la unidad no existe | 
| TS08 | Cierre de servicio | PUT /shifts/{id} | 200 con status: finished y endTime | 404 si el turno no existe |

Los turnos (shifts) incorporan, además, los campos del monitoreo de velocidad:

| Campo | Tipo | Descripción | Ejemplo |
|-------|------|-------------|---------|
| speedKmh | número | Velocidad actual del bus en km/h (0 al cerrar el turno) | 58 | 
| maxSpeedKmh | número | Velocidad máxima registrada en el turno | 64 | 
| averageSpeedKmh | número | Velocidad promedio del turno | 41.2 | 
| speedSamples | entero | Cantidad de mediciones de velocidad tomadas | 6 | 
 overspeedEvents | entero | Veces que se cruzó el limite de 60 km/h | 1 | 

**Monitoreo de velocidad**

Durante el servicio, la aplicación simula la velocidad del bus cada 5 segundos y la guarda en la Fake API mediante PUT /shifts/{id} (TS04). El límite es de 60 km/h; desde 48 km/h se muestra una precaución y cada vez que se cruza el límite se registra un exceso. Cada turno guarda la velocidad actual, promedio y máxima, y la cantidad de excesos. Con esos datos y los incidentes se calcula un puntaje de conducta del conductor (buena, regular o de riesgo), que se muestra en el dashboard, el mapa del servicio, el historial de turnos, los números de impacto y la gestión de conductores.

| Regla | Valor |
|-------|-------|
| Límite de velocidad | 60 km/h |
| Precaución | Más de 48 km/h y hasta 60 km/h | 
| Exceso | Más de 60 km/h; se cuenta uno solo al cruzar el límite, no en cada medición |
| Simulación | Cada 5 segundos, entre 15 y 88 km/h |
| Puntaje de conducta | Base = calificación x 20 (80 si no hay calificación), menos 3 por exceso y 5 por incidente; entre 0 y 100 |
| Nivel de conducta | Buena (85 o más), regular (60 a 84), de riesgo (menos de 60)

Ejemplo 4. Apertura de un servicio de conducción (TS02, US02)

```
POST /api/v1/shifts
Content-Type: application/json
```

```
{
 "driverId": 1,
 "vehicleId": 1,
 "routeCode": "R-42",
 "routeName": "Terminal Norte - Estación Central",
 "date": "2026-10-04",
 "startTime": "2026-10-04T08:00:00",
 "endTime": null,
 "distanceKm": 0,
 "passengers": 0,
 "revenue": 0,
 "incidents": 0,
 "status": "active",
 "speedKmh": 0,
 "maxSpeedKmh": 0,
 "averageSpeedKmh": 0,
 "speedSamples": 0,
 "overspeedEvents": 0
}
```

El response es 201 Created con el mismo objeto y el id generado

Ejemplo 5. Actualización de pasajeros y velocidad durante el servicio (TS04). json-server reemplaza el objeto completo, por eso se envía entero.

```
PUT /api/v1/shifts/8
Content-Type: application/json
```

```
{
 "id": 8,
 "driverId": 1,
 "vehicleId": 1,
 "routeCode": "R-42",
 "routeName": "Terminal Norte - Estación Central",
 "date": "2026-10-04",
 "startTime": "2026-10-04T08:00:00",
 "endTime": null,
 "distanceKm": 0.52,
 "passengers": 3,
 "revenue": 5,
 "incidents": 0,
 "status": "active",
 "speedKmh": 64,
 "maxSpeedKmh": 64,
 "averageSpeedKmh": 41.2,
 "speedSamples": 6,
 "overspeedEvents": 1
}
```

El response es 200 OK con el turno actualizado. Para cerrar el servicio (TS08) se envía el mismo PUT con endTime completado, status en finished y speedKmh en 0.


**Pruebas de endpoints**
Para validar la Fake API se ejecutaron 29 pruebas sobre los siete recursos (drivers, vehicles, assignments, shifts, alerts, recipients y deliveries) y los cuatro verbos HTTP (GET, POST, PUT y DELETE). La URL base es https://astro-bus-team-fake-api-aw-730.vercel.app/api/v1 . La columna HTTP indica el código de estado devuelto por la API en cada prueba.

| Id | Recurso | Verbo y URL | Qué se prueba | Resultado esperado | HTTP | TS / US |
|----|---------|-------------|---------------|--------------------|------|---------|
| P01 | drivers | GET /drivers | Listar conductores | 200 con arreglo | 200 | |
| P02 | drivers | GET /drivers?employeeCode=SF-90210  | Código registrado  | 200 con conductor, status: active | 200 | TS01, US14 |
| P03 | drivers | GET /drivers?employeeCode=NO-EXISTE  | Código inexistente | 200 con arreglo vacío | 200 | TS01 |
| P04 | drivers | GET /drivers/1 | Obtener por id | 200 con el conductor | 200 | US01 |
| P05 | drivers | GET /drivers/999 | Id inexistente | 404 | 404 | TS01 |
| P06 | drivers | POST /drivers  | Crear conductor | 201 con el recurso e id  | 201 | US15 |
| P07 | drivers | PUT /drivers/{id}  | Actualizar conductor  | 200 con el recurso
actualizado | 200 | TS10 |
| P08 | drivers | DELETE /drivers/{id}  | Eliminar el creado en P06 | 200 con objeto vacío | 200 | |
| P09 | vehicles | GET /vehicles   | Listar vehículos | 200 con arreglo  | 200 | US43 |
| P10 | vehicles | GET /vehicles/1   | Estado y posición de la unidad | 200 con status, latitude, longitude  | 200 | TS06 |
| P11 | vehicles | POST /vehicles  | Crear vehículo | 201 | 201 | |
| P12 | vehicles | PUT /vehicles/{id} | Actualizar posición o estado | 200 | 200 | |
| P13 | vehicles | DELETE /vehicles/{id} | Eliminar el creado en P11 | 200 | 200 | |
| P14 | assignments | GET /assignments?driverId=1&status=active | Asignación vigente  | 200 con 1 asignación | 200 | US14, US15 |
| P15 | assignments | POST /assignments  | Vincular conductor y vehículo | 201 | 201 | US15 |
| P16 | assignments | DELETE /assignments/{id}   | Desvincular | 200 | 200 | |
| P17 | shifts | GET /shifts?driverId=1 | Turnos del conductor, con campos de velocidad | 200 con arreglo | 200 | US26 |
| P18 | shifts | POST /shifts   | Abrir servicio (Ejemplo 4) | 201 con id  campos de velocidad en 0 | 201 | TS02, US02 |
| P19 | shifts | PUT /shifts/{id}   | Actualizar pasajeros y velocidad (Ejemplo 5) | 200 con speedKmh y overspeedEvents actualizados | 200 | TS04 |
| P20 | shifts | PUT /shifts/{id}  | Cerrar servicio (finished, speedKmh en 0) | 200 | 200 | TS08, US25 |
| P21 | alerts | GET /alerts   | Historial de alertas | 200 con arreglo | 200 | US16 |
| P22 | alerts | GET /alerts?status=pending  | Filtrar pendientes | 200 con arreglo | 200 | US24 |
| P23 | alerts | POST /alerts    | Emitir alerta con latitud y longitud  | 201 con id | 201 | TS03, US03, US05, US42|
| P24 | alerts | PUT /alerts/{id}  | Reenviar (attempts +1)  | 200 | 200 | US23, US24|
| P25 | alerts | DELETE /alerts/{id}   | Eliminar alerta de prueba  | 200 | 200 | |
| P26 | recipients | GET /recipients    | Destinatarios  | 200 con arreglo | 200 | US33|
| P27 | recipients | PUT /recipients/{id}   | Activar o desactivar | 200 | 200 | US33 |
| P28 | deliveries | GET /deliveries   | Entregas de notificaciones | 200 con arreglo | 200 | US33 |
| P29 | deliveries | POST /deliveries    | Registrar entrega  | 201 | 201 | US33 |

Limitación de la Fake API: json-server acepta cualquier cuerpo JSON, por lo que los escenarios de fracaso por datos faltantes o inconsistentes de las TS no
devuelven error en esta etapa. Solo se comprueban los fracasos por recurso inexistente (404) y por filtro sin coincidencias (arreglo vacío). La validación de
datos se implementará en el backend definitivo.


Se adjuntan las siguientes capturas de la interacción con la API usando los datos de muestra:

![evidencia1](docs/assets/Cap5/sprint02/evidencia1.png)

<br>

![evidencia2](docs/assets/Cap5/sprint02/evidencia2.png)


Repositorio de la Fake API: [https://github.com/AstroBusTeam/AstroBusTeam-fake-api-aw-730](https://github.com/AstroBusTeam/AstroBusTeam-fake-api-aw-730)

Commits relacionados con la API en este Sprint:

|Commit Id|Commit Message|Descripción Técnica|
|---------|---------------|------------------|
|f6589ff  |feat: deploy fake-api| Se implementó la configuración inicial necesaria para desplegar la Fake API, preparando el proyecto para ejecutarse en un entorno de producción mediante Vercel.|
|aaaac67  |fix: import express in entrypoint for Vercel detection|Se corrigió el punto de entrada de la aplicación incorporando la importación de Express, permitiendo que Vercel identifique correctamente el servidor y pueda ejecutar la Fake API.|
|894f6b3|fix: import express in entrypoint so Vercel detects the Express app|Se agregó la importación de Express en el archivo de entrada de la aplicación para que Vercel pueda detectar correctamente la aplicación Express durante el despliegue.|


##### 5.2.2.7. Software Deployment Evidence for Sprint Review

Durante el Sprint 2, el equipo realizó el despliegue de la Web Application y de la Fake API. A diferencia del Sprint 1, donde solo se publicó la Landing Page en GitHub Pages, en esta iteración se consolidó una arquitectura de dos servicios: la aplicación web, publicada con Firebase Hosting, y la Fake API, publicada en Vercel. Ambos servicios se configuran mediante variables de entorno, de modo que la URL base de la API y las rutas de cada recurso no quedan escritas en el código.

La arquitectura de despliegue se compone de los siguientes elementos:

Web Application: aplicación Vue 3 compilada con Vite, cuyo resultado (carpeta dist) se publica en Firebase Hosting.
Fake API: servicio RESTful basado en json-server, publicado en Vercel.
Variables de entorno: archivos .env.development y .env.production con la URL base de la API, las rutas de los recursos y el servidor de tiles del mapa.

**Despliegue de la Fake API en Vercel**

- Se creó la cuenta en Vercel y se importó el repositorio de la Fake API desde GitHub.
- Se configuró json-server con el archivo db.json y se definió en routes.json la redirección del prefijo /api/v1/* hacia los  recursos.
- Se publicó el proyecto y Vercel generó la URL pública del servicio.
- Se verificó el funcionamiento consultando los recursos desde el navegador y desde la Web Application.

![evidence-fake-api](docs/assets/Cap5/sprint02/evidence-fake-api.png)

**Despliegue de la Web Application en Firebase Hosting**

- Se creó el proyecto en Firebase y se habilitó Hosting.
- Se configuró firebase.json con la carpeta dist como directorio público y una regla de reescritura de todas las rutas hacia index.html, necesaria para que Vue Router funcione al recargar la página.
- Se definió en .env.production la URL base de la Fake API desplegada.
- Se generó la versión de producción con npm run build y se publicó con Firebase Hosting.
<br>

![evidence-frontend-firebase](docs/assets/Cap5/sprint02/evidence-frontend-firebase.png)

La Web Application desplegada está disponible en: [https://securitybus-730-aw-front-7bf31.web.app/](https://securitybus-730-aw-front-7bf31.web.app/)

Repositorio de la Web Application: [https://github.com/AstroBusTeam/AstroBusTeam-FrontEnd](https://github.com/AstroBusTeam/AstroBusTeam-FrontEnd)


##### 5.2.2.8. Team Collaboration Insights during Sprint

Durante el Sprint 2, el equipo trabajó de forma colaborativa en la implementación de la Web Application y de la Fake API. Se mantuvo la estrategia GitFlow definida en la configuración del proyecto: cada funcionalidad se desarrolló en una rama feature/* creada a partir de develop, y los cambios se integraron mediante Pull Requests revisados por otro integrante antes de incorporarse. Los commits siguieron la convención Conventional Commits, lo que permitió mantener la trazabilidad de cada cambio.

El trabajo se distribuyó según la matriz de líderes y colaboradores de la sección 5.2.2.2. Cada integrante lideró un aspecto del Sprint y colaboró en los demás: IAM & Operations, Fleet Management, Alerts Management, Fake API y Deployment. Esta organización permitió que la interfaz, los datos de prueba y el despliegue avanzaran en paralelo. El seguimiento de las tareas se realizó en el tablero de Trello del Sprint.

A continuación se presentan las evidencias extraídas de los repositorios del proyecto, que reflejan la participación de los integrantes durante el Sprint.

**Evidencia 1: Gráfico de contribuciones por integrante**

![contributors](docs/assets/Cap5/sprint02/contributors.png)

**Evidencia 2: Resumen de actividad del Sprint mediante GitHub Pulse**

![pulse](docs/assets/Cap5/sprint02/pulse.png)

<br>

**Evidencia 3: Gestión de cambios mediante Pull Requests**

![pull-requests](docs/assets/Cap5/sprint02/pull-requests.png)

<br>

**Evidencia 4: Organización de ramas bajo GitFlow**

![gitflow](docs/assets/Cap5/sprint02/git-flow.png)

<br>

Las evidencias muestran que todos los integrantes participaron en la implementación, con commits distribuidos durante el Sprint e integraciones frecuentes hacia la rama develop. Entre las actividades colaborativas más relevantes destacan:

- Implementación de las vistas del conductor: verificación de identidad, dashboard, mapa y botón de pánico.
- Desarrollo de los módulos de flota y alertas, con sus tablas, formularios y detalle.
- Configuración de la Fake API y conexión de la aplicación mediante variables de entorno.
- Internacionalización de la interfaz en español e inglés.
- Despliegue de la Web Application y de la Fake API.

Repositorio de la Web Application: [https://github.com/AstroBusTeam/AstroBusTeam-FrontEnd](https://github.com/AstroBusTeam/AstroBusTeam-FrontEnd)

Repositorio de la Fake API: [https://github.com/AstroBusTeam/AstroBusTeam-fake-api-aw-730](https://github.com/AstroBusTeam/AstroBusTeam-fake-api-aw-730)

#### 5.2.3. Sprint 3

##### 5.2.3.1. Sprint Planning 3

La planificación del Sprint 3 es el punto de partida de la iteración: en ella el equipo revisó los resultados del Sprint anterior, recogió los aprendizajes de su retrospectiva y fijó el objetivo, las historias técnicas seleccionadas y la capacidad de trabajo comprometida. La siguiente tabla resume el acta de dicha reunión.

| Sprint # | Sprint 3 |
| :--- | :--- |
| **Sprint Planning Background** | |
| Date | 26/10/2026 |
| Time | 4:00 PM |
| Location | Virtual |
| Prepared By | Justo Yauricasa, Alexander Paolo |
| Attendees (to planning meeting) | Alvarado Millan, Boris <br> Justo Yauricasa, Alexander Paolo <br> Martinez Ramos, Bryan Felix <br> Pillaca Gonzales, Andy Saúl <br> Nawrocki Loureiro, Ian Andre |
| **Sprint 2 Review Summary** | Durante el Sprint 2 se implementó la aplicación web de SecurityBus con Vue 3, organizada en los bounded contexts IAM, Fleet, Operations, Alerts y Shared, y se publicó en Firebase Hosting. Los datos provenían de una Fake API construida con json-server y desplegada en Vercel, que exponía siete recursos bajo el prefijo /api/v1 y simulaba los servicios técnicos TS01, TS02, TS03, TS04, TS06 y TS08. |
| **Sprint 2 Retrospective Summary** | El equipo destacó que el uso de componentes reutilizables y de ramas por bounded context aceleró el desarrollo. Como oportunidad de mejora, se acordó definir primero los contratos de datos (recursos, rutas y códigos de respuesta) y conservar en el backend la estructura de URL /api/v1 de la Fake API, con el fin de integrar ambos componentes sin reprocesos. |
| **Sprint Goal & User Stories** | |
| **Sprint 3 Goal** | Desarrollar los Web Services RESTful de SecurityBus con C# y ASP.NET Core, persistir la información en una base de datos relacional MySQL mediante Entity Framework Core, documentar los endpoints con OpenAPI, desplegar el backend en Microsoft Azure y conectar la aplicación web para reemplazar por completo la Fake API. El objetivo se considerará cumplido cuando la aplicación opere sobre el backend desplegado y las entrevistas de validación evidencien el funcionamiento del flujo completo. |
| **Sprint 3 Velocity** | 22 Story Points |
| **Sum of Story Points** | 22 Story Points (TS01: 3, TS02: 3, TS03: 3, TS04: 2, TS05: 3, TS06: 3, TS08: 2, TS10: 3) |

##### 5.2.3.2. Aspect Leaders and Collaborators

La matriz de liderazgo y colaboración permite repartir las responsabilidades del Sprint de forma explícita. Para cada aspecto del producto se designa a un integrante líder (L), responsable de coordinar su avance y de responder por su calidad, y se reconoce al resto como colaboradores (C), quienes aportan en su desarrollo y revisión. Esta organización evita la dispersión del trabajo, facilita la revisión del código mediante Pull Requests y permite saber con certeza a quién consultar ante una decisión técnica.
 
Dado que el Sprint 3 abarca la construcción completa del backend, el equipo dividió el trabajo siguiendo los bounded contexts definidos en la arquitectura de Domain-Driven Design, de modo que cada integrante pudiera desarrollar un contexto con autonomía. A ello se sumaron dos aspectos transversales: la integración y el despliegue, y la validación con usuarios. Los aspectos definidos para el Sprint fueron los siguientes:

1. Shared (persistencia): modelo de datos, llaves foráneas, repositorio base, Unit of Work, auditoría, datos de ejemplo y OpenAPI localizado.
2. Fleet Management: conductores, vehículos, rutas y asignaciones.
3. Operations: turnos de servicio y posiciones de los vehículos.
4. Alerts Management: alertas, tipos de alerta, intentos, entregas, destinatarios, canales y centros de control.
5. IAM: verificación de la identidad del conductor y usuarios del sistema.
6. Frontend Integration & Deployment: adaptación del frontend al backend, internacionalización de la API, política CORS y despliegue en Azure.
7. Validation Interviews: diseño, ejecución y análisis de las entrevistas de validación y de las evaluaciones heurísticas.

|Team Member (Last Name, First Name) | GitHub Username | Shared | Fleet | Operations | IAM | Frontend Integration & Deployment | Validation Interviews |
|---------------------|----------|--------|--------|---------|----------|-------------|--------------|
| Alvarado Millan, Boris | borisalvaradomillanPE | L | C | C | C | C | C |
| Justo Yauricasa, Alexander Paolo | AlexanderrJusto | C | L | C | C | C | C |
| Martinez Ramos, Bryan Felix | BryanMR1 | C | L | C | C | C | C |
| Nawrocki Loureiro, Ian Andre | IanNaw | C | C | C | L | C | C |
| Pillaca Gonzales, Andy Saúl | apillacag | C | C | C | C | L | L |

Como se observa en la matriz, cada bounded context tuvo un líder distinto, lo que permitió desarrollar en paralelo la persistencia, la gestión de flota, las operaciones, las alertas y la verificación de identidad. La integración con el frontend y el despliegue fueron lideradas por quien había construido la aplicación web, con el fin de resolver de forma directa los ajustes necesarios entre ambos componentes. La siguiente tabla precisa el alcance de cada aspecto y sus entregables principales.
 
| Aspecto | Líder | Alcance | Entregables principales |
|---|---|---|---|
| Shared | Boris Alvarado | Infraestructura común de persistencia y documentación | `AppDbContext` con convención snake_case y llaves foráneas, repositorio base, Unit of Work, interceptor de auditoría, patrón Result, `DatabaseSeeder`, convención de rutas kebab-case y OpenAPI localizado |
| Fleet | Bryan Martinez | Gestión de la flota | Agregados Driver, Vehicle y Assignment; comandos y consultas; repositorios; controladores REST; fachada ACL para otros contextos |
| Operations | Alexander Justo | Operación diaria del servicio | Dominio, aplicación, infraestructura e interfaces de turnos y posiciones de los vehículos |
| Alerts | Andy Pillaca | Emergencias y notificaciones | Alertas, tipos, intentos, entregas, destinatarios, canales y centros de control, con sus controladores, recursos y assemblers |
| IAM | Ian Nawrocki | Identidad del conductor | Comando y servicio de verificación, objeto de valor `EmployeeCode`, `AuthenticationController` y usuarios |
| Frontend Integration & Deployment | Andy Pillaca | Conexión y publicación | `backend-adapter.js`, internacionalización, CORS, variables de entorno y despliegue en Azure y Firebase |

##### 5.2.3.3. Sprint Backlog 3

El Sprint Backlog es el plan de trabajo de la iteración: recoge las historias seleccionadas del Product Backlog y las descompone en tareas concretas que pueden estimarse, asignarse y verificarse. Su utilidad radica en que establece una relación trazable entre lo planificado y lo entregado, y en que permite al equipo monitorear el avance durante el Sprint.
 
En esta iteración, las historias seleccionadas corresponden a Technical Stories (TS) que trasladan al backend real los servicios que en el Sprint 2 solo estaban simulados por la Fake API, junto con los servicios adicionales de consulta de historial y de actualización de conductores. Dado que dichos servicios no pueden funcionar sin una base de datos, una documentación y un entorno de ejecución, el equipo registró además tareas de soporte técnico: persistencia, documentación de la API, integración del frontend, documentación del código y despliegue. Estas tareas no se derivan de una historia del Product Backlog, por lo que figuran sin identificador de historia. La tabla detalla, para cada tarea, su descripción, estimación, responsable y estado.

![tablero-sprint3](docs/assets/Cap5/sprint03/trello.png)

<br>

Tablero del Sprint 3: [https://trello.com/invite/b/6af3aa6210bbb1771aa16425/ATTIe323ac84aa52ddf51ec4610c3435f428EAB6D261/sprint-3-astrobusteam](https://trello.com/invite/b/6af3aa6210bbb1771aa16425/ATTIe323ac84aa52ddf51ec4610c3435f428EAB6D261/sprint-3-astrobusteam)

| User Story Id | User Story Title | Work Item / Task Id | Work Item / Task Title | Description | Estimation | Assigned To | Status |
|---|---|---|---|---|---|---|---|
| TS01 | Servicio de validación de conductores | T28 | Verificación de conductor | `POST /authentication/driver-verification` y `GET /drivers?employeeCode=` validan la identidad y el estado del conductor. | 3h | Ian Nawrocki | Done |
| TS02 | Servicio de apertura de servicio | T29 | Apertura de turno | `POST /shifts` registra el turno y devuelve su identificador. | 3h | Alexander Justo | Done |
| TS03 | Servicio de emisión de alertas | T30 | Emisión de alerta | `POST /alerts` registra la alerta con su ubicación. | 3h | Andy Pillaca | Done |
| TS04 | Servicio de actualización del conteo | T31 | Actualización de turno | `PUT /shifts/{id}` actualiza pasajeros, velocidad y recaudación. | 2h | Alexander Justo | Done |
| TS05 | Servicio de consulta del historial | T32 | Filtros de historial | Filtros en alertas (`status`), intentos (`alertId`), asignaciones, turnos y posiciones. | 3h | Andy Pillaca | Done |
| TS06 | Servicio de consulta del estado de la unidad | T33 | Estado de la unidad | `GET /vehicles/{id}` y `GET /vehicle-positions?vehicleId=`. | 3h | Bryan Martinez | Done |
| TS08 | Servicio de cierre de servicio | T34 | Cierre de turno | `PUT /shifts/{id}` con `status` y `endTime`. | 2h | Alexander Justo | Done |
| TS10 | Servicio de actualización de conductores | T35 | Actualización de conductor | `PUT /drivers/{id}`. | 3h | Bryan Martinez | Done |
| — | Persistencia (soporte técnico) | T36 | Modelo de 15 tablas | `AppDbContext` con convención snake_case, llaves foráneas con `OnDelete(Restrict)` y vista `v_shift_summary`. | 4h | Boris Alvarado | Done |
| — | Persistencia (soporte técnico) | T37 | Datos de ejemplo | `DatabaseSeeder` y `SampleData`, equivalentes al `db.json` de la Fake API. | 3h | Boris Alvarado | Done |
| — | Documentación de la API | T38 | OpenAPI localizado | OpenAPI nativo de ASP.NET Core, Scalar y rutas en kebab-case, en español e inglés. | 3h | Andy Pillaca | Done |
| — | Integración del frontend | T39 | Adaptador del backend | `backend-adapter.js` traduce el modelo del backend al del frontend sin modificar stores ni vistas. | 5h | Andy Pillaca | Done |
| — | Despliegue | T40 | Despliegue en Azure | Web App Linux con .NET 10 y servidor MySQL flexible, con CORS para el frontend. | 4h | Andy Pillaca | Done |

##### 5.2.3.4. Development Evidence for Sprint Review

Esta sección presenta la evidencia del desarrollo del backend: qué se construyó, con qué arquitectura y mediante qué commits quedó registrado en el repositorio.
 
Durante el Sprint 3 el equipo implementó los Web Services de SecurityBus con C# y ASP.NET Core (.NET 10), organizados en cinco bounded contexts (Shared, Fleet, Operations, Alerts e IAM) que respetan las capas de Domain-Driven Design: Domain, Application, Infrastructure e Interfaces. La persistencia se resolvió con Entity Framework Core sobre MySQL, con un modelo de 15 tablas (`drivers`, `vehicles`, `routes`, `assignments`, `shifts`, `vehicle_positions`, `alerts`, `alert_types`, `alert_attempts`, `deliveries`, `recipients`, `recipient_channels`, `notification_channels`, `control_centers` y `users`) y la vista `v_shift_summary`, que consolida cada turno con su conductor, vehículo, ruta y cantidad de alertas.
 
Complementan la implementación el patrón Result, el Unit of Work, un interceptor que audita las fechas de creación, la localización en español e inglés de las validaciones y de la documentación, el manejo centralizado de errores mediante `ProblemDetails` (RFC 7807), una política CORS configurable por entorno y la carga opcional de datos de ejemplo. La siguiente tabla reúne los commits que representan los hitos principales del Sprint.
 
| Repository | Branch | Commit Id | Commit Message | Committed on (Date) |
|---|---|---|---|---|
| AstroBusTeam-BackEnd | develop | 1e9986b | feat: install packages | 05/11/2026 |
| AstroBusTeam-BackEnd | develop | 1a19ced | feat: configure default connection | 06/11/2026 |
| AstroBusTeam-BackEnd | develop | 0f7401e | feat: configure default connection | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | 341e6c6 | feat: create alerts directory | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | 43405e9 | feat: create AlertResources.cs | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | 4307b64 | feat: create CreateAlertResources.cs | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | fff86f9 | feat: create DeliveryResources.cs | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | 762b8e8 | feat: create RecipientResource.cs | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | 410fccc | feat: create UpdateAlertResource.cs | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | 917ed2e | feat: create UpdateRecipientResource.cs | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | bc7f696 | feat: create AlertsController.cs | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | 12a3169 | feat: create DeliveriesController.cs | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | f685896 | feat: create RecipientsController.cs | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | 75196a0 | feat: create ActionResultFromCreateAlertResultAssembler.cs | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | 79a2c62 | feat: create ActionResultFromCreateDeliveryResultAssembler.cs | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | e3c118f | feat: create ActionResultFromCreateDeleteAlertResultAssembler.cs | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | eeb5d52 | feat: create ActionResultFromCreateUpdateAlertResultAssembler.cs | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | 58c52d6 | feat: create ActionResultFromCreateUpdateRecipientResultAssembler.cs | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | ffb39ca | feat: create AlertResourceFromEntityAssembler.cs | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | 7bef758 | feat: create CreateAlertCommandFromResourceAssembler | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | 090c185 | feat: create CreateDeliveryCommmandFromResourceAssembler | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | ac8d146 | feat: create DeliveryResourceFromEntityAssembler.cs | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | cb54f8b | feat: create RecipientResourceFromEntityAssembler.cs | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | 820e7f7 | feat: create UpdateAlertCommandFromResourceAssembler | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | 6f3c0e3 | feat: create UpdateRecipientCommandFromResourceAssembler | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | 09e05b8 | feat: create domain repository | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | 5611936 | feat: add Domain/repositories | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | 1be485d | feat: add Domain/model | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | bc228a2 | feat: create infrastructure/persistence/efc/repositories repository | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | edd3842 | feat: create infastrucure/persistence/efc/configuration/extensions repository | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | 338021c | feat: create application directory | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | 955fa99 | feat: create application/errors directory | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | de01ae8 | feat: create application/internal directory | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/alerts | 3d910d2 | feat: create application/services directory | 06/11/2026 |
| AstroBusTeam-BackEnd | develop | 0221b2d | Merge pull request #1 from AstroBusTeam/feature/alerts | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/internationalization | d34d1e1 | feat: define gitignore | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/internationalization | d21a044 | feat: implement internationalization | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/internationalization | 00ead1e | feat: improve internationalization and program.cs | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/internationalization | 211228c | feat: improve internationalization and program.cs | 06/11/2026 |
| AstroBusTeam-BackEnd | develop | b079bf7 | Merge pull request #2 from AstroBusTeam/feature/internationalization | 06/11/2026 |
| AstroBusTeam-BackEnd | develop | 4763dd8 | feat: update appsettings.json | 06/11/2026 |
| AstroBusTeam-BackEnd | develop | 4ad06bf | Merge pull request #3 from AstroBusTeam/develop | 06/11/2026 |
| AstroBusTeam-BackEnd | feat/iam | 6b74321 | feat: add VerifyDriverCommand and EmployeeCode value object for driver identity verification | 06/11/2026 |
| AstroBusTeam-BackEnd | feat/iam | c7cdf39 | feat: add VerifyDriverError enum and IDriverVerificationCommandService interface for driver identity verification | 06/11/2026 |
| AstroBusTeam-BackEnd | feat/iam | 469e1f6 | feat: implement DriverVerificationCommandService for driver identity verification | 06/11/2026 |
| AstroBusTeam-BackEnd | feat/iam | c7fc917 | feat: add DriverIdentityResource and VerifyDriverResource records, and their corresponding assemblers for driver verification | 06/11/2026 |
| AstroBusTeam-BackEnd | feat/iam | 24b9c8c | feat: implement AuthenticationController for driver identity verification | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/fleet-bounded-context | c09a7ea | feat(fleet): add driver, vehicle and assignment aggregates | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/fleet-bounded-context | 0e7729e | feat(fleet): add value objects for drivers, vehicles and assignments | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/fleet-bounded-context | 569cdce | feat(fleet): add commands and queries for fleet management | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/fleet-bounded-context | 63b68dd | feat(fleet): add repository interfaces for fleet entities | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/fleet-bounded-context | 81cb5cb | feat(fleet): add error definitions for fleet operations | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/fleet-bounded-context | 2ea0b99 | feat(fleet): add application service interfaces | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/fleet-bounded-context | 54e7c45 | feat(fleet): implement command and query services | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/fleet-bounded-context | d4b89b6 | feat(fleet): implement persistence repositories and entity configurations | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/fleet-bounded-context | 224eeda | feat(fleet): add REST resources for fleet management | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/fleet-bounded-context | b9364fb | feat(fleet): add REST assemblers for fleet operations | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/fleet-bounded-context | 1781ee4 | feat(fleet): implement REST controllers for fleet management | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/fleet-bounded-context | 8849024 | feat(fleet): implement fleet context facade | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/shared | b91ab39 | feat(shared): add domain model and repository interfaces | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/shared | 3f0be49 | feat(shared): add result pattern and duplicate key helper | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/shared | b4e29ac | feat(shared): add auditing interceptor, base repository and unit of work | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/shared | c214583 | feat(shared): add AppDbContext with snake case naming and foreign keys | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/shared | 26dae7b | feat(shared): add database seeder with sample data | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/shared | 715ce5c | feat(shared): add kebab case route convention and localized OpenAPI | 06/11/2026 |
| AstroBusTeam-BackEnd | develop | c610b5e | Merge pull request #4 from AstroBusTeam/feature/fleet-bounded-context | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/shared | 80ddf8b | revert(shared): restore original AppDbContext until foreign keys are tested | 06/11/2026 |
| AstroBusTeam-BackEnd | develop | b683130 | Merge pull request #5 from AstroBusTeam/feature/shared | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/operation | e5444be | feat: add Domain of Operations | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/operation | 202e11a | feat: add Infrastructure of operation | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/operation | dc01d91 | feat: add Application of operation | 06/11/2026 |
| AstroBusTeam-BackEnd | feature/operation | 1b8c2c2 | feat: add Interfaces of operation | 06/11/2026 |
| AstroBusTeam-BackEnd | develop | aa81c48 | Merge pull request #6 from AstroBusTeam/feature/operation | 06/11/2026 |
| AstroBusTeam-BackEnd | develop | e04a140 | chore: update gitignore and stop tracking build files | 07/11/2026 |
| AstroBusTeam-BackEnd | develop | c5b033a | feat: change connection string | 07/11/2026 |
| AstroBusTeam-BackEnd | develop | b3d6b0c | feat: update backend | 08/11/2026 |
| AstroBusTeam-BackEnd | develop | 75f6028 | fix: update solution project reference | 08/11/2026 |

##### 5.2.3.5. Execution Evidence for Sprint Review

La evidencia de ejecución muestra el producto en funcionamiento. Mientras que la sección anterior da cuenta de cómo se construyó la solución, esta busca demostrar que lo construido funciona de extremo a extremo: que la aplicación web envía sus peticiones al backend, que este las procesa y las almacena en la base de datos, y que el resultado se refleja en la interfaz. Para ello se describen los flujos que quedaron operativos y se presentan capturas de cada pantalla, cada una precedida por una explicación de lo que muestra.
 
**Integración entre el frontend y el backend.** La aplicación web dejó de consumir la Fake API y pasó a operar sobre el backend. El cambio se concentró en el módulo `backend-adapter.js`, que traduce los identificadores y nombres del modelo del backend (rutas, tipos de alerta y canales de notificación) a los objetos que el frontend ya utilizaba. Gracias a ello, las entidades, los stores y las vistas del Sprint 2 se mantuvieron sin cambios. Las rutas de cada recurso continúan definidas mediante variables de entorno (`VITE_*_ENDPOINT_PATH`), por lo que cambiar de entorno solo requiere modificar la URL base (`VITE_SAFEBUS_API_URL`).
 
| Flujo | Pantalla (ruta) | Servicios del backend consumidos |
|---|---|---|
| Verificación del conductor | Acceso conductor (`/iam/identity-verification`) | `GET /drivers?employeeCode=`, `GET /assignments?driverId=&status=active` y `GET /vehicles/{id}` |
| Apertura, seguimiento y cierre del servicio | Inicio (`/operations/dashboard`) | `/shifts` (consulta, creación y actualización) |
| Emisión y seguimiento de alertas | Botón de pánico, Registro de alertas y Confirmación de alerta (`/alerts/...`) | `/alerts`, `/recipients` y `/deliveries` |
| Gestión de la flota | Conductores, Vehículos y Asignación de unidades (`/administration/...`) | `/drivers`, `/vehicles` y `/assignments` |
| Consulta del historial | Historial de turnos (`/operations/history`) | `/shifts` |
 
**Verificación del conductor.** El ingreso del conductor se resuelve combinando tres consultas: se busca al conductor por su código de empleado, se consulta su asignación activa y se obtiene el vehículo asignado. El backend dispone además del servicio consolidado `POST /authentication/driver-verification` (TS01), que realiza estas mismas comprobaciones en un único paso y devuelve la identidad del conductor, su vehículo y su ruta; su integración con el frontend se plantea como mejora (véanse las recomendaciones).
 
A continuación se presentan las pantallas de la aplicación en ejecución sobre el backend.

**Verificación del conductor** <br>

![verificacion-conductor](docs/assets/Cap5/sprint03/verificacion-conductor.png)

**Dashboard** <br>

![verificacion-conductor](docs/assets/Cap5/sprint03/dashboard.png)

**Mapa** <br>

![mapa](docs/assets/Cap5/sprint03/map.png)

**Botón de pánico** <br>

![boton-panico](docs/assets/Cap5/sprint03/boton-panico.png)

**Registro de alertas** <br>

![registro-alertas](docs/assets/Cap5/sprint03/alertas.png)

**Gestión de flotas** <br>

![gestion-flotas](docs/assets/Cap5/sprint03/gestion-flotas.png)

**Impacto en numeros** <br>

![impacto-numeros](docs/assets/Cap5/sprint03/impact-numbers.png)

**Historial de turnos** <br>

![historial-turnos](docs/assets/Cap5/sprint03/historial-turnos.png)

**Asignacion de unidades** <br>

![asignacion-unidades](docs/assets/Cap5/sprint03/asignacion-unidades.png)

**Notificaciones** <br>

![notificaciones](docs/assets/Cap5/sprint03/notificaciones.png)

Para ilustrar la navegación completa se preparó un video de ejecución:

![video-ejecucion-sprint3](docs/assets/Cap5/sprint03/video-ejecucion-sprint3.png)

- Video de ejecución del Sprint 3: [https://upcedupe-my.sharepoint.com/personal/u202418823_upc_edu_pe/_layouts/15/stream.aspx?id=%2Fpersonal%2Fu202418823%5Fupc%5Fedu%5Fpe%2FDocuments%2FSecurity%20Bus%2Fabout%20the%20product%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2E17c5282c%2D68d4%2D477a%2Dac44%2De475636d3577](https://upcedupe-my.sharepoint.com/personal/u202418823_upc_edu_pe/_layouts/15/stream.aspx?id=%2Fpersonal%2Fu202418823%5Fupc%5Fedu%5Fpe%2FDocuments%2FSecurity%20Bus%2Fabout%20the%20product%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2E17c5282c%2D68d4%2D477a%2Dac44%2De475636d3577)

##### 5.2.3.6. Services Documentation Evidence for Sprint Review

La documentación de los servicios es el contrato entre el backend y quienes lo consumen. Una API sin documentación obliga a leer el código fuente para conocer sus rutas, parámetros y respuestas, lo que genera errores de integración y demoras. Por ello, el equipo documentó los Web Services desde su construcción, aprovechando la especificación OpenAPI que ASP.NET Core genera a partir de los controladores y de los recursos. Esta especificación se explora de forma interactiva mediante Scalar, herramienta que permite revisar la estructura de las rutas, los esquemas de datos y los parámetros requeridos, y probar los endpoints directamente desde el navegador.
 
En las siguientes líneas se detallan las convenciones adoptadas, los recursos expuestos y las operaciones disponibles en cada uno, de modo que cualquier desarrollador de la aplicación cliente pueda utilizarlos sin necesidad de consultar el código.
 
Todas las rutas utilizan el prefijo `/api/v1`, nombres en minúscula y notación kebab-case, y la documentación se encuentra disponible en todos los entornos. Además, el contenido de la documentación y los mensajes de validación se adaptan al idioma de la petición (español o inglés). En total, la API expone 66 operaciones distribuidas en 15 recursos.
 
- Repositorio del backend: [https://github.com/AstroBusTeam/AstroBusTeam-BackEnd](https://github.com/AstroBusTeam/AstroBusTeam-BackEnd)
- Repositorio del frontend: [https://github.com/AstroBusTeam/AstroBusTeam-FrontEnd](https://github.com/AstroBusTeam/AstroBusTeam-FrontEnd)
- Documentación interactiva: [https://astrobus-oficial-api-apavhdhrg3c9cqdm.chilecentral-01.azurewebsites.net/scalar/](https://astrobus-oficial-api-apavhdhrg3c9cqdm.chilecentral-01.azurewebsites.net/scalar/)

A continuación se presenta el registro completo de las operaciones implementadas, organizadas por módulo. En la columna de parámetros, el signo `?` indica un campo opcional; los nombres de los cuerpos (Body) corresponden a los recursos definidos en la capa de interfaces del backend.
 
**Módulo de Autenticación y Acceso (Authentication)**
 
Permite verificar la identidad del conductor antes de iniciar su jornada.
 
| Endpoint / Verbo HTTP | Descripción de la Acción | Parámetros Requeridos | Respuesta Esperada (JSON) |
|---|---|---|---|
| `POST`<br>`/api/v1/authentication/driver-verification` | Verifica que el código de empleado pertenezca a un conductor habilitado con asignación activa. | Body: VerifyDriverResource (employeeCode). | 200 OK<br>DriverIdentityResource (driverId, employeeCode, fullName, vehicleId, vehicleCode, route).<br>Errores: 400, 403, 404. |
 
**Módulo de Usuarios (Users)**
 
Gestiona las cuentas de acceso del sistema.
 
| Endpoint / Verbo HTTP | Descripción de la Acción | Parámetros Requeridos | Respuesta Esperada (JSON) |
|---|---|---|---|
| `POST`<br>`/api/v1/users` | Registra un nuevo usuario. | Body: CreateUserResource (username, password, role?, driverId?, active?). | 201 Created<br>UserResource (creado).<br>Errores: 400, 409. |
| `GET`<br>`/api/v1/users` | Lista usuarios registrados. | Ninguno. | 200 OK<br>Colección de UserResource. |
| `GET`<br>`/api/v1/users/{id}` | Obtiene los datos de un usuario según su identificador. | Path: id (integer). | 200 OK<br>UserResource.<br>404 si no existe. |
| `PUT`<br>`/api/v1/users/{id}` | Actualiza los datos de un usuario existente. | Path: id (integer).<br>Body: UpdateUserResource (username, role, active, password?, driverId?). | 200 OK<br>UserResource (actualizado).<br>Errores: 400, 404, 409. |
| `DELETE`<br>`/api/v1/users/{id}` | Elimina un usuario del sistema. | Path: id (integer). | 200 OK<br>Confirmación de eliminación.<br>404 si no existe. |
 
**Módulo de Gestión de Conductores (Drivers)**
 
Administra a los conductores de la empresa y su habilitación.
 
| Endpoint / Verbo HTTP | Descripción de la Acción | Parámetros Requeridos | Respuesta Esperada (JSON) |
|---|---|---|---|
| `POST`<br>`/api/v1/drivers` | Registra un nuevo conductor. | Body: CreateDriverResource (employeeCode, firstName, lastName, dni, licenseCategory, licenseNumber, licenseExpiry, points, rating, yearsExperience, status, phone?). | 201 Created<br>DriverResource (creado).<br>Errores: 400, 409. |
| `GET`<br>`/api/v1/drivers` | Lista los conductores o los filtra por código de empleado. | Query (opcional): employeeCode (string). | 200 OK<br>Colección de DriverResource. |
| `GET`<br>`/api/v1/drivers/{id}` | Obtiene los datos de un conductor según su identificador. | Path: id (integer). | 200 OK<br>DriverResource.<br>404 si no existe. |
| `PUT`<br>`/api/v1/drivers/{id}` | Actualiza los datos de un conductor existente. | Path: id (integer).<br>Body: UpdateDriverResource (mismos campos que la creación). | 200 OK<br>DriverResource (actualizado).<br>Errores: 400, 404, 409. |
| `DELETE`<br>`/api/v1/drivers/{id}` | Elimina un conductor del sistema. | Path: id (integer). | 200 OK<br>Confirmación de eliminación.<br>404 si no existe. |
 
**Módulo de Gestión de Vehículos (Vehicles)**
 
Administra las unidades de la flota y su posición actual.
 
| Endpoint / Verbo HTTP | Descripción de la Acción | Parámetros Requeridos | Respuesta Esperada (JSON) |
|---|---|---|---|
| `POST`<br>`/api/v1/vehicles` | Registra un nuevo vehículo. | Body: CreateVehicleResource (code, plate, model, capacity, status, currentLatitude, currentLongitude). | 201 Created<br>VehicleResource (creado).<br>Errores: 400, 409. |
| `GET`<br>`/api/v1/vehicles` | Lista los vehículos de la flota. | Ninguno. | 200 OK<br>Colección de VehicleResource. |
| `GET`<br>`/api/v1/vehicles/{id}` | Obtiene los datos de un vehículo según su identificador. | Path: id (integer). | 200 OK<br>VehicleResource.<br>404 si no existe. |
| `PUT`<br>`/api/v1/vehicles/{id}` | Actualiza los datos de un vehículo existente. | Path: id (integer).<br>Body: UpdateVehicleResource (mismos campos que la creación). | 200 OK<br>VehicleResource (actualizado).<br>Errores: 400, 404, 409. |
| `DELETE`<br>`/api/v1/vehicles/{id}` | Elimina un vehículo del sistema. | Path: id (integer). | 200 OK<br>Confirmación de eliminación.<br>404 si no existe. |
 
**Módulo de Rutas (Routes)**
 
Define las rutas de servicio de la empresa.
 
| Endpoint / Verbo HTTP | Descripción de la Acción | Parámetros Requeridos | Respuesta Esperada (JSON) |
|---|---|---|---|
| `POST`<br>`/api/v1/routes` | Registra una nueva ruta. | Body: CreateBusRouteResource (code, name, origin, destination, distanceKm?, active?). | 201 Created<br>BusRouteResource (creada).<br>Errores: 400, 409. |
| `GET`<br>`/api/v1/routes` | Lista las rutas registradas. | Ninguno. | 200 OK<br>Colección de BusRouteResource. |
| `GET`<br>`/api/v1/routes/{id}` | Obtiene los datos de una ruta según su identificador. | Path: id (integer). | 200 OK<br>BusRouteResource.<br>404 si no existe. |
| `PUT`<br>`/api/v1/routes/{id}` | Actualiza los datos de una ruta existente. | Path: id (integer).<br>Body: UpdateBusRouteResource (code, name, origin, destination, distanceKm, active). | 200 OK<br>BusRouteResource (actualizada).<br>Errores: 400, 404, 409. |
| `DELETE`<br>`/api/v1/routes/{id}` | Elimina una ruta del sistema. | Path: id (integer). | 200 OK<br>Confirmación de eliminación.<br>404 si no existe. |
 
**Módulo de Asignaciones (Assignments)**
 
Vincula a un conductor con una unidad y una ruta.
 
| Endpoint / Verbo HTTP | Descripción de la Acción | Parámetros Requeridos | Respuesta Esperada (JSON) |
|---|---|---|---|
| `POST`<br>`/api/v1/assignments` | Registra una nueva asignación. | Body: CreateAssignmentResource (driverId, vehicleId, routeId, startTime, status, validFrom?, validTo?, assignedBy?). | 201 Created<br>AssignmentResource (creada).<br>Errores: 400, 409. |
| `GET`<br>`/api/v1/assignments` | Lista las asignaciones o las filtra por conductor y estado. | Query (opcional): driverId (integer), status (string). | 200 OK<br>Colección de AssignmentResource. |
| `GET`<br>`/api/v1/assignments/{id}` | Obtiene los datos de una asignación según su identificador. | Path: id (integer). | 200 OK<br>AssignmentResource.<br>404 si no existe. |
| `PUT`<br>`/api/v1/assignments/{id}` | Actualiza los datos de una asignación existente. | Path: id (integer).<br>Body: UpdateAssignmentResource (status, validTo?). | 200 OK<br>AssignmentResource (actualizada).<br>Errores: 400, 404, 409. |
| `DELETE`<br>`/api/v1/assignments/{id}` | Elimina una asignación del sistema. | Path: id (integer). | 200 OK<br>Confirmación de eliminación.<br>404 si no existe. |
 
**Módulo de Turnos de Servicio (Shifts)**
 
Registra la apertura, el seguimiento y el cierre del servicio de cada conductor.
 
| Endpoint / Verbo HTTP | Descripción de la Acción | Parámetros Requeridos | Respuesta Esperada (JSON) |
|---|---|---|---|
| `POST`<br>`/api/v1/shifts` | Registra un nuevo turno. | Body: CreateShiftResource (assignmentId, driverId, vehicleId, routeId, shiftDate?, startTime?, endTime?, distanceKm?, passengers?, revenue?, status?, averageSpeedKmh?, maxSpeedKmh?, overspeedEvents?). | 201 Created<br>ShiftResource (creado).<br>Errores: 400, 409. |
| `GET`<br>`/api/v1/shifts` | Lista los turnos o los filtra por conductor. | Query (opcional): driverId (integer). | 200 OK<br>Colección de ShiftResource. |
| `GET`<br>`/api/v1/shifts/{id}` | Obtiene los datos de un turno según su identificador. | Path: id (integer). | 200 OK<br>ShiftResource.<br>404 si no existe. |
| `PUT`<br>`/api/v1/shifts/{id}` | Actualiza los datos de un turno existente. | Path: id (integer).<br>Body: UpdateShiftResource (assignmentId, driverId, vehicleId, routeId, shiftDate, startTime, distanceKm, passengers, revenue, status, averageSpeedKmh, maxSpeedKmh, overspeedEvents, endTime?). | 200 OK<br>ShiftResource (actualizado).<br>Errores: 400, 404, 409. |
 
**Módulo de Posiciones de Vehículos (VehiclePositions)**
 
Almacena las posiciones GPS reportadas por las unidades.
 
| Endpoint / Verbo HTTP | Descripción de la Acción | Parámetros Requeridos | Respuesta Esperada (JSON) |
|---|---|---|---|
| `POST`<br>`/api/v1/vehicle-positions` | Registra una nueva posición. | Body: CreateVehiclePositionResource (vehicleId, latitude, longitude, shiftId?, speedKmh?, recordedAt?). | 201 Created<br>VehiclePositionResource (creada).<br>Errores: 400, 409. |
| `GET`<br>`/api/v1/vehicle-positions` | Lista las posiciones o las filtra por vehículo y turno. | Query (opcional): vehicleId (integer), shiftId (integer). | 200 OK<br>Colección de VehiclePositionResource. |
| `GET`<br>`/api/v1/vehicle-positions/{id}` | Obtiene los datos de una posición según su identificador. | Path: id (integer). | 200 OK<br>VehiclePositionResource.<br>404 si no existe. |
| `PUT`<br>`/api/v1/vehicle-positions/{id}` | Actualiza los datos de una posición existente. | Path: id (integer).<br>Body: UpdateVehiclePositionResource (vehicleId, latitude, longitude, speedKmh, recordedAt, shiftId?). | 200 OK<br>VehiclePositionResource (actualizada).<br>Errores: 400, 404, 409. |
| `DELETE`<br>`/api/v1/vehicle-positions/{id}` | Elimina una posición del sistema. | Path: id (integer). | 200 OK<br>Confirmación de eliminación.<br>404 si no existe. |
 
**Módulo de Alertas (Alerts)**
 
Gestiona las alertas de emergencia emitidas por los conductores.
 
| Endpoint / Verbo HTTP | Descripción de la Acción | Parámetros Requeridos | Respuesta Esperada (JSON) |
|---|---|---|---|
| `POST`<br>`/api/v1/alerts` | Registra una nueva alerta. | Body: CreateAlertResource (vehicleId, alertTypeId, receiverId, latitude, longitude, driverId?, shiftId?, code?, attempts?, status?, createdAt?, confirmedAt?, confirmedBy?, notes?). | 201 Created<br>AlertResource (creada).<br>Errores: 400, 409. |
| `GET`<br>`/api/v1/alerts` | Lista las alertas o las filtra por estado. | Query (opcional): status (string). | 200 OK<br>Colección de AlertResource. |
| `GET`<br>`/api/v1/alerts/{id}` | Obtiene los datos de una alerta según su identificador. | Path: id (integer). | 200 OK<br>AlertResource.<br>404 si no existe. |
| `PUT`<br>`/api/v1/alerts/{id}` | Actualiza los datos de una alerta existente. | Path: id (integer).<br>Body: UpdateAlertResource (code, vehicleId, alertTypeId, receiverId, attempts, status, createdAt, latitude, longitude, driverId?, shiftId?, confirmedAt?, confirmedBy?, notes?). | 200 OK<br>AlertResource (actualizada).<br>Errores: 400, 404, 409. |
| `DELETE`<br>`/api/v1/alerts/{id}` | Elimina una alerta del sistema. | Path: id (integer). | 200 OK<br>Confirmación de eliminación.<br>404 si no existe. |
 
**Módulo de Tipos de Alerta (AlertTypes)**
 
Mantiene el catálogo de tipos de alerta y su prioridad.
 
| Endpoint / Verbo HTTP | Descripción de la Acción | Parámetros Requeridos | Respuesta Esperada (JSON) |
|---|---|---|---|
| `POST`<br>`/api/v1/alert-types` | Registra un nuevo tipo de alerta. | Body: CreateAlertTypeResource (name, defaultPriority?, isPanic?). | 201 Created<br>AlertTypeResource (creado).<br>Errores: 400, 409. |
| `GET`<br>`/api/v1/alert-types` | Lista tipos de alerta registrados. | Ninguno. | 200 OK<br>Colección de AlertTypeResource. |
| `GET`<br>`/api/v1/alert-types/{id}` | Obtiene los datos de un tipo de alerta según su identificador. | Path: id (integer). | 200 OK<br>AlertTypeResource.<br>404 si no existe. |
| `PUT`<br>`/api/v1/alert-types/{id}` | Actualiza los datos de un tipo de alerta existente. | Path: id (integer).<br>Body: UpdateAlertTypeResource (name, defaultPriority, isPanic). | 200 OK<br>AlertTypeResource (actualizado).<br>Errores: 400, 404, 409. |
| `DELETE`<br>`/api/v1/alert-types/{id}` | Elimina un tipo de alerta del sistema. | Path: id (integer). | 200 OK<br>Confirmación de eliminación.<br>404 si no existe. |
 
**Módulo de Intentos de Envío (AlertAttempts)**
 
Registra cada intento de envío de una alerta a la central.
 
| Endpoint / Verbo HTTP | Descripción de la Acción | Parámetros Requeridos | Respuesta Esperada (JSON) |
|---|---|---|---|
| `POST`<br>`/api/v1/alert-attempts` | Registra un nuevo intento de envío. | Body: CreateAlertAttemptResource (alertId, attemptNumber, sentAt?, result?). | 201 Created<br>AlertAttemptResource (creado).<br>Errores: 400, 409. |
| `GET`<br>`/api/v1/alert-attempts` | Lista los intentos de envío o los filtra por alerta. | Query (opcional): alertId (integer). | 200 OK<br>Colección de AlertAttemptResource. |
| `GET`<br>`/api/v1/alert-attempts/{id}` | Obtiene los datos de un intento de envío según su identificador. | Path: id (integer). | 200 OK<br>AlertAttemptResource.<br>404 si no existe. |
| `PUT`<br>`/api/v1/alert-attempts/{id}` | Actualiza los datos de un intento de envío existente. | Path: id (integer).<br>Body: UpdateAlertAttemptResource (alertId, attemptNumber, sentAt, result). | 200 OK<br>AlertAttemptResource (actualizado).<br>Errores: 400, 404, 409. |
| `DELETE`<br>`/api/v1/alert-attempts/{id}` | Elimina un intento de envío del sistema. | Path: id (integer). | 200 OK<br>Confirmación de eliminación.<br>404 si no existe. |
 
**Módulo de Entregas de Notificaciones (Deliveries)**
 
Registra las entregas de las alertas a sus destinatarios por cada canal.
 
| Endpoint / Verbo HTTP | Descripción de la Acción | Parámetros Requeridos | Respuesta Esperada (JSON) |
|---|---|---|---|
| `POST`<br>`/api/v1/deliveries` | Registra una nueva entrega. | Body: CreateDeliveryResource (alertId, recipientId, channelId, alertTypeId, priority, status?, sentAt?, errorMessage?). | 201 Created<br>DeliveryResource (creada).<br>Errores: 400, 409. |
| `GET`<br>`/api/v1/deliveries` | Lista las entregas de notificaciones. | Ninguno. | 200 OK<br>Colección de DeliveryResource. |
| `GET`<br>`/api/v1/deliveries/{id}` | Obtiene los datos de una entrega según su identificador. | Path: id (integer). | 200 OK<br>DeliveryResource.<br>404 si no existe. |
 
**Módulo de Destinatarios (Recipients)**
 
Consulta y actualiza a las personas que reciben las alertas.
 
| Endpoint / Verbo HTTP | Descripción de la Acción | Parámetros Requeridos | Respuesta Esperada (JSON) |
|---|---|---|---|
| `GET`<br>`/api/v1/recipients` | Lista los destinatarios de las alertas. | Ninguno. | 200 OK<br>Colección de RecipientResource. |
| `GET`<br>`/api/v1/recipients/{id}` | Obtiene los datos de un destinatario según su identificador. | Path: id (integer). | 200 OK<br>RecipientResource.<br>404 si no existe. |
| `PUT`<br>`/api/v1/recipients/{id}` | Actualiza los datos de un destinatario existente. | Path: id (integer).<br>Body: UpdateRecipientResource (name, role, active, email?, phone?, controlCenterId?, channelIds?). | 200 OK<br>RecipientResource (actualizado).<br>Errores: 400, 404, 409. |
 
**Módulo de Canales de Notificación (NotificationChannels)**
 
Mantiene los canales por los que se notifican las alertas.
 
| Endpoint / Verbo HTTP | Descripción de la Acción | Parámetros Requeridos | Respuesta Esperada (JSON) |
|---|---|---|---|
| `POST`<br>`/api/v1/notification-channels` | Registra un nuevo canal de notificación. | Body: CreateNotificationChannelResource (code). | 201 Created<br>NotificationChannelResource (creado).<br>Errores: 400, 409. |
| `GET`<br>`/api/v1/notification-channels` | Lista canales de notificación registrados. | Ninguno. | 200 OK<br>Colección de NotificationChannelResource. |
| `GET`<br>`/api/v1/notification-channels/{id}` | Obtiene los datos de un canal de notificación según su identificador. | Path: id (integer). | 200 OK<br>NotificationChannelResource.<br>404 si no existe. |
| `PUT`<br>`/api/v1/notification-channels/{id}` | Actualiza los datos de un canal de notificación existente. | Path: id (integer).<br>Body: UpdateNotificationChannelResource (code). | 200 OK<br>NotificationChannelResource (actualizado).<br>Errores: 400, 404, 409. |
| `DELETE`<br>`/api/v1/notification-channels/{id}` | Elimina un canal de notificación del sistema. | Path: id (integer). | 200 OK<br>Confirmación de eliminación.<br>404 si no existe. |
 
**Módulo de Centros de Control (ControlCenters)**
 
Administra los centros de control que supervisan la operación.
 
| Endpoint / Verbo HTTP | Descripción de la Acción | Parámetros Requeridos | Respuesta Esperada (JSON) |
|---|---|---|---|
| `POST`<br>`/api/v1/control-centers` | Registra un nuevo centro de control. | Body: CreateControlCenterResource (code, name, zone, active?). | 201 Created<br>ControlCenterResource (creado).<br>Errores: 400, 409. |
| `GET`<br>`/api/v1/control-centers` | Lista centros de control registrados. | Ninguno. | 200 OK<br>Colección de ControlCenterResource. |
| `GET`<br>`/api/v1/control-centers/{id}` | Obtiene los datos de un centro de control según su identificador. | Path: id (integer). | 200 OK<br>ControlCenterResource.<br>404 si no existe. |
| `PUT`<br>`/api/v1/control-centers/{id}` | Actualiza los datos de un centro de control existente. | Path: id (integer).<br>Body: UpdateControlCenterResource (code, name, zone, active). | 200 OK<br>ControlCenterResource (actualizado).<br>Errores: 400, 404, 409. |
| `DELETE`<br>`/api/v1/control-centers/{id}` | Elimina un centro de control del sistema. | Path: id (integer). | 200 OK<br>Confirmación de eliminación.<br>404 si no existe. |
 
 
**Códigos de respuesta.** Las respuestas siguen una convención uniforme: `200` o `201` ante una operación exitosa (las eliminaciones responden `200`), `400` por errores de validación (con `ProblemDetails` localizado), `404` cuando el recurso no existe, `409` ante conflictos por duplicados y `500` con un `ProblemDetails` genérico ante fallas inesperadas.
 
**Ejemplo de uso: apertura de un servicio (TS02).** Para abrir el turno de un conductor se envía una petición `POST /api/v1/shifts` con los identificadores de su asignación, conductor, vehículo y ruta:
 
```json
{
  "assignmentId": 1,
  "driverId": 1,
  "vehicleId": 1,
  "routeId": 1,
  "status": "active",
  "startTime": "2026-11-08T08:00:00"
}
```
 
La respuesta (`201 Created`) devuelve el turno registrado, con su identificador y los campos calculados por el backend: `id`, `shiftDate`, `startTime`, `endTime`, `distanceKm`, `passengers`, `revenue`, `status`, `averageSpeedKmh`, `maxSpeedKmh` y `overspeedEvents`.
 
**Ejemplo de uso: verificación del conductor (TS01).** El servicio `POST /api/v1/authentication/driver-verification` recibe el código de empleado y devuelve la identidad del conductor con su unidad y su ruta (los valores del ejemplo son ilustrativos):
 
```json
{ "employeeCode": "SF-90210" }
```
 
```json
{
  "driverId": 1,
  "employeeCode": "SF-90210",
  "fullName": "…",
  "vehicleId": 1,
  "vehicleCode": "…",
  "route": "…"
}
```
 
Si el código no existe, el conductor no está activo, no tiene una asignación vigente o su vehículo no existe, el servicio responde con un `ProblemDetails` y los códigos `404` o `403` según el caso.

**<center> Vista General de los Endpoints Documentados </center>** <br>

![endpoints1](docs/assets/Cap5/sprint03/endpoints1.png) <br>

![endpoints2](docs/assets/Cap5/sprint03/endpoints2.png) <br>

**<center> Detalle de Parámetros y Esquemas en Endpoint POST </center>** <br>

![detalle-parametros-esquemas-endpoint](docs/assets/Cap5/sprint03/parametros1.png) <br>

![detalle-parametros-esquemas-endpoint](docs/assets/Cap5/sprint03/parametros2.png) <br>

![detalle-parametros-esquemas-endpoint](docs/assets/Cap5/sprint03/parametros3.png) <br>

**<center> Prueba de Ejecución (Try it out) e Interacción con el API </center>** <br>

![try-it-out1](docs/assets/Cap5/sprint03/try-it-out1.png) <br>
 
![try-it-out2](docs/assets/Cap5/sprint03/try-it-out2.png) <br>


##### 5.2.3.7. Software Deployment Evidence for Sprint Review

El despliegue es la actividad que pone el producto a disposición de sus usuarios fuera del entorno de desarrollo. En el Sprint 3 el reto principal consistió en publicar el backend junto con su base de datos y conectarlo con la aplicación web ya publicada, garantizando que las credenciales y la configuración sensible no se almacenaran en el repositorio. En este apartado se identifican los componentes desplegados y la plataforma que aloja a cada uno, se describe paso a paso el proceso seguido para el frontend y para el backend, y se presentan las evidencias gráficas de que los componentes se encuentran activos.
 
**A. Componentes desplegados y entornos cloud**
 
La solución se distribuye en cuatro componentes alojados en plataformas distintas, de acuerdo con las necesidades de cada uno: un sitio estático para la Landing Page, una aplicación web estática para el frontend, una aplicación de servidor para los Web Services y una base de datos administrada para la persistencia.
 
| Componente | Plataforma | Descripción | URL |
|---|---|---|---|
| Landing Page | GitHub Pages | Sitio estático de presentación del producto | https://github.com/AstroBusTeam/SecurityBus-landing-page-aw |
| Web Application (Frontend) | Firebase Hosting | Aplicación Vue 3 compilada con Vite y publicada como sitio estático | https://securitybus-730-aw-front-7bf31.web.app |
| Web Services (Backend) | Microsoft Azure – Web App Linux (.NET 10) | API REST en ASP.NET Core con documentación Scalar | https://astrobus-oficial-api-apavhdhrg3c9cqdm.chilecentral-01.azurewebsites.net/scalar/ |
| Base de datos | Azure Database for MySQL – servidor flexible | Base de datos relacional del backend, con acceso restringido mediante reglas de firewall y SSL | Acceso restringido (securitybus-apg-db.mysql.database.azure.com) |
 
Dado que el frontend y el backend se publican en dominios distintos, el navegador aplica la política de mismo origen, por lo que fue necesario habilitar explícitamente las peticiones entre ambos mediante CORS. Del mismo modo, la cadena de conexión a la base de datos se inyecta mediante variables de entorno para no exponer credenciales en el código fuente.
 
**B. Configuración paso a paso del proceso de despliegue**
 
*B.1. Despliegue del backend en Microsoft Azure*
 
El backend se ejecuta en una Web App Linux de Azure y se comunica con un servidor MySQL administrado. El proceso se llevó a cabo en los siguientes pasos:
 
**Paso 1: Preparación de la cuenta y selección de regiones.** Se utilizó la suscripción Azure for Students. Esta suscripción restringe las regiones disponibles (Brazil South, West US 3, Chile Central, México Central y North Central US), por lo que el equipo ubicó cada recurso en una de ellas: la Web App en West US 3 y la base de datos en Chile Central.
 
**Paso 2: Creación del grupo de recursos.** Se creó el grupo `securitybus-rg`, que agrupa todos los recursos del backend y permite administrarlos o eliminarlos conjuntamente.
 
**Paso 3: Creación del servidor MySQL.** Dentro del grupo de recursos se creó un servidor MySQL de tipo flexible llamado `securitybus-apg-db` en la región Chile Central, con su usuario administrador y su base de datos para el esquema de la aplicación. Se habilitó el acceso desde los servicios de Azure mediante la regla de red «Permitir el acceso público desde cualquier servicio de Azure», de modo que la Web App pueda conectarse al servidor. Para permitir la consulta directa de los datos desde MySQL Workbench durante el desarrollo, se agregó además una regla de firewall por cada integrante, con su dirección IP pública, desde la sección Networking del servidor.
 
**Paso 4: Creación de la Web App.** Se creó la aplicación web `securitybus-apg-api` con sistema operativo Linux, pila de ejecución .NET 10 y región West US 3.
 
**Paso 5: Configuración de las variables de entorno.** En la sección de configuración de la Web App se registraron las variables que reemplazan a los valores de desarrollo del archivo `appsettings.Production.json`: `DATABASE_URL` (servidor), `DATABASE_USER` (usuario), `DATABASE_SCHEMA` (esquema) y la clave de acceso. De este modo, ningún secreto se almacena en el repositorio. La carga de datos de ejemplo permanece desactivada en producción (`Database:SeedSampleData = false`).
 
**Paso 6: Configuración de CORS.** En `appsettings` se definió `Cors:AllowedOrigins` con los orígenes autorizados: `http://localhost:5173` (desarrollo) y los dominios de Firebase Hosting (`.web.app` y `.firebaseapp.com`). El backend aplica esta política mediante la política denominada «Frontend».
 
**Paso 7: Compilación y publicación.** Se compiló el proyecto en modo Release (`dotnet publish -c Release`), se comprimió el resultado en un archivo zip y se subió a Azure Cloud Shell. Desde allí se desplegó el paquete en la Web App con la herramienta de línea de comandos de Azure (`az webapp deploy --resource-group securitybus-rg --name securitybus-apg-api --src-path SecurityBus-API.zip --type zip`).
 
**Paso 8: Creación del esquema y verificación.** Al iniciar, la aplicación ejecuta `EnsureCreated()`, que crea las tablas y la vista `v_shift_summary` en la base de datos. Para verificar el despliegue se abrió la documentación Scalar de la Web App y se ejecutó una consulta de prueba (por ejemplo, `GET /api/v1/drivers`), que respondió correctamente.
 
*B.2. Despliegue del frontend en Firebase Hosting*
 
**Paso 1: Configuración de la URL del backend.** En el archivo `.env.production` se definió la variable `VITE_SAFEBUS_API_URL` con la URL de la Web App de Azure seguida del prefijo `/api/v1`.
 
**Paso 2: Instalación de dependencias y compilación.** Se ejecutó `npm install` y luego `npm run build`, que genera la carpeta `dist` con los archivos estáticos optimizados.
 
**Paso 3: Configuración de Firebase.** El proyecto de Firebase es `securitybus-730-aw-front-7bf31` (archivo `.firebaserc`). En `firebase.json` se indicó `dist` como carpeta pública y se definió una regla de reescritura que redirige todas las rutas a `/index.html`. Esta regla es necesaria porque la aplicación es de página única: sin ella, al recargar una ruta interna (por ejemplo, `/alerts/logs`) el servidor respondería con un error 404.
 
**Paso 4: Publicación.** Se ejecutó `firebase deploy --only hosting`, que sube el contenido de `dist` y lo publica en el dominio `securitybus-730-aw-front-7bf31.firebaseapp.com`.
 
*B.3. Landing Page en GitHub Pages*
 
La Landing Page se aloja en el repositorio `SecurityBus-landing-page-aw`. En la configuración del repositorio (*Settings → Pages*) se seleccionó como fuente la rama principal y la carpeta raíz, con lo que GitHub Pages publica automáticamente el HTML, CSS y JavaScript cada vez que se integra un cambio en esa rama.

*B.4. Conexión a la base de datos y configuración del equipo*

Con el fin de verificar los datos almacenados por la aplicación desplegada, se configuró el acceso al servidor MySQL de Azure desde MySQL Workbench.

Paso 1: Autorización de acceso. En la sección Networking del servidor securitybus-apg-db se agregó una regla de firewall con la IP pública de cada integrante.

Paso 2: Creación de la conexión. En MySQL Workbench se creó la conexión «Azure SecurityBus» con el host del servidor, el puerto 3306, el usuario administrador, el esquema securitybus y SSL en modo Require.

Paso 3: Verificación. Se ejecutó la consulta SELECT * FROM drivers; y se comprobó que los registros guardados corresponden a los que devuelve GET /api/v1/drivers en la documentación Scalar de producción.

Paso 4: Configuración local del equipo. Cada integrante definió su cadena de conexión en el archivo appsettings.Development.json, excluido del repositorio mediante .gitignore, de modo que ninguna credencial se almacena en el control de versiones. Con esta configuración, el backend ejecutado desde Rider utiliza el mismo esquema que la aplicación desplegada.
 
**C. Evidencias gráficas de despliegue**

Las siguientes capturas permiten verificar que los componentes se encuentran activos y correctamente configurados.

<center> Grupo de recursos `securitybus-rg` en Azure </center> <br>

![grupo recursos](docs/assets/Cap5/sprint03/grupo-recursos.png) <br>

<center> Web App `securitybus-apg-api` </center> <br>

![web app](docs/assets/Cap5/sprint03/web-app-api.png) <br>

<center> Variables de entorno de la Web App </center> <br>

![variable entorno](docs/assets/Cap5/sprint03/variables-entorno.png) <br>

<center> Servidor MySQL `securitybus-apg-db` </center> <br>

![servidor mysql](docs/assets/Cap5/sprint03/bd.png) <br>

<center> Documentación Scalar en producción </center> <br>

![scalar](docs/assets/Cap5/sprint03/documentacion-scalar.png) <br>

<center> Reglas de firewall del servidor MySQL </center> <br>

![reglas-firewall](docs/assets/Cap5/sprint03/reglas-firewall.png) <br>

<center> Conexión Azure SecurityBus configurada en MySQL Workbench </center> <br>

![conexion-azure](docs/assets/Cap5/sprint03/conexion-azure.png) <br>

<center> Esquema securitybus y tabla drivers consultados desde MySQL Workbench </center> <br>

![esquema-securitybus](docs/assets/Cap5/sprint03/esquema-securitybus.png) <br>

<center> Prueba en Scalar de producción: operación sobre drivers y su reflejo en la base de datos </center> <br>

![prueba-scalar1](docs/assets/Cap5/sprint03/prueba-scalar1.png) <br>

![prueba-scalar2](docs/assets/Cap5/sprint03/prueba-scalar2.png) <br>

![reflejo-bd](docs/assets/Cap5/sprint03/reflejo-bd.png) <br>

![reflejo-frontend](docs/assets/Cap5/sprint03/reflejo-frontend.png) <br>

<center> Frontend publicado en Firebase Hosting </center> <br>

![firebase](docs/assets/Cap5/sprint03/firebase-hosting.png) <br>

<center> Aplicación web consumiendo el backend desplegado </center> <br>

![firebase](docs/assets/Cap5/sprint03/app-web.png) <br>

<center> Configuración de GitHub Pages de la Landing Page (Settings > Pages) </center> <br>

![conf-github-pages](docs/assets/Cap5/sprint03/conf-github-pages.png) <br>

<center> Landing Page publicada </center> <br>

![firebase](docs/assets/Cap5/sprint03/landing-page-publicada.png) <br>

##### 5.2.3.8. Team Collaboration Insights during Sprint

El trabajo colaborativo es uno de los pilares del desarrollo de software en equipo. Más allá de la cantidad de código producido, interesa evidenciar que el equipo se organizó, revisó mutuamente sus cambios y mantuvo un historial ordenado que permita reconstruir las decisiones tomadas. En esta sección se describe la estrategia de ramas y de integración empleada durante el Sprint 3, el aporte de cada integrante y las analíticas extraídas de los repositorios que respaldan dicha participación.
 
Durante el Sprint 3 se mantuvo la estrategia GitFlow definida en la configuración del proyecto. Cada bounded context se desarrolló en una rama propia (`feature/shared`, `feature/fleet-bounded-context`, `feat/iam`, `feature/alerts`, `feature/operation` y `feature/internationalization`), creada a partir de `develop`, y sus cambios se integraron mediante Pull Requests, que permitieron revisar el código antes de incorporarlo. Tras su verificación, los cambios de `develop` se integraron en `main`. Los commits siguieron la convención Conventional Commits (`feat`, `fix`, `docs`, `chore`, `revert`), lo que facilita rastrear el propósito de cada cambio. El repositorio del backend registra 77 commits entre el 05 y el 08 de noviembre, repartidos entre los cinco integrantes, y el equipo mantuvo además un trabajo continuo sobre el frontend para su integración y documentación.
 
| Integrante | Aporte principal en el backend |
|---|---|
| Andy Pillaca (apillacag) | Estructura del proyecto, bounded context Alerts, internacionalización, cadena de conexión y despliegue |
| Boris Alvarado (borisalvaradomillanPE) | Shared: modelo base, repositorio, Unit of Work, `AppDbContext`, datos de ejemplo y OpenAPI localizado |
| Bryan Martinez (BryanMR1) | Fleet: agregados, servicios, repositorios, controladores y fachada ACL |
| Alexander Justo (AlexanderJusto) | Operations: dominio, aplicación, infraestructura e interfaces |
| Ian Nawrocki | IAM: verificación de la identidad del conductor |

Las evidencias muestran que todos los integrantes participaron en el desarrollo, con commits distribuidos a lo largo del Sprint e integraciones frecuentes hacia la rama `develop`. Entre las actividades colaborativas más relevantes destacan:
 
- Desarrollo conjunto de los bounded contexts del backend (Shared, Fleet, Operations, Alerts e IAM) bajo la arquitectura DDD.
- Implementación de la persistencia relacional con Entity Framework Core y carga de datos de ejemplo.
- Documentación interactiva de los endpoints con OpenAPI y Scalar, y localización de la API en español e inglés.
- Adaptación del frontend para consumir los Web Services y reemplazar la Fake API.
- Configuración de CORS, variables de entorno y despliegue del backend en Azure.
- Documentación del código del frontend para facilitar su mantenimiento.

Repositorio del backend: https://github.com/AstroBusTeam/AstroBusTeam-BackEnd
 
Repositorio del frontend: https://github.com/AstroBusTeam/AstroBusTeam-FrontEnd

<center> Evidencia 1: Gráfico de contribuciones por integrante del equipo </center> <br>

![Evidencia 1](docs/assets/Cap5/sprint03/evidence1.png) <br>

<center> Evidencia 2: Resumen de actividad del Sprint mediante GitHub Pulse </center> <br>

![Evidencia 2](docs/assets/Cap5/sprint03/evidence2.png) <br>

<center> Evidencia 3: Gestión colaborativa mediante Pull Requests y merges </center> <br>

![Evidencia 3](docs/assets/Cap5/sprint03/evidence3.png) <br>

<center> Evidencia 4: Organización de ramas bajo estrategia GitFlow </center> <br>

![Evidencia 4](docs/assets/Cap5/sprint03/evidence4.png) <br>

<center> Evidencia 5: Gráfico de contribuciones del frontend </center> <br>

![Evidencia 5](docs/assets/Cap5/sprint03/evidence5.png) <br>

Actividades colaborativas más relevantes:

* Diseño de los contextos Iam, Fleet, Operations y Alerts bajo Domain-Driven Design.
* Persistencia con Entity Framework Core, claves foráneas, auditoría y Unit of Work.
* Documentación de los endpoints con OpenAPI y Scalar en español e inglés.
* Localización de los mensajes de error de la API.
* Adaptación de la Web Application para consumir los Web Services.

#### 5.2.4. Sprint 4

##### 5.2.4.1. Sprint Planning 4

La planificación del Sprint 4 cierra el ciclo de entregas del proyecto. En ella el equipo revisó el estado del producto al terminar el Sprint 3, tomó las recomendaciones de ese Sprint como punto de partida y fijó el objetivo, las historias técnicas seleccionadas y la capacidad de trabajo comprometida para la entrega final. La siguiente tabla resume el acta de la reunión.
 
| Sprint # | Sprint 4 |
|---|---|
| **Sprint Planning Background** | |
| Date | 16/11/2026 |
| Time | 4:00 PM |
| Location | Virtual |
| Prepared By | Pillaca Gonzales, Andy Saúl |
| Attendees (to planning meeting) | Alvarado Millan, Boris / Justo Yauricasa, Alexander Paolo / Martinez Ramos, Bryan Felix / Pillaca Gonzales, Andy Saúl / Nawrocki Loureiro, Ian Andre |
| Sprint 3 Review Summary | Durante el Sprint 3 se construyeron los Web Services de SecurityBus con C# y ASP.NET Core (.NET 10), organizados en los bounded contexts Shared, Fleet, Operations, Alerts e IAM, con persistencia en MySQL mediante Entity Framework Core y documentación con OpenAPI y Scalar. El backend se desplegó en Microsoft Azure, la aplicación web dejó de usar la Fake API para consumirlo mediante el módulo `backend-adapter.js` y se realizaron las entrevistas de validación con evaluación heurística. |
| Sprint 3 Retrospective Summary | El equipo destacó que dividir el trabajo por bounded context permitió avanzar en paralelo y que los Pull Requests mantuvieron un historial ordenado. Como principal oportunidad de mejora, se identificó que los endpoints no exigían credenciales: el ingreso del conductor se validaba solo con su código de empleado y cualquier cliente podía invocar las operaciones de gestión. También se acordó documentar el despliegue paso a paso para que cualquier integrante pudiera reproducirlo. |
| **Sprint Goal & User Stories** | |
| Sprint 4 Goal | Implementar la autenticación y la autorización de los Web Services con tokens JWT y control de permisos por rol (administrador, operador y conductor), integrar el acceso diferenciado de la empresa y del conductor en la aplicación web, volver a desplegar la solución en Microsoft Azure con su configuración por variables de entorno y cerrar las observaciones pendientes para la entrega final. El objetivo se considerará cumplido cuando ninguna operación protegida responda sin un token válido, cada rol acceda solo a lo que le corresponde y la aplicación publicada opere de extremo a extremo sobre el backend desplegado. |
| Sprint 4 Velocity | 8 Story Points |
| Sum of Story Points | 8 Story Points (TS07: 5, TS13: 3) |

##### 5.2.4.2. Aspect Leaders and Collaborators

La matriz de liderazgo y colaboración reparte las responsabilidades del Sprint de forma explícita: para cada aspecto se designa a un integrante líder (L), responsable de coordinar su avance y de responder por su calidad, y se reconoce al resto como colaboradores (C). En el Sprint 3 el trabajo se dividió por bounded context; en el Sprint 4, en cambio, la seguridad atraviesa todos los contextos, por lo que el equipo organizó los aspectos según las capas de la solución que debían cambiar. Los aspectos definidos fueron los siguientes:
 
1. **IAM (autenticación y autorización):** emisión y validación de tokens JWT, roles y verificación del conductor con token.
2. **Protección de servicios:** aplicación de los permisos por rol sobre los controladores de Fleet, Operations, Alerts y Users.
3. **Shared (configuración de seguridad):** secreto de firma, cifrado de contraseñas, primer administrador, usuarios de ejemplo y respuestas de error localizadas.
4. **Frontend Authentication & Deployment:** pantalla de acceso de la empresa, sesión, guardia de rutas por rol y redespliegue en Azure y Firebase.
5. **Validation & Documentation:** pruebas de autorización por rol, documentación de los servicios y evidencias del informe.

| Team Member (Last Name, First Name) | GitHub Username | IAM | Protección de servicios | Shared | Frontend Authentication & Deployment | Validation & Documentation |
|------------------------|-----------------------|---|---|-------|---|---|
| Alvarado Millan, Boris | borisalvaradomillanPE | C | C | **L** | C | C |
| Justo Yauricasa, Alexander Paolo | AlexanderJusto | C | C | C | C | **L** |
| Martinez Ramos, Bryan Felix | BryanMR1 | C | **L** | C | C | C |
| Nawrocki Loureiro, Ian Andre | IanNaw | **L** | C | C | C | C |
| Pillaca Gonzales, Andy Saúl | apillacag | C | C | C | **L** | C |
 
Cada aspecto tuvo un líder distinto, lo que permitió desarrollar en paralelo la lógica de autenticación, la protección de los servicios y la integración con la aplicación web. La siguiente tabla precisa el alcance de cada aspecto y sus entregables principales.
 
| Aspecto | Líder | Alcance | Entregables principales |
|---|---|---|---|
| IAM | Ian Nawrocki | Identidad y credenciales | `POST /api/v1/tokens`, servicio de generación de tokens JWT, `RequestAuthorizationMiddleware`, token del conductor en `driver-verification` |
| Protección de servicios | Bryan Martinez | Permisos por rol en los controladores | Atributo `[Authorize]` con roles en Fleet, Operations, Alerts y Users |
| Shared | Boris Alvarado | Configuración transversal de seguridad | Variable `TokenSettings__Secret`, cifrado BCrypt, administrador inicial, usuarios de ejemplo por rol, respuestas 401 y 403 localizadas |
| Frontend Authentication & Deployment | Andy Pillaca | Acceso en la aplicación web y publicación | `staff-sign-in`, `authentication.guard.js`, interceptor de Axios, redespliegue en Azure y Firebase |
| Validation & Documentation | Alexander Justo | Verificación y documentación | Pruebas de autorización por rol, documentación en Scalar con token Bearer, evidencias del Sprint |

##### 5.2.4.3. Sprint Backlog 4

El Sprint Backlog 4 descompone en tareas las historias seleccionadas del Product Backlog. En esta iteración se priorizaron las Technical Stories **TS07 (Servicio de autenticación de peticiones)** y **TS13 (Servicio de verificación de permisos)**, que el equipo había dejado como recomendación al cierre del Sprint 3. Como en el Sprint anterior, se registraron además tareas de soporte técnico que no derivan de una historia del Product Backlog: la integración del frontend, el redespliegue, las pruebas y la documentación, por lo que figuran sin identificador de historia.
 
Tablero del Sprint 4: COMPLETAR (enlace de Trello)
 
| User Story Id | User Story Title | Work Item / Task Id | Work Item / Task Title | Description | Estimation | Assigned To | Status |
|---|---|---|---|---|---|---|---|
| TS07 | Servicio de autenticación de peticiones | T41 | Emisión de tokens | `POST /api/v1/tokens` valida usuario y contraseña y devuelve un token JWT firmado con vigencia de 8 horas. | 4h | Ian Nawrocki | Done |
| TS07 | Servicio de autenticación de peticiones | T42 | Protección global de peticiones | Filtro de autorización aplicado a todos los controladores; solo `tokens` y `driver-verification` son públicos. | 3h | Ian Nawrocki | Done |
| TS07 | Servicio de autenticación de peticiones | T43 | Token del conductor | `POST /api/v1/authentication/driver-verification` devuelve, además de la identidad, un token con rol de conductor. | 2h | Ian Nawrocki | Done |
| TS07 | Servicio de autenticación de peticiones | T44 | Secreto y primer administrador | Secreto de firma por variable de entorno (la aplicación no inicia sin él), contraseñas con BCrypt y creación del primer administrador. | 3h | Boris Alvarado | Done |
| TS13 | Servicio de verificación de permisos | T45 | Permisos en Fleet | Roles admin, operator y driver; gestión de conductores, vehículos, rutas y asignaciones solo para admin y operator. | 3h | Bryan Martinez | Done |
| TS13 | Servicio de verificación de permisos | T46 | Permisos en Operations y Alerts | Restricción de las operaciones de gestión de posiciones, alertas, tipos, intentos, entregas, canales y centros de control. | 3h | Alexander Justo | Done |
| TS13 | Servicio de verificación de permisos | T47 | Gestión de usuarios | Todas las operaciones de `/api/v1/users` restringidas al rol administrador. | 2h | Bryan Martinez | Done |
| TS13 | Servicio de verificación de permisos | T48 | Respuestas 401 y 403 | Errores `ProblemDetails` localizados en español e inglés: 401 sin token válido y 403 con rol insuficiente. | 2h | Boris Alvarado | Done |
| — | Integración del frontend (soporte técnico) | T49 | Acceso de la empresa | Pantalla `staff-sign-in`, inicio de sesión con usuario y contraseña y sesión guardada en el navegador. | 4h | Andy Pillaca | Done |
| — | Integración del frontend (soporte técnico) | T50 | Guardia de rutas e interceptor | Redirección según el rol, envío del token en cada petición y cierre de sesión ante una respuesta 401. | 4h | Andy Pillaca | Done |
| — | Despliegue (soporte técnico) | T51 | Redespliegue en Azure | Nuevo grupo de recursos, servidor MySQL y Web App con las variables de seguridad y de CORS; publicación del frontend en Firebase. | 5h | Andy Pillaca | Done |
| — | Validación (soporte técnico) | T52 | Pruebas de autorización | Casos 200, 401 y 403 por rol en Scalar y en la aplicación, y corrección de las incidencias encontradas. | 4h | Todo el equipo | Done |
| — | Documentación de la API | T53 | Documentación de seguridad | Documentación de `tokens`, del token del conductor y de los permisos por rol en Scalar y en el informe. | 3h | Alexander Justo | Done |

##### 5.2.4.4. Development Evidence for Sprint Review

Esta sección presenta la evidencia del desarrollo de la iteración: qué se construyó para asegurar la solución y mediante qué commits quedó registrado en los repositorios.
 
Durante el Sprint 4 el equipo incorporó la seguridad a los Web Services y a la aplicación web sin alterar la arquitectura por bounded contexts definida en el Sprint 3. En el backend, el contexto IAM pasó de verificar la identidad del conductor a emitir y validar tokens JWT. El flujo es el siguiente: el cliente obtiene un token en `POST /api/v1/tokens` (usuarios de la empresa) o en `POST /api/v1/authentication/driver-verification` (conductores) y lo envía en el encabezado `Authorization: Bearer`. Un middleware lee el token y almacena la identidad del solicitante; luego un filtro de autorización, registrado de forma global, rechaza con **401** toda petición sin token válido y con **403** toda petición cuyo rol no esté permitido para la operación.
 
Los componentes principales de la implementación fueron los siguientes:
 
- **Tokens JWT:** firmados con una clave secreta que se lee de la variable de entorno `TokenSettings__Secret`. Si la variable no existe o es demasiado corta, la aplicación no inicia, lo que evita publicar el backend sin protección. La vigencia del token es de 8 horas.
- **Roles:** `admin`, `operator` y `driver`. Las operaciones de gestión de Fleet, Operations y Alerts requieren `admin` u `operator`, y la administración de usuarios requiere `admin`.
- **Contraseñas:** se almacenan cifradas con BCrypt y nunca se devuelven en las respuestas.
- **Endpoints públicos:** únicamente la emisión de tokens y la verificación del conductor, que es el paso previo a la sesión.
- **Aplicación web:** el módulo IAM incorporó la pantalla de acceso de la empresa, el almacenamiento de la sesión, una guardia de rutas que separa lo que puede ver el conductor de lo que puede ver la empresa y un interceptor de Axios que adjunta el token y cierra la sesión cuando el backend responde 401.
La siguiente tabla reúne los commits que representan los hitos principales del Sprint. Se obtienen de cada repositorio con el comando:

**Repositorio del backend**
 
| Repository | Branch | Commit Id | Commit Message | Committed on (Date) |
|---|---|---|---|---|
| AstroBusTeam-BackEnd | `main` | `5619c21` | Merge pull request #10 from AstroBusTeam/develop | 30/11/2026 |
| AstroBusTeam-BackEnd | `develop` | `eb3e9f2` | docs(fleet): explain the single active assignment rule | 30/11/2026 |
| AstroBusTeam-BackEnd | `develop` | `05f6aab` | docs(alerts): explain escalation of alerts to critical | 30/11/2026 |
| AstroBusTeam-BackEnd | `develop` | `9543e58` | docs: clarify error handling for unknown usernames and wrong passwords | 30/11/2026 |
| AstroBusTeam-BackEnd | `develop` | `bdcad94` | docs: clarify identity verification requirements for drivers | 30/11/2026 |
| AstroBusTeam-BackEnd | `develop` | `e73b072` | docs: clarify behavior for position updates and password handling in Vehicle and User models | 30/11/2026 |
| AstroBusTeam-BackEnd | `develop` | `6ec309c` | docs: add clarifications for priority normalization in Delivery and username uniqueness in UserCommandService | 30/11/2026 |
| AstroBusTeam-BackEnd | `develop` | `c72e37c` | docs: add comments in Assignment | 30/11/2026 |
| AstroBusTeam-BackEnd | `develop` | `73f397b` | docs: add comments in Alert | 30/11/2026 |
| AstroBusTeam-BackEnd | `develop` | `f420028` | docs(config): clarify JWT validation, API responses and database configuration | 30/11/2026 |
| AstroBusTeam-BackEnd | `develop` | `dad9fce` | docs(persistence): clarify referential integrity, cascade deletion and naming conventions | 30/11/2026 |
| AstroBusTeam-BackEnd | `develop` | `6e01b2e` | docs(fleet): clarify driver validation, data privacy and deletion constraints | 30/11/2026 |
| AstroBusTeam-BackEnd | `main` | `c9fe2ee` | Merge pull request #11 from AstroBusTeam/develop | 30/11/2026 |
| AstroBusTeam-BackEnd | `develop` | `8751728` | feat: improve backend | 29/11/2026 |
 
**Repositorio del frontend**
 
| Repository | Branch | Commit Id | Commit Message | Committed on (Date) |
|---|---|---|---|---|
| AstroBusTeam-FrontEnd | `develop` | `552fe70` | feat: improve frontend | 29/11/2026 |
| AstroBusTeam-FrontEnd | `main` | `fb03484` | Merge branch 'main' into develop | 29/11/2026 |
| AstroBusTeam-FrontEnd | `main` | `1aa6e57` | Merge pull request #10 from AstroBusTeam/develop | 29/11/2026 |
| AstroBusTeam-FrontEnd | `develop` | `4ab9668` | docs(operations): document speed limit and warning thresholds | 30/11/2026 |
| AstroBusTeam-FrontEnd | `develop` | `3cc568e` | docs(operations): explain the driver score formula | 30/11/2026 |
| AstroBusTeam-FrontEnd | `develop` | `ea24674` | refactor: enhance comments for clarity in operations and shift management | 30/11/2026 |
| AstroBusTeam-FrontEnd | `develop` | `88bc799` | refactor: enhance comments for clarity in operations routes and views | 30/11/2026 |
| AstroBusTeam-FrontEnd | `develop` | `29f60fc` | refactor: enhance comments for clarity in alert detail, control center, staff sign-in, fleet map, and layout components | 30/11/2026 |
| AstroBusTeam-FrontEnd | `develop` | `36910f1` | docs: document the rules for active assignment and cancellation of alerts | 30/11/2026 |
| AstroBusTeam-FrontEnd | `develop` | `5ec19a2` | docs: document the cancellation window for the panic button | 30/11/2026 |
| AstroBusTeam-FrontEnd | `develop` | `2c445f2` | docs: document the risks associated with creating panic alerts | 30/11/2026 |
| AstroBusTeam-FrontEnd | `develop` | `2f7dcb3` | docs(app): clarify unauthorized handling, dark mode and tooltip configuration | 30/11/2026 |
| AstroBusTeam-FrontEnd | `develop` | `040de2b` | docs(fleet): document resource loading and API state synchronization | 30/11/2026 |
| AstroBusTeam-FrontEnd | `develop` | `a34d73f` | docs(iam): clarify session restoration and authentication behavior | 30/11/2026 |
| AstroBusTeam-FrontEnd | `main` | `ee7b7d5` | Merge pull request #11 from AstroBusTeam/develop | 30/11/2026 |

Los commits registrados corresponden a los cinco integrantes del equipo, lo que evidencia que todos participaron en el cierre del Sprint:
 
| Integrante (GitHub) | Commits del Sprint visibles en la evidencia | Aporte |
|---|---|---|
| apillacag | Mejoras de backend y frontend; integración de ramas mediante Pull Requests | Consolidación de las versiones finales en `develop` y `main` |
| BryanMR1 | Documentación de Fleet, persistencia, configuración JWT, sesión y manejo de accesos no autorizados | Reglas de validación, integridad de datos y autenticación |
| IanNaw | Documentación de servicios de usuarios y de verificación de identidad; comentarios en vistas del frontend | Claridad del código en IAM y en la interfaz |
| borisalvaradomillanPE | Documentación de asignaciones, escalación de alertas, puntaje del conductor y umbrales de velocidad | Reglas de negocio de Fleet, Alerts y Operations |
| ConeroMen | Documentación de alertas, asignaciones y del botón de pánico | Reglas de alertas y de cancelación |

##### 5.2.4.5. Execution Evidence for Sprint Review

La evidencia de ejecución muestra que la seguridad funciona de extremo a extremo: que la aplicación web obtiene un token, que lo envía en cada petición, que el backend lo valida y que cada rol accede solo a lo que le corresponde. Para ello se describen los flujos que quedaron operativos y se presentan las capturas de cada pantalla.
 
**Acceso diferenciado por tipo de usuario.** La aplicación distingue dos formas de ingresar. El conductor ingresa con su código de empleado en la pantalla de verificación, y el backend, además de comprobar que esté activo y tenga una unidad asignada, le entrega un token con rol de conductor. La empresa ingresa con usuario y contraseña en la pantalla de acceso de la empresa, y el backend devuelve un token con el rol del usuario (administrador u operador). Quienes tienen rol de conductor no pueden usar la pantalla de la empresa y son dirigidos al acceso del conductor.
 
| Flujo | Pantalla (ruta) | Servicio del backend consumido |
|---|---|---|
| Verificación del conductor con token | Acceso conductor (`/iam/identity-verification`) | `POST /authentication/driver-verification` |
| Inicio de sesión de la empresa | Acceso empresa (`/iam/staff-sign-in`) | `POST /tokens` |
| Operación del conductor | Inicio, mapa, botón de pánico, historial (`/operations/...`) | `/shifts`, `/alerts`, `/vehicle-positions` con token de conductor |
| Administración de la empresa | Centro de control, conductores, vehículos y asignaciones (`/administration/...`) | `/drivers`, `/vehicles`, `/assignments` con token de admin u operator |
| Sesión vencida | Cualquier pantalla protegida | Respuesta 401: la aplicación cierra la sesión y pide ingresar de nuevo |
 
**Control de acceso por rol en la interfaz.** Una guardia de rutas revisa cada navegación. Sin sesión, cualquier ruta privada redirige al acceso del conductor. Con sesión de la empresa, solo se permiten la administración y el registro de alertas. Con sesión de conductor, se bloquean la administración y el registro de alertas, que corresponden a la central.
 
**Pruebas de autorización sobre los Web Services.** Se verificó el comportamiento de la API con tokens de cada rol. La tabla resume los escenarios probados y el resultado esperado.
 
| Escenario | Solicitante | Resultado esperado |
|---|---|---|
| Consultar cualquier recurso protegido sin token | Sin token | 401 Unauthorized |
| Iniciar sesión con credenciales incorrectas | Cualquiera | 401 Unauthorized |
| Iniciar sesión con un usuario inactivo | Usuario inactivo | 403 Forbidden |
| Registrar un conductor | Token de operator | 200 / 201 |
| Registrar un conductor | Token de driver | 403 Forbidden |
| Listar usuarios | Token de admin | 200 OK |
| Listar usuarios | Token de operator | 403 Forbidden |
| Verificar a un conductor con código válido | Público | 200 OK con token |
 
<div align="center">
  <h5>Acceso de la empresa con usuario y contraseña</h5>
  <img src="docs/assets/Cap5/sprint04/sprint4_staff_sign_in.png" alt="Acceso empresa" width="80%">
</div>
<div align="center">
  <h5>Verificación del conductor</h5>
  <img src="docs/assets/Cap5/sprint04/sprint4_driver_verification.png" alt="Verificación del conductor" width="80%">
</div>
<div align="center">
  <h5>Centro de control con la sesión de la empresa</h5>
  <img src="docs/assets/Cap5/sprint04/sprint4_control_center.png" alt="Centro de control" width="80%">
</div>
<div align="center">
  <h5>Respuesta 401 sin token en Scalar</h5>
  <img src="docs/assets/Cap5/sprint04/sprint4_scalar_401.png" alt="Respuesta 401" width="80%">
</div>
<div align="center">
  <h5>Acceso como rol de Operador y obtener token en Scalar</h5>
  <img src="docs/assets/Cap5/sprint04/sprint4_operator.png" alt="acceso rol operador y obtener token" width="80%">
  <h5>Respuesta 403 con un rol insuficiente en Scalar</h5>
  <img src="docs/assets/Cap5/sprint04/sprint4_scalar_403.png" alt="Respuesta 403" width="80%">
</div>

Para ilustrar la navegación completa y las restricciones por rol se preparó un video de ejecución:
 
- **Video de ejecución del Sprint 4:** 

##### 5.2.4.6. Services Documentation Evidence for Sprint Review

La documentación de los servicios es el contrato entre el backend y quienes lo consumen. En el Sprint 4 se actualizó para reflejar la seguridad: la especificación OpenAPI publicada en Scalar indica ahora qué operaciones son públicas, cuáles exigen un token y qué respuestas 401 y 403 puede devolver cada una. Para probar una operación protegida desde Scalar, se obtiene primero un token en `POST /api/v1/tokens` y se registra en la opción de autenticación Bearer de la herramienta.
 
Con estos cambios, la API expone **67 operaciones distribuidas en 16 recursos**: el único recurso nuevo respecto al Sprint 3 es `tokens`.
 
- **Repositorio del backend:** https://github.com/AstroBusTeam/AstroBusTeam-BackEnd
- **Repositorio del frontend:** https://github.com/AstroBusTeam/AstroBusTeam-FrontEnd
- **Documentación interactiva:** https://astrobus-oficial-api-apavhdhrg3c9cqdm.chilecentral-01.azurewebsites.net/scalar/

**Módulo de Tokens**
 
Permite a los usuarios de la empresa obtener un token de acceso.
 
| Endpoint / Verbo HTTP | Descripción de la Acción | Parámetros Requeridos | Respuesta Esperada (JSON) |
|---|---|---|---|
| `POST /api/v1/tokens` | Valida las credenciales del usuario y emite un token JWT con vigencia de 8 horas. Es público. | Body: `SignInResource` (`username`, `password`). | **200 OK**: `AuthenticatedUserResource` (`username`, `role`, `driverId?`, `token`, `expiresAt`). Errores: 400, 401, 403. |
 
**Módulo de Autenticación y Acceso**
 
| Endpoint / Verbo HTTP | Descripción de la Acción | Parámetros Requeridos | Respuesta Esperada (JSON) |
|---|---|---|---|
| `POST /api/v1/authentication/driver-verification` | Verifica que el código de empleado pertenezca a un conductor habilitado con asignación activa y emite su token con rol de conductor. Es público. | Body: `VerifyDriverResource` (`employeeCode`). | **200 OK**: `DriverIdentityResource` (`driverId`, `employeeCode`, `fullName`, `vehicleId`, `vehicleCode`, `route`, `token`, `expiresAt`). Errores: 400, 403, 404. |
 
**Módulo de Usuarios**
 
Todas las operaciones de `/api/v1/users` (crear, listar, consultar, actualizar y eliminar) exigen un token con rol `admin`. Sin token responden 401 y con otro rol responden 403.
 
**Permisos por rol sobre los recursos del sistema**
 
| Recurso | Público | Cualquier usuario autenticado | admin y operator | Solo admin |
|---|:---:|:---:|:---:|:---:|
| `tokens` | Sí | | | |
| `authentication/driver-verification` | Sí | | | |
| `drivers`, `vehicles`, `bus-routes`, `assignments` (altas, ediciones y bajas) | | | Sí | |
| `alert-types`, `control-centers`, `notification-channels`, `alert-attempts` | | | Sí | |
| `alerts`, `deliveries`, `recipients`, `vehicle-positions` (operaciones de gestión) | | | Sí | |
| `shifts` y demás consultas y operaciones del conductor | | Sí | | |
| `users` | | | | Sí |
 
**Respuestas de error de seguridad.** Todas siguen el estándar `ProblemDetails` (RFC 7807) y se localizan en español o inglés según el idioma de la petición:
 
| Código | Cuándo ocurre |
|---|---|
| 401 Unauthorized | La petición no incluye un token válido o el token venció |
| 403 Forbidden | El token es válido, pero el rol no tiene permiso para la operación, o el usuario está inactivo |
 
<div align="center">
  <h5>Scalar mostrando el recurso Tokens y la autenticación Bearer</h5>
  <img src="docs/assets/Cap5/sprint04/sprint4_scalar_tokens.png" alt="Scalar Tokens" width="80%">
</div>
<div align="center">
  <h5>Obtención del token y respuesta del backend desplegado</h5>
  <img src="docs/assets/Cap5/sprint04/sprint4_token_response.png" alt="Respuesta del token" width="80%">
</div>


##### 5.2.4.7. Software Deployment Evidence for Sprint Review

El Sprint 4 introdujo un cambio que exigió volver a desplegar el backend: la aplicación necesita ahora un secreto de firma de tokens que no puede almacenarse en el repositorio. Aprovechando este cambio, el equipo documentó el proceso completo de despliegue en una guía paso a paso, de modo que cualquier integrante pueda reproducirlo en su propia suscripción, y publicó una versión nueva de la solución en un grupo de recursos independiente. Este apartado identifica los componentes, describe el proceso seguido y presenta las evidencias.
 
**A. Componentes desplegados y entornos cloud**
 
| Componente | Plataforma | Descripción | URL |
|---|---|---|---|
| Landing Page | GitHub Pages | Sitio estático de presentación del producto | https://github.com/AstroBusTeam/SecurityBus-landing-page-aw |
| Web Application (Frontend) | Firebase Hosting | Aplicación Vue 3 compilada con Vite, ahora apuntando al backend del Sprint 4 | https://securitybus-730-aw-front-7bf31.web.app |
| Web Services (Backend) | Microsoft Azure, Web App Linux (.NET 10) | API REST en ASP.NET Core con autenticación JWT y documentación Scalar | https://astrobus-oficial-api-apavhdhrg3c9cqdm.chilecentral-01.azurewebsites.net/scalar/ |
| Base de datos | Azure Database for MySQL, servidor flexible | Base relacional con acceso restringido por firewall y SSL | Acceso restringido (astrobus-oficial-mysql.mysql.database.azure.com) |
 
**B. Configuración paso a paso del despliegue del backend en Microsoft Azure**
 
Paso 1: Creación del grupo de recursos. Se creó el grupo `astrobus-oficial-rg` en la suscripción Azure for Students, en la región Chile Central, para agrupar los recursos de esta versión y poder administrarlos o eliminarlos conjuntamente.
 
Paso 2: Creación del servidor MySQL. Se creó el servidor flexible `astrobus-oficial-mysql` (MySQL 8.0, nivel Burstable B1ms, autenticación por usuario y contraseña) y la base de datos `astrobus` con juego de caracteres `utf8mb4`. En la sección Networking se habilitó el acceso desde los servicios de Azure para la Web App y se agregó la dirección IP pública de cada integrante que necesitaba consultar los datos desde MySQL Workbench.
 
Paso 3: Creación de la Web App. Se creó la aplicación `astrobus-oficial-api` con sistema operativo Linux, pila de ejecución .NET 10 y plan de precios Basic B1. Azure le asignó el dominio predeterminado con sufijo aleatorio que se muestra en la tabla anterior.
 
Paso 4: Configuración de las variables de entorno. En la sección Environment variables de la Web App se registraron las siguientes variables, de modo que ningún secreto se almacena en el repositorio:
 
| Variable | Propósito |
|---|---|
| `DATABASE_URL`, `DATABASE_USER`, `DATABASE_PASSWORD`, `DATABASE_SCHEMA` | Conexión al servidor MySQL |
| `TokenSettings__Secret` | Clave de firma de los tokens JWT. Si falta o es muy corta, la aplicación no inicia |
| `Database__SeedSampleData` | Carga inicial de datos de ejemplo y de los usuarios de cada rol; se desactiva una vez cargados |
| `Cors__AllowedOrigins__0`, `__1` y `__2` | Orígenes autorizados: el entorno de desarrollo y los dos dominios de Firebase Hosting |
 
Paso 5: Activación de HTTPS. En la configuración general de la Web App se activó la opción *HTTPS Only*.
 
Paso 6: Compilación y publicación. Desde la carpeta de la solución se ejecutó `dotnet publish AstroBusTeam-BackEnd/AstroBusTeam-BackEnd.csproj -c Release -o out`, se comprimió el resultado en `app.zip` y se desplegó con la herramienta de línea de comandos de Azure: `az webapp deploy --resource-group astrobus-oficial-rg --name astrobus-oficial-api --src-path app.zip --type zip`.
 
Paso 7: Verificación. Al iniciar, la aplicación crea las tablas y la vista `v_shift_summary` y carga los datos de ejemplo. Se abrió la documentación Scalar, se obtuvo un token en `POST /api/v1/tokens` con un usuario administrador y se comprobó que las operaciones protegidas respondían con ese token y rechazaban las peticiones sin él.
 
**C. Despliegue del frontend en Firebase Hosting**
 
En el archivo `.env.production` se definió `VITE_SAFEBUS_API_URL` con la dirección completa de la Web App seguida del prefijo `/api/v1`, y el archivo `.env.development` conservó la dirección del backend local. Se ejecutó `npm run build` y luego `firebase deploy --only hosting`, que publica la carpeta `dist` en el proyecto `securitybus-730-aw-front-7bf31`. Cada vez que cambia la URL del backend es necesario compilar y publicar de nuevo, porque el valor queda fijo dentro de los archivos generados.
 
**D. Conexión desde MySQL Workbench**
 
Para verificar los datos almacenados, cada integrante creó una conexión llamada «Azure AstroBus» con el host del servidor, el puerto 3306, el usuario administrador, el esquema `astrobus` y SSL en modo Require, y autorizó su IP en el firewall del servidor. La consulta `SELECT * FROM users;` permitió comprobar que los usuarios de cada rol y sus contraseñas cifradas estaban registrados.
 
**E. Lecciones aprendidas durante el despliegue**
 
- **CORS:** el navegador bloquea las peticiones desde Firebase si el origen no está autorizado en el backend. Se fijaron explícitamente los tres orígenes mediante variables de entorno y se verificó desde una ventana de incógnito para descartar copias en caché.
- **Dominio con sufijo:** las aplicaciones nuevas de Azure reciben un dominio con un sufijo aleatorio, por lo que debe copiarse el valor exacto de *Default domain* en lugar de deducirlo del nombre.
- **Nombres de variables:** Azure solo admite letras, números, puntos y guiones bajos; la sección anidada `TokenSettings:Secret` se escribe `TokenSettings__Secret`.
- **Orden de la carga inicial:** los datos de ejemplo solo se cargan en tablas vacías, por lo que la variable debe activarse en el primer arranque.
**F. Evidencias gráficas de despliegue**
 
<div align="center">
  <h5>Grupo de recursos astrobus-oficial-rg en Azure</h5>
  <img src="docs/assets/Cap5/sprint04/sprint4_azure_resource_group.png" alt="Grupo de recursos" width="80%">
</div>
<div align="center">
  <h5>Web App astrobus-oficial-api (Overview con Default domain)</h5>
  <img src="docs/assets/Cap5/sprint04/sprint4_azure_webapp.png" alt="Web App" width="80%">
</div>
<div align="center">
  <h5>Variables de entorno de la Web App (sin mostrar los valores secretos)</h5>
  <img src="docs/assets/Cap5/sprint04/sprint4_azure_env_vars.png" alt="Variables de entorno" width="80%">
</div>
<div align="center">
  <h5>Servidor MySQL astrobus-oficial-mysql y base de datos astrobus</h5>
  <img src="docs/assets/Cap5/sprint04/sprint4_azure_mysql.png" alt="Servidor MySQL" width="80%">
</div>
<div align="center">
  <h5>Despliegue exitoso con Azure CLI</h5>
  <img src="docs/assets/Cap5/sprint04/sprint4_azure_deploy_cli.png" alt="Despliegue con Azure CLI" width="80%">
</div>
<div align="center">
  <h5>Conexión «Azure AstroBus» y tabla users en MySQL Workbench</h5>
  <img src="docs/assets/Cap5/sprint04/sprint4_workbench_users.png" alt="MySQL Workbench" width="80%">
</div>
<div align="center">
  <h5>Frontend publicado en Firebase Hosting consumiendo el backend con autenticación</h5>
  <img src="docs/assets/Cap5/sprint04/sprint4_frontend_firebase.png" alt="Frontend en Firebase" width="80%">
</div>

##### 5.2.4.8. Team Collaboration Insights during Sprint

Durante el Sprint 4 se mantuvo la estrategia GitFlow definida para el proyecto. Cada aspecto del Sprint se desarrolló en una rama propia creada a partir de `develop`, y los cambios se integraron mediante Pull Requests que fueron revisados antes de incorporarse; luego, los cambios verificados de `develop` pasaron a `main`. Los commits siguieron la convención Conventional Commits (`feat`, `fix`, `docs`, `chore`), lo que facilita rastrear el propósito de cada cambio. A diferencia del Sprint 3, en el que cada integrante construyó un bounded context completo, la seguridad atravesó todos los contextos, por lo que fue necesario coordinar con más frecuencia: los cambios en los controladores de Fleet, Operations y Alerts debían alinearse con el modelo de roles definido en IAM.
 
| Integrante | Aporte principal en el Sprint 4 |
|---|---|
| Andy Pillaca (apillacag) | Acceso de la empresa, sesión, guardia de rutas por rol e interceptor en el frontend; redespliegue en Azure y Firebase; guía de despliegue |
| Boris Alvarado (borisalvaradomillanPE) | Configuración transversal de seguridad: secreto de firma, cifrado de contraseñas, primer administrador, usuarios de ejemplo y errores 401 y 403 localizados |
| Bryan Martinez (BryanMR1) | Permisos por rol en los controladores de Fleet y restricción de la gestión de usuarios al administrador |
| Alexander Justo (AlexanderJusto) | Permisos por rol en Operations y Alerts; pruebas de autorización por rol; documentación de seguridad en Scalar y en el informe |
| Ian Nawrocki (IanNaw) | Contexto IAM: emisión y validación de tokens JWT, middleware de autorización y token del conductor |
 
Las evidencias muestran que todos los integrantes participaron en el desarrollo, con commits distribuidos a lo largo del Sprint e integraciones frecuentes hacia `develop`. Entre las actividades colaborativas más relevantes destacan:
 
- Diseño conjunto del modelo de roles (administrador, operador y conductor) y de qué operaciones corresponde a cada uno.
- Implementación de la autenticación con tokens JWT y de la autorización por rol sobre los Web Services.
- Integración del acceso diferenciado de la empresa y del conductor en la aplicación web.
- Pruebas cruzadas entre frontend y backend con tokens de cada rol, y corrección de las incidencias detectadas.
- Redespliegue de la solución en Azure y elaboración de una guía paso a paso para que cualquier integrante pueda reproducir el despliegue.
- Actualización de la documentación de los servicios y del informe para la entrega final.
El backend del proyecto registra COMPLETAR commits durante el Sprint y el frontend COMPLETAR, repartidos entre los cinco integrantes.
 
Repositorio del backend: https://github.com/AstroBusTeam/AstroBusTeam-BackEnd
 
Repositorio del frontend: https://github.com/AstroBusTeam/AstroBusTeam-FrontEnd
 
<div align="center">

  <h5>Evidencia 1: Gráfico de contribuciones por integrante del equipo (backend)</h5>
  <img src="docs/assets/Cap5/sprint04/sprint4_contributors_backend.png" alt="Contribuciones backend" width="80%">

  <h5>Evidencia 2: Gráfico de contribuciones por integrante del equipo (frontend)</h5>
  <img src="docs/assets/Cap5/sprint04/sprint4_contributors_frontend.png" alt="Contribuciones frontend" width="80%">
 
  <h5>Evidencia 3: Resumen de actividad mediante GitHub Pulse</h5>
  <img src="docs/assets/Cap5/sprint04/sprint4_pulse_activity.png" alt="GitHub Pulse" width="80%">
 
  <h5>Evidencia 4: Pull Requests y merges del Sprint</h5>
  <img src="docs/assets/Cap5/sprint04/sprint4_pull_requests.png" alt="Pull Requests" width="80%">
 
  <h5>Evidencia 5: Organización de ramas bajo GitFlow</h5>
  <img src="docs/assets/Cap5/sprint04/sprint4_gitflow_branches.png" alt="Ramas GitFlow" width="80%">

</div>
<br>

### 5.3. Validation Interviews

La validación con usuarios es la etapa en la que se contrasta las hipótesis con la realidad. Hasta el Sprint 2, SecurityBus se había diseñado a partir de entrevistas de descubrimiento y del análisis de competidores; con el backend integrado, el producto puede probarse completo, por lo que corresponde verificar si resuelve el problema planteado y si puede utilizarse sin dificultad.
 
Para ello se llevan a cabo entrevistas de validación con representantes de los dos segmentos objetivo del proyecto (empresas de transporte y conductores) y se evalúa la interfaz según heurísticas de usabilidad. Esta sección documenta el diseño de las entrevistas, el registro de las sesiones y los resultados de la evaluación heurística.

#### 5.3.1. Diseño de Entrevistas

**Segmento 1: Empresas y organizaciones operadoras**
Este segmento evalúa el contexto operativo de la empresa, la comprensión de la propuesta de valor y la utilidad del centro de control, la gestión de flota y las alertas.

**Contexto y necesidades**

1. ¿Cuál es su cargo y qué responsabilidades tiene en la supervisión de las
unidades de su empresa?
Evalúa: Perfil del participante y su relación con la operación de las unidades.
2. ¿Cuántas unidades y rutas opera actualmente su empresa en Lima
Metropolitana?
Evalúa: Cumplimiento del criterio de inclusión del segmento (5 o más unidades) y
tamaño de la operación.
3. ¿Cómo se entera hoy su empresa cuando ocurre un incidente o una situación de
riesgo en una de sus unidades?
Evalúa: Necesidad de recibir información de incidentes en tiempo real.
4. En la última emergencia que enfrentó una de sus unidades, ¿cuánto tiempo
pasó entre el incidente y la respuesta de la empresa, y qué dificultades hubo?
Evalúa: Necesidad de reducir el tiempo de respuesta ante emergencias.
5. ¿Qué herramientas utiliza actualmente (llamadas, mensajería, GPS u otras)
para supervisar los recorridos y comunicarse con sus conductores?
Evalúa: Alternativas actuales y necesidad de supervisar unidades y mejorar la
coordinación con los conductores.

**Landing Page**

6. Después de ver el Landing Page de SecurityBus, ¿qué entiende que ofrece la
solución?
Evalúa: Claridad del mensaje y de la propuesta de valor (H2).
7. ¿Qué elemento o frase de la página le generó más interés o confianza, y cuál le
generó dudas, por ejemplo las cifras del inicio o las estadísticas?
Evalúa: Identificación de los elementos más valiosos y de los puntos de
desconfianza (H4, H8).
8. ¿Le quedó claro cuál es el siguiente paso para solicitar acceso o conocer más
sobre SecurityBus?
Evalúa: Efectividad del llamado a la acción y de la navegación (H6, H7).
9. ¿Qué información adicional necesitaría ver en la página antes de considerar
probar o contratar la solución?
Evalúa: Información faltante para la decisión de adopción.

**Aplicación: user flows**

10. Al ingresar al panel, ¿qué esperaba ver sobre el estado de sus unidades y qué
encontró?
Evalúa: UF-06 · Visibilidad del estado del sistema y lenguaje comprensible (H1,
H2).
11. En el centro de control, ¿qué tan fácil le resulta identificar dónde está cada
unidad y cuáles requieren atención? ¿Por qué?
Evalúa: UF-06 · Claridad del monitoreo de la flota en vivo (H1, H6).
12. Para registrar un nuevo conductor y un nuevo vehículo, ¿le quedó claro qué
datos debe ingresar y qué significa cada campo o mensaje?
Evalúa: UF-07 · Claridad de los formularios, prevención y recuperación de errores
(H4, H5, H9).
13. Al asignar un conductor a un vehículo, ¿cómo supo que la asignación se
realizó correctamente?
Evalúa: UF-08 · Retroalimentación del sistema y control del usuario (H1, H3).
14. Si uno de sus conductores presionara la señal de pánico, ¿dónde y cómo se
daría cuenta en la aplicación y qué haría primero?
Evalúa: UF-09 · Necesidad de reportar incidentes rápidamente y visibilidad de las
alertas (H1).
15. En el detalle de una alerta no confirmada, ¿la información de ubicación,
referencia y estado es suficiente para decidir cómo actuar? ¿Qué le faltaría?
Evalúa: UF-09 · Suficiencia de la información para reducir el tiempo de respuesta
(H6, H8).
16. Al revisar los destinatarios activos y el simulacro de envío, ¿confiaría en este
mecanismo para que los responsables reciban los avisos? ¿Por qué?
Evalúa: UF-10 · Confianza en la red de notificaciones y claridad de la ayuda (H1,
H10).
17. ¿Qué datos del historial de turnos y de la sección de impacto en números le
servirían para tomar decisiones y cuáles no comprende?
Evalúa: UF-11 · Utilidad y comprensión de las métricas (H2, H8).
Cierre
18. ¿Estaría dispuesto a pagar por un plan de SecurityBus? ¿Cuál de los planes
(Básico, Profesional o Empresarial) elegiría para su empresa y por qué?
Evalúa: Disposición de pago, claridad de los planes y ajuste a la cantidad de
unidades de la empresa.
19. ¿Qué cambiaría, quitaría o agregaría para poder integrarla a su operación
diaria?
Evalúa: Prioridades de mejora desde la perspectiva de la empresa operadora.
20. ¿Usaría SecurityBus en su flota si estuviera disponible hoy? ¿Por qué?
Evalúa: Intención de uso y percepción general de valor de la solución, incluido su
efecto esperado en el tiempo de respuesta y en la percepción de seguridad del
servicio.

**Segmento 2: Conductores de transporte público**
Este segmento evalúa la sencillez del flujo del conductor y la confianza que le genera el botón de pánico durante una situación de riesgo.

**Contexto y necesidades**

1. ¿Cuánto tiempo llevas trabajando como conductor y en qué rutas y horarios
trabajas, incluidos los turnos de madrugada o noche?
Evalúa: Perfil del participante y cumplimiento de los criterios de inclusión.
2. ¿Qué situaciones de inseguridad o extorsión has vivido o visto durante tus
recorridos?
Evalúa: Validación del problema central que SecurityBus busca resolver.
3. Cuando ocurrió una de esas situaciones, ¿cómo intentaste avisar a tu empresa
o pedir ayuda? ¿Qué funcionó y qué no?
Evalúa: Necesidad de un mecanismo de alerta y de comunicación con la empresa.
4. ¿Qué dispositivos usas mientras conduces (celular, radio, GPS) y qué tan
cómodo te resulta usarlos en ruta?
Evalúa: Contexto y restricciones de uso de la aplicación durante la conducción.
5. ¿Qué cosas te harían sentir más seguro durante tus recorridos?
Evalúa: Necesidad de incrementar la percepción de seguridad.

**Landing Page**

6. Después de ver el Landing Page, ¿qué entiendes que es SecurityBus y para qué
te serviría?
Evalúa: Claridad del mensaje y de la propuesta de valor (H2).
7. ¿Qué de lo que ves en la página te da confianza o desconfianza, por ejemplo
sobre el uso de tu ubicación o de tus datos?
Evalúa: Confianza y percepción de privacidad.
8. ¿Te quedó claro cuál es el siguiente paso para ingresar a la aplicación como
conductor?
Evalúa: Efectividad del llamado a la acción y claridad del acceso a la aplicación
(H6, H7).

**Aplicación: user flows**

9. Al ingresar con tu código de empleado, ¿te quedó claro qué dato debes escribir
y qué pasa después?
Evalúa: UF-01 · Claridad del acceso y de los mensajes de error (H1, H9).
10. Para iniciar tu servicio, ¿te quedó claro cómo elegir la ruta que vas a operar?
Evalúa: UF-02 · Lenguaje comprensible y consistencia de la interfaz (H2, H4, H6).
11. ¿Cómo te das cuenta de que la aplicación está enviando tu ubicación a la
central y eso te genera tranquilidad o preocupación? ¿Por qué?
Evalúa: UF-02 · Visibilidad del estado del sistema y confianza (H1).
12. Si estuvieras en una situación de peligro, ¿qué tan fácil sería encontrar y
presionar el botón de señal de pánico?
Evalúa: UF-03 · Necesidad de contar con una alerta, rapidez y eficiencia de uso
(H7).
13. Después de enviar la alerta, ¿cómo sabrías que se envió y qué esperarías que
ocurra a continuación?
Evalúa: UF-03 · Retroalimentación al usuario y claridad de los siguientes pasos
(H1, H10).
14. Si presionaras el botón de pánico por error, ¿qué esperarías que pase y cómo
debería poder cancelarse?
Evalúa: UF-03 · Prevención de errores y control del usuario (H3, H5).
15. En el mapa de operaciones, ¿qué información te sirve para responder ante un
incidente y cuál te sobra o te falta?
Evalúa: UF-04 · Utilidad de la información y diseño minimalista (H6, H8).
16. Mientras manejas, ¿la velocidad actual y el límite indicado te ayudan o te
distraen? ¿Por qué?
Evalúa: UF-02 · Carga visual y seguridad durante la conducción (H8).
17. Al finalizar tu servicio, ¿te quedaron claros los pasos y los mensajes del
protocolo de cierre?
Evalúa: UF-05 · Visibilidad del estado, control y consistencia (H1, H3, H4).
Cierre
18. ¿Qué tan fácil te sería leer y usar la aplicación de noche o con poca luz,
pensando en el tamaño de las letras, los colores y los botones?
Evalúa: Legibilidad y accesibilidad en el contexto real de uso (H8).
19. ¿Usarías SecurityBus durante tus recorridos si estuviera disponible hoy? ¿Por
qué?
Evalúa: Intención de uso y percepción general de valor y de seguridad que aporta
la solución.
20. ¿Qué preocupaciones tienes sobre usar esta aplicación, por ejemplo por tu
privacidad o por cómo la empresa usaría la información?
Evalúa: Barreras de adopción y confianza.

#### 5.3.2. Registro de Entrevistas

**Segmento 1: Empresas y organizaciones operadoras**

**Entrevista 1: Empresas y organizaciones operadoras**

- Nombre: Kiara Alcantara
- Edad: 27
- Residencia: Lima Metropolitana
- Ocupación: Administrador de operaciones de una empresa de transporte
- Experiencia: 5 años en supervisión de operaciones
- Fecha: 10/11/26
- Inicio: 0:02
- Duración: 8:19

**Link:** <br> 
[https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241b676_upc_edu_pe/IQBZw6dHrB32S7PLACsHUi4MAcKLLLJnrr5v8J-XwGl7F1Y?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=vPKXoG](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241b676_upc_edu_pe/IQBZw6dHrB32S7PLACsHUi4MAcKLLLJnrr5v8J-XwGl7F1Y?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=vPKXoG)

**Resumen:** <br>
Durante la entrevista, el participante indicó que desempeña funciones relacionadas con la administración y supervisión de las operaciones de una empresa de transporte público que cuenta actualmente con 12 unidades distribuidas en 4 rutas dentro de Lima Metropolitana. Comentó que la empresa suele enterarse de los incidentes mediante llamadas telefónicas y mensajes de WhatsApp enviados por los conductores. Sin embargo, señaló que durante una emergencia pueden presentarse demoras de aproximadamente 15 minutos debido a la falta de información precisa sobre la ubicación de las unidades. Actualmente utilizan herramientas como llamadas, mensajería y GPS para supervisar los recorridos, pero consideran que sería conveniente contar con una plataforma que centralice esta información.

Respecto a la landing page de SecurityBus, comprendió que la solución permite monitorear las unidades, supervisar los recorridos y recibir alertas ante situaciones de emergencia. Mostró especial interés en el seguimiento en tiempo real y el botón de pánico, aunque manifestó algunas dudas sobre las estadísticas presentadas y solicitó mayor información sobre los precios, características de los planes y seguridad de los datos. En cuanto a la aplicación, consideró que el panel permite visualizar el estado de las unidades y que el centro de control facilita la identificación de vehículos que requieren atención. También comprendió los procesos de registro de conductores, vehículos y asignación de unidades.

Entre las principales oportunidades de mejora, recomendó incorporar información más detallada en las alertas, como la hora exacta del incidente y los datos de contacto del conductor. Asimismo, consideró importante garantizar que las notificaciones lleguen correctamente a todos los responsables registrados. Respecto al historial de turnos y las métricas, destacó su utilidad para evaluar el desempeño de las operaciones, aunque sugirió mejorar la explicación de algunos indicadores. Finalmente, manifestó su disposición para contratar SecurityBus, mostrando preferencia por el plan Profesional debido al equilibrio entre funcionalidades y costos. También propuso incorporar reportes automáticos, notificaciones personalizadas y opciones para exportar información, ya que considera que la plataforma facilitaría la supervisión de su flota y mejoraría la respuesta ante emergencias.

**Evidencia:** <br>
![Entrevista 1](docs/assets/Cap5/sprint03/interviews/validacionkiara.png)

**Entrevista 2: Empresas y organizaciones operadoras**

- Nombre: Luisana Falla
- Edad: 30
- Residencia: Surco
- Ocupación: Dueño de una empresa de transporte público
- Experiencia: 10 años dueño de empresa
- Fecha: 12/11/26
- Inicio: 0:00
- Duración: 3:03

**Link:** <br> 
[https://upcedupe-my.sharepoint.com/:v:/g/personal/u202418823_upc_edu_pe/IQCDI1WlTJuUTq_Mo8X43es9AYwRfayQ-WNW0mrSjkBWj5U?e=XSGcIx](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202418823_upc_edu_pe/IQCDI1WlTJuUTq_Mo8X43es9AYwRfayQ-WNW0mrSjkBWj5U?e=XSGcIx)

**Resumen:** <br>
Durante la entrevista, el participante manifestó que es dueño de una empresa de transporte público y que actualmente cuenta con GPS en casi todas sus unidades; sin embargo, indicó que esta herramienta solo le permite conocer la ubicación de los vehículos, por lo que, cuando una unidad se detiene, no puede distinguir si se trata de tráfico, una avería o un asalto. En esos casos debe llamar al conductor, quien muchas veces no contesta por encontrarse manejando, lo que evidencia la necesidad de conocer en tiempo real lo que ocurre durante los recorridos.

Respecto a la aplicación, consideró que el centro de control le permitiría visualizar el estado de cada unidad y las alertas activas, aunque advirtió que la interfaz debe mantenerse simple, ya que el personal de su central no está familiarizado con la tecnología. Valoró especialmente el botón de pánico, debido a que, por la extorsión y el cobro de cupos, sus conductores no pueden avisar a la empresa hasta que los delincuentes se retiran; destacó que el envío silencioso de la alerta es su característica más importante. En cuanto al detalle de la alerta, consideró que la ubicación, la placa y los datos del conductor son la información principal para actuar.

Entre las principales oportunidades de mejora, recomendó incorporar la dirección del incidente en texto, para facilitar la comunicación con la policía, e indicar el tipo de emergencia (asalto o accidente), para saber a quién llamar primero. También manifestó su preocupación por las falsas alarmas y por la forma de cancelar una alerta activada por error. Señaló que su decisión de implementar la plataforma dependería del precio por unidad, de que no sea necesario instalar equipos costosos en cada vehículo —idealmente que funcione con el celular del conductor— y de una capacitación rápida, dado que muchos conductores son mayores y no se adaptan fácilmente a las aplicaciones. Finalmente, consideró que SecurityBus le brindaría tranquilidad al enterarse de inmediato de cualquier incidente, ayudaría a reducir la rotación de conductores causada por el miedo a ciertas rutas y le permitiría utilizar el historial de alertas para reforzar la seguridad en las rutas y horarios más críticos.

**Evidencia:** <br>
![Entrevista 2](docs/assets/Cap5/sprint03/interviews/validacionian.png)

**Entrevista 3: Empresas y organizaciones operadoras**

- Nombre: Janet Ramos
- Edad: 52
- Residencia: Villa el salvador
- Ocupación: Gestor de flotas de vehiculos
- Experiencia: 3 años como gestor
- Fecha: 10/11/26
- Inicio: 0:02
- Duración: 7:19

**Link:** <br> 
[https://upcedupe-my.sharepoint.com/:v:/g/personal/u202418823_upc_edu_pe/IQBGnejGYUzOSK_z5d7F2aTGARuQDp7JrUQD93eyCDR99xk?e=HE750q](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202418823_upc_edu_pe/IQBGnejGYUzOSK_z5d7F2aTGARuQDp7JrUQD93eyCDR99xk?e=HE750q)

**Resumen:** <br>

Durante la entrevista, el participante manifestó que se desempeña como responsable de la gestión de flotas de vehículos, teniendo bajo su supervisión 10 unidades distribuidas en 3 rutas de Lima Metropolitana. Explicó que actualmente la comunicación con los conductores se realiza principalmente mediante llamadas telefónicas y WhatsApp, especialmente cuando ocurre algún accidente o situación de emergencia. Señaló que, durante el último incidente registrado, transcurrieron aproximadamente entre 10 y 15 minutos desde que ocurrió el accidente hasta que la empresa recibió la comunicación, evidenciando la importancia de contar con mecanismos que permitan reducir los tiempos de respuesta y mejorar la coordinación ante situaciones de riesgo.

Respecto a la landing page de SecurityBus, comprendió que la plataforma ofrece una solución orientada a la gestión y supervisión del transporte. Mostró especial interés en la sección de estadísticas, debido a que permite recopilar y visualizar información obtenida durante los recorridos. Consideró que la información presentada es clara y que el proceso para seleccionar un plan y solicitar acceso resulta comprensible. Sin embargo, sugirió incorporar un video demostrativo que permita conocer mejor el funcionamiento de la aplicación antes de contratar el servicio. En cuanto al panel de gestión, destacó que encontró las funcionalidades que esperaba, especialmente la visualización de las unidades y la identificación de los conductores responsables. Asimismo, consideró sencillo reconocer las unidades que requieren atención mediante las señales del centro de control. También manifestó que los formularios de registro de conductores y vehículos son claros, y que pudo comprobar correctamente las asignaciones realizadas.

En relación con la gestión de emergencias, identificó la sección de alertas como el espacio donde recibiría las notificaciones generadas por los conductores mediante el botón de pánico. Explicó que, ante una situación de riesgo, su primera acción sería revisar la causa del incidente para determinar una solución o comunicar lo sucedido a las autoridades correspondientes. Consideró que la información proporcionada sobre ubicación, referencias y estado de las alertas es suficiente para actuar de manera rápida y segura. Además, expresó confianza en el mecanismo de notificaciones y en el simulacro de envío a destinatarios activos, destacando su aparente seguridad y eficacia. Respecto al historial de turnos y la sección de impacto en números, señaló que los datos más relevantes para tomar decisiones serían la ubicación de las unidades y los eventos registrados durante sus recorridos, indicando que la mayoría de la información presentada resulta fácil de comprender.

Finalmente, el participante manifestó una valoración positiva de SecurityBus y señaló que no realizaría modificaciones importantes a la aplicación, debido a que considera que sus funcionalidades están bien planteadas. Expresó su disposición a contratar inicialmente el plan Profesional para evaluar su funcionamiento dentro de la empresa y, dependiendo de los resultados obtenidos, considerar posteriormente una ampliación al plan Empresarial. Asimismo, confirmó que utilizaría SecurityBus si estuviera disponible actualmente, destacando la organización de sus funcionalidades y la percepción de profesionalismo que transmite la plataforma. Su principal motivación sería contar con una herramienta que facilite la supervisión de las unidades, centralice la información operativa y permita gestionar las emergencias de manera más eficiente.

**Evidencia:** <br>
![Entrevista 2](docs/assets/Cap5/sprint03/interviews/ER2.png)


**Segmento 2: Conductores de transporte público**

**Entrevista 1: Conductor de transporte público**

- Nombre: Diego Ruiz
- Edad: 25
- Residencia: SJL
- Ocupación: Conductor de transporte público
- Experiencia: 5 años como conductor
- Fecha: 10/11/26
- Inicio: 0:00
- Duración: 9:26

**Link:** <br> 
[https://upcedupe-my.sharepoint.com/:v:/g/personal/u202418823_upc_edu_pe/IQBgJA3ovdu1T5DeOfHjErP-AecmnN3ZitwgjoBoHZFRusg?e=CZxiWO&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202418823_upc_edu_pe/IQBgJA3ovdu1T5DeOfHjErP-AecmnN3ZitwgjoBoHZFRusg?e=CZxiWO&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

**Resumen:** <br>
Durante la entrevista, el participante manifestó que ha experimentado situaciones de inseguridad durante sus recorridos, incluyendo dos asaltos y amenazas relacionadas con el cobro de cupos. Destacó que una de sus principales dificultades es solicitar ayuda durante un incidente, debido a que utilizar la radio o realizar llamadas puede resultar complicado y ponerlo en una situación de mayor riesgo. Por ello, valoró especialmente la implementación de un botón de pánico que permita enviar alertas de manera rápida y discreta, compartiendo su ubicación en tiempo real con la central.

Respecto a la landing page de SecurityBus, comprendió correctamente que la plataforma busca proteger a los conductores y las unidades mediante alertas de emergencia y seguimiento de ubicación. Mostró interés en la propuesta, aunque manifestó preocupación por la privacidad de sus datos y la posibilidad de que la empresa utilice el seguimiento GPS para vigilarlo durante toda su jornada laboral. En cuanto a la aplicación, logró identificar las principales funcionalidades, iniciar el servicio y reconocer el estado de conexión del GPS. Sin embargo, tuvo algunas dudas respecto al recuadro del código QR y solicitó una confirmación más explícita de que la central está visualizando su ubicación.

Entre las principales oportunidades de mejora, recomendó aumentar el tamaño del botón de pánico para facilitar su utilización en situaciones de emergencia, ampliar el tiempo disponible para cancelar una alerta de 5 a 10 segundos e incorporar notificaciones sonoras para los avisos de exceso de velocidad. También sugirió mostrar las unidades cercanas en el mapa de operaciones para facilitar la asistencia entre conductores. Asimismo, consideró que las letras pequeñas dificultan la lectura y que los botones deberían ser más grandes, especialmente durante los recorridos nocturnos. Finalmente, confirmó que utilizaría SecurityBus si su empresa lo implementara, destacando que su principal motivación sería contar con un mecanismo rápido y discreto para solicitar ayuda ante situaciones de peligro.

**Evidencia:** <br>
![Entrevista 1](docs/assets/Cap5/sprint03/interviews/interview1.png)

---

**Entrevista 2: Conductor de transporte público**

- Nombre: Renzo Balderon
- Edad: 26
- Residencia: Callao
- Ocupación: Conductor de transporte público
- Experiencia: 2 años como conductor
- Fecha: 10/11/26
- Inicio: 0:00
- Duración: 10:16

**Link:** <br> 
[https://upcedupe-my.sharepoint.com/:v:/g/personal/u20191c054_upc_edu_pe/IQCj6j-ubQbzT7XjdWLrK-OmARu7lMfFPhWIE_DQIsSvxYA?e=AtvhLA&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20191c054_upc_edu_pe/IQCj6j-ubQbzT7XjdWLrK-OmARu7lMfFPhWIE_DQIsSvxYA?e=AtvhLA&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

**Resumen:** <br>
Durante la entrevista, el conductor con aproximadamente dos años de experiencia que trabaja en turnos de 6:00 a 11:00 a. m. y de 3:00 a 7:00 p. m., manifestó que él y otros compañeros de la empresa han enfrentado amenazas durante sus recorridos, principalmente en los tramos previos a llegar a la zona de destino en San Martín. Explicó que actualmente se comunican mediante un grupo de mensajería entre conductores, cobradores y gerentes, pero que este medio no funciona de forma eficaz, ya que la respuesta de la empresa no es inmediata y es necesario insistir para obtener atención. Mencionó que los buses cuentan con cámaras orientadas al ingreso y salida de pasajeros, por lo que valoró la existencia de un botón de alerta que permita pedir ayuda sin tener que comunicarse ni llamar desde un celular.

Respecto a la landing page de SecurityBus, comprendió que la plataforma sirve para registrar pasajeros y movimientos, y para avisar ante emergencias, incluyendo situaciones como puertas que no están completamente cerradas. La consideró útil y necesaria, sobre todo en horas pico, cuando la alta demanda de pasajeros dificulta estar pendiente de todo. Mostró confianza en el monitoreo desde la central y sugirió que el sistema también permita visualizar lo que ocurre dentro del bus. En cuanto a la aplicación, indicó que el ingreso con código, el registro de datos, el inicio de sesión y la selección de la ruta le resultaron claros y sencillos. Saber que la app envía su ubicación a la central le generó tranquilidad. También consideró que el indicador de velocidad es necesario, porque en ciertas zonas existen límites y excederlos termina perjudicando a los conductores.

Entre las principales oportunidades de mejora, esperaba recibir una notificación que confirme el envío de la alerta, ya sea en la aplicación o hacia un número o contacto registrado, y una atención rápida, con presencia de la policía o personal de auxilio. Ante una activación accidental del botón de pánico, propuso un sistema que pregunte si el conductor se encuentra bien, de modo que, si no responde, se interprete como una emergencia real y, si responde, la alerta se cancele de forma automática. Sobre el mapa de operaciones, consideró que falta información sobre incidentes con otros vehículos y el estado del tráfico en hora pico. Para el uso nocturno, recomendó revisar el contraste y el tamaño de los elementos, con tonos más claros durante la noche. Finalmente, confirmó que utilizaría SecurityBus, ya que, además de monitorear a los pasajeros, permite identificar a los conductores y anunciar inconvenientes que puedan ocurrir en la ruta.

**Evidencia:** <br>
![Entrevista 2](docs/assets/Cap5/sprint03/interviews/interview2.png)

**Entrevista 3: Conductor de transporte público**

- Nombre: Kevin Perales
- Edad: 23
- Residencia: Lima Metropolitana
- Ocupación: Conductor de transporte público
- Experiencia: 5 años como conductor
- Fecha: 10/11/26 
- Inicio: 0:00
- Duración: 7:26

**Link:** <br> 
[https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241b676_upc_edu_pe/IQC6dKFbFhO4SquibxScvd-mAfnunYmKTgrJkdy3XBoyKk0?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=DH2Mo3](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241b676_upc_edu_pe/IQC6dKFbFhO4SquibxScvd-mAfnunYmKTgrJkdy3XBoyKk0?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=DH2Mo3)

**Resumen:** <br>
Durante la entrevista, el participante manifestó que cuenta con cinco años de experiencia trabajando como conductor de transporte público, realizando recorridos urbanos en diferentes horarios, incluyendo turnos nocturnos. Comentó que ha presenciado situaciones de inseguridad, como robos, amenazas y extorsiones hacia conductores. Asimismo, señaló que cuando ocurre una emergencia intenta comunicarse con la empresa mediante llamadas telefónicas, aunque no siempre obtiene una respuesta inmediata. Por ello, consideró importante contar con un mecanismo de comunicación directa y un botón de emergencia que permita solicitar ayuda rápidamente.

Respecto a la landing page de SecurityBus, comprendió que la plataforma busca mejorar la seguridad de los conductores mediante el seguimiento de ubicación y el envío de alertas ante situaciones de peligro. Mostró interés en estas funcionalidades, aunque manifestó cierta preocupación por la privacidad de sus datos personales y el uso que la empresa podría darle a su ubicación. En cuanto a la aplicación, logró comprender el acceso mediante el código de empleado, la selección de rutas y el funcionamiento del seguimiento de ubicación durante el servicio.

Entre las principales oportunidades de mejora, destacó la importancia de mantener el botón de pánico visible y fácil de presionar durante una emergencia. También recomendó incorporar una confirmación después del envío de una alerta y una opción para cancelar los avisos enviados accidentalmente. Consideró que el mapa de operaciones resulta útil para visualizar la ubicación del vehículo y las alertas, mientras que la información de velocidad debe presentarse de manera sencilla para evitar distracciones. Finalmente, manifestó que utilizaría SecurityBus durante sus recorridos, siempre que la aplicación garantice la privacidad de su información y permita solicitar asistencia de manera rápida y confiable.

**Evidencia:** <br>
![Entrevista 3](docs/assets/Cap5/sprint03/interviews/validacionkevin.png)

#### 5.3.3. Evaluaciones según heurísticas

##### UX Heuristics & Principles Evaluation

*Usability – Inclusive Design – Information Architecture*

**CARRERA:** Ingeniería de Software

**CURSO:** Aplicaciones Web

**SECCIÓN:** 8074

**PROFESORES:** Todos

**AUDITOR:** AstroBus

**CLIENTE(S):** Alvarado Millan, Boris / Justo Yauricasa, Alexander Paolo / Martinez Ramos, Bryan Felix / Pillaca Gonzales, Andy Saúl / Nawrocki Loureiro, Ian Andre

###### SITE o APP A EVALUAR

- SecurityBus

###### TAREAS A EVALUAR

El alcance de esta evaluación incluye la revisión de la usabilidad de las siguientes tareas:

1. Verificación del conductor con código de empleado

2. Inicio de un servicio (turno)

3. Envío de una alerta con el botón de pánico

4. Cancelación de una alerta enviada

5. Consulta del mapa y de la velocidad durante el servicio

6. Finalización de un servicio

7. Registro y edición de un conductor

8. Confirmación, reenvío y eliminación de alertas en el registro de alertas

9. Consulta del historial de turnos

No están incluidas en esta versión de la evaluación las siguientes tareas:

1. Asignación automática de unidades

2. Configuración de canales de notificación avanzados

3. Exportación de reportes

4. Gestión de rutas

###### ESCALA DE SEVERIDAD

Los errores serán puntuados tomando en cuenta la siguiente escala de severidad

| Nivel | Descripción |
|---|---|
| 1 | Problema superficial: puede ser fácilmente superador por el usuario ó ocurre con muy poco frecuencia. No necesita ser arreglado a no ser que exista disponibilidad de tiempo. |
| 2 | Problema menor: puede ocurrir un poco más frecuentemente o es un poco más difícil de superar para el usuario. Se le debería asignar una prioridad baja resolverlo de cara al siguiente reléase |
| 3 | Problema mayor: ocurre frecuentemente o los usuarios no son capaces de resolverlos. Es importante que sean corregidos y se les debe asignar una prioridad alta. |
| 4 | Problema muy grave: un error de gran impacto que impide al usuario continuar con el uso de la herramienta. Es imperativo que sea corregido antes del lanzamiento. |

###### TABLA RESUMEN

| # | Problema | Escala de severidad | Heurística/Principio violada(o) |
|---|---|---|---|
| 1 | El botón de pánico es pequeño y está en la barra superior, junto a otros elementos | 4 | Usabilidad: Eficiencia y flexibilidad de uso |
| 2 | Solo hay 5 segundos para cancelar una alerta y el envío no pide confirmación | 3 | Usabilidad: Libertad y control del usuario / Prevención de errores |
| 3 | Las alertas de exceso de velocidad son solo visuales, sin aviso sonoro | 3 | Usabilidad: Visibilidad del estado del sistema |
| 4 | El menú de administración se muestra completo al conductor, sin diferenciar roles | 3 | Information Architecture: Is it usable? / Diseño minimalista |
| 5 | Cancelar una alerta la elimina y se pierde su registro | 2 | Usabilidad: Prevención de errores |
| 6 | El recuadro del código QR parece interactivo pero no realiza ninguna acción | 2 | Usabilidad: Visibilidad del estado del sistema / Consistencia |
| 7 | Hay textos fijos en español que no cambian con el selector de idioma | 2 | Usabilidad: Consistencia y estándares |
| 8 | Los formularios solo validan con el atributo nativo `required`, sin mensajes por campo | 2 | Usabilidad: Ayuda a reconocer y corregir errores |
| 9 | Las acciones del registro de alertas son botones de solo ícono que dependen de un tooltip | 1 | Usabilidad: Reconocer antes que recordar |

###### DESCRIPCIÓN DE PROBLEMAS

**PROBLEMA #1: El botón de pánico es pequeño y está en la barra superior**

**Severidad:** 4

**Heurística violada:** Usabilidad – Eficiencia y flexibilidad de uso

**Problema:** el botón de pánico es la función más crítica del producto, pero se muestra con tamaño `small` dentro de la barra superior, junto al selector de idioma, el nombre del conductor y el estado. En una emergencia el conductor debe activarlo con rapidez y sin precisión, y un botón pequeño dificulta acertar, sobre todo con el bus en movimiento.

![Captura del problema #1](docs/assets/Cap5/sprint03/Heuristics/image1.png)

**Recomendación:** aumentar el tamaño del botón, darle un color y una posición fija y destacada, separada del resto de controles, y mantenerlo visible en todas las pantallas.

**PROBLEMA #2: Solo hay 5 segundos para cancelar y el envío no pide confirmación**

**Severidad:** 3

**Heurística violada:** Usabilidad – Libertad y control del usuario / Prevención de errores

**Problema:** al pulsar el botón, la alerta se envía de inmediato y el conductor dispone de solo 5 segundos para cancelarla (`CANCEL_SECONDS = 5`). Pasado ese tiempo el botón de cancelar queda deshabilitado con el texto «no se puede cancelar». Si el conductor activa la alerta por accidente, o tarda en reaccionar, ya no puede deshacerla y la central recibe una falsa alarma.

![Captura del problema #2](docs/assets/Cap5/sprint03/Heuristics/image2.png)

**Recomendación:** ampliar el tiempo de cancelación (por ejemplo, a 10 segundos) o permitir que la central cierre la alerta como falsa alarma. También se puede evaluar un gesto de activación más deliberado, como mantener pulsado el botón, sin retrasar el envío en una emergencia real.

**PROBLEMA #3: Las alertas de exceso de velocidad son solo visuales**

**Severidad:** 3

**Heurística violada:** Usabilidad – Visibilidad del estado del sistema

**Problema:** en el mapa del servicio, el exceso de velocidad solo se indica cambiando el color del valor (`sb-danger`) cuando se supera el límite de 60 km/h. El código no incluye ningún aviso sonoro. Un conductor que mira la vía no verá un cambio de color en la pantalla.

![Captura del problema #3](docs/assets/Cap5/sprint03/Heuristics/image3.png)

**Recomendación:** añadir una notificación sonora al superar el umbral de advertencia y al exceder el límite, además del cambio de color, con la opción de silenciarla durante un tiempo corto.

**PROBLEMA #4: El menú de administración se muestra completo al conductor**

**Severidad:** 3

**Heurística violada:** Information Architecture – Is it usable? / Diseño minimalista

**Problema:** el menú lateral muestra siete opciones de administración (centro de control, conductores, vehículos, asignaciones, notificaciones, historial e impacto) a cualquier usuario con sesión. El guardián de rutas solo comprueba que exista una sesión activa, no el rol. Un conductor en servicio ve y puede abrir pantallas de gestión que no le corresponden, lo que distrae y permite modificar datos.

![Captura del problema #4](docs/assets/Cap5/sprint03/Heuristics/image4.png)

**Recomendación:** separar la vista del conductor (dashboard, mapa, botón de pánico) de la del administrador, y mostrar el menú de administración solo al rol correspondiente, con la restricción también en las rutas.

**PROBLEMA #5: Cancelar una alerta la elimina**

**Severidad:** 2

**Heurística violada:** Usabilidad – Prevención de errores

**Problema:** al cancelar durante la cuenta regresiva, la aplicación ejecuta `deleteAlert`, por lo que la alerta desaparece del registro. La central pierde la trazabilidad de que hubo una activación y de que fue cancelada.

![Captura del problema #5](docs/assets/Cap5/sprint03/Heuristics/image5.png)

![Captura del problema #5](docs/assets/Cap5/sprint03/Heuristics/image6.png)

![Captura del problema #5](docs/assets/Cap5/sprint03/Heuristics/image5.png)

**Recomendación:** marcar la alerta con un estado «cancelada por el conductor» en lugar de eliminarla.

**PROBLEMA #6: El recuadro del código QR parece interactivo**

**Severidad:** 2

**Heurística violada:** Usabilidad – Visibilidad del estado del sistema / Consistencia

**Problema:** la pantalla de verificación muestra un recuadro con el ícono de un QR y el texto «código requerido», pero es solo decorativo; el acceso se hace escribiendo el código de empleado. El usuario puede intentar tocarlo o escanear algo sin resultado.

![Captura del problema #6](docs/assets/Cap5/sprint03/Heuristics/image7.png)

**Recomendación:** quitar el recuadro, o convertirlo en una función real de escaneo, o aclarar con un texto que el código se escribe en el campo inferior.

**PROBLEMA #7: Hay textos fijos en español que no cambian con el selector de idioma**

**Severidad:** 2

**Heurística violada:** Usabilidad – Consistencia y estándares

**Problema:** la aplicación ofrece un selector de idioma y traduce la mayoría de sus pantallas, pero algunas vistas tienen textos escritos directamente en español. En el detalle de la alerta aparecen «CONFIRMAR ALERTA», «REENVIAR», «CERRAR VISTA» y los pasos «Alerta enviada», «Alerta recibida» y «Confirmada». En el registro de alertas ocurre lo mismo con el diálogo de eliminación («Eliminar», «Cancelar») y con los tooltips («Reenviar», «Confirmar», «Ver detalle»). Al cambiar a inglés, estas pantallas quedan mezcladas en dos idiomas.

![Captura del problema #7](docs/assets/Cap5/sprint03/Heuristics/image8.png)

**Recomendación:** mover todos esos textos a los archivos de traducción (`vue-i18n`), como ya se hace en el resto de la aplicación, y revisar que no queden textos fijos en otras vistas, por ejemplo la descripción de la unidad en el mapa y el título de la página «no encontrada».

**PROBLEMA #8: Los formularios solo validan con el atributo nativo `required`**

**Severidad:** 2

**Heurística violada:** Usabilidad – Ayuda a reconocer y corregir errores

**Problema:** el formulario de registro de conductores marca los campos con `required` y no incluye ninguna otra validación visible. No hay mensajes junto a cada campo ni se resaltan los campos inválidos; en el mejor caso el usuario ve el mensaje genérico del navegador. Tampoco se comprueba el formato: el DNI solo se limita a 8 caracteres, sin verificar que sean números, y el código de empleado no se contrasta con el formato `SF-00000` que sugiere el texto de ejemplo. El usuario puede guardar datos incorrectos o no saber qué debe corregir.

![Captura del problema #8](docs/assets/Cap5/sprint03/Heuristics/image9.png)

**Recomendación:** validar cada campo y mostrar un mensaje claro debajo de él, marcando el campo en rojo (estado inválido de PrimeVue). Definir los formatos esperados (DNI de 8 dígitos, código `SF-00000`, licencia vigente) y mostrar junto al campo los errores que devuelva el backend (400 y 409).

**PROBLEMA #9: Las acciones del registro de alertas son botones de solo ícono**

**Severidad:** 1

**Heurística violada:** Usabilidad – Reconocer antes que recordar

**Problema:** en cada fila del registro de alertas, las acciones (reenviar, confirmar, ver detalle y eliminar) son botones redondos con un ícono y sin texto. Su significado depende de un tooltip que solo aparece al pasar el puntero, por lo que no se ve en pantallas táctiles. Además, los íconos de reenviar (actualizar) y confirmar (check) no son del todo evidentes, y las cuatro acciones están juntas, lo que facilita pulsar una por error. La eliminación sí pide confirmación, lo que reduce el riesgo.

![Captura del problema #9](docs/assets/Cap5/sprint03/Heuristics/image10.png)

**Recomendación:** añadir etiquetas visibles a las acciones principales (por ejemplo, «Ver detalle» y «Confirmar»), agrupar las secundarias en un menú con texto y separar visualmente la acción de eliminar.

### 5.4. Video About-the-Product

El video About-the-Product es el principal material de difusión del proyecto. Su propósito es presentar SecurityBus a una audiencia externa de forma breve y comprensible, sin necesidad de explicaciones adicionales, y mostrar tanto el problema que se atiende como la manera en que la solución lo resuelve.

En él se expone la propuesta de valor y el modelo de negocio, se describen las principales funcionalidades (verificación del conductor, botón de pánico, monitoreo de la flota y registro de alertas), se muestra la aplicación en funcionamiento y se incluyen testimonios de los segmentos objetivo, que evidencian la utilidad y la aceptación de la solución. El material se publicó en Microsoft Stream y en YouTube, y se integró en la Landing Page del proyecto para facilitar su acceso.

![Captura video about the product - onedrive](docs/assets/Cap5/sprint03/about-the-product.png)

- About the product, Microsoft Stream: [https://upcedupe-my.sharepoint.com/personal/u202418823_upc_edu_pe/_layouts/15/stream.aspx?id=%2Fpersonal%2Fu202418823%5Fupc%5Fedu%5Fpe%2FDocuments%2FSecurity%20Bus%2Fabout%20the%20product%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2E17c5282c%2D68d4%2D477a%2Dac44%2De475636d3577](https://upcedupe-my.sharepoint.com/personal/u202418823_upc_edu_pe/_layouts/15/stream.aspx?id=%2Fpersonal%2Fu202418823%5Fupc%5Fedu%5Fpe%2FDocuments%2FSecurity%20Bus%2Fabout%20the%20product%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2E17c5282c%2D68d4%2D477a%2Dac44%2De475636d3577) 

![Captura video about the product - youtube](docs/assets/Cap5/sprint03/about-the-product-youtube.png)

- About the product, YouTube: [https://www.youtube.com/watch?v=Nsoj39fO-LI](https://www.youtube.com/watch?v=Nsoj39fO-LI)

## Conclusiones

### Conclusiones y Recomendaciones

SecurityBus plantea una solución tecnológica orientada a mejorar la seguridad en el transporte público, considerando las necesidades tanto de las empresas de transporte como de los conductores durante la operación de las unidades.

La propuesta integra funcionalidades como la verificación del conductor mediante código QR, botón de pánico, conteo de pasajeros y monitoreo de las unidades, permitiendo abordar diferentes situaciones relacionadas con el control y la seguridad durante los recorridos.

El proyecto busca facilitar una respuesta más rápida ante situaciones de riesgo y proporcionar a las empresas información que les permita tener un mayor conocimiento de lo que ocurre durante la operación de sus unidades.

Asimismo, SecurityBus busca complementar las medidas tradicionales de seguridad mediante herramientas digitales que permitan mejorar la comunicación y supervisión entre conductores y empresas de transporte.

Primera versión funcional lograda. Con el Sprint 2 la propuesta pasó de la Landing Page a una Web Application que cubre el flujo del conductor (verificación, inicio y cierre de servicio, botón de pánico) y el de la empresa (centro de control, flota, alertas y notificaciones).

Funciones críticas ya demostrables. El botón de pánico envía la alerta con la ubicación de la unidad y ofrece 5 segundos para cancelarla. Esto responde a la recomendación de mantener las acciones de emergencia simples y rápidas.

Arquitectura modular. Organizar el frontend por bounded contexts (iam, operations, fleet y alerts), con capas de dominio, aplicación, infraestructura y presentación, facilita que el trabajo se reparta y que el sistema crezca.

Desacople mediante la Fake API. Consumir una API con la misma estructura de URL que tendrá el servicio real permitió desarrollar la interfaz sin esperar al backend y reducirá el trabajo de integración.

Trabajo colaborativo. GitFlow, Pull Requests y la matriz de líderes y colaboradores permitieron avanzar en paralelo en interfaz, datos de prueba y despliegue.

Despliegue continuo del producto. Ahora hay dos servicios publicados (aplicación en Firebase Hosting, API en Vercel) configurados con variables de entorno.

Experiencia de uso. La interfaz en español e inglés, el tema oscuro y el diseño responsive mantienen la identidad definida en las Style Guidelines.

Backend real con arquitectura modular. El Sprint 3 reemplazó la Fake API por Web Services en ASP.NET Core con cuatro bounded contexts, persistencia relacional con Entity Framework Core y once grupos de endpoints bajo /api/v1.

Documentación y localización. La API se documenta con OpenAPI y Scalar, y sus mensajes están disponibles en español e inglés, lo que facilita el consumo desde la Web Application.

La publicación del backend en Microsoft Azure con MySQL y del frontend en Firebase Hosting, con configuración por variables de entorno y sin secretos en el repositorio, dejó el producto accesible públicamente.

El uso de GitFlow, Pull Requests y Conventional Commits mantuvo un historial ordenado y trazable, y la documentación del código del frontend facilita su mantenimiento.

Las entrevistas y la evaluación heurística aportaron evidencia sobre la usabilidad del botón de pánico y del centro de control

Seguridad de extremo a extremo. El Sprint 4 incorporó autenticación con tokens JWT y autorización por rol (administrador, operador y conductor) en los Web Services. Ahora ninguna operación de la API responde sin un token válido, con excepción de la emisión de tokens y la verificación del conductor, y cada rol accede solo a las operaciones que le corresponden.

Acceso diferenciado por actor. El conductor ingresa con su código de empleado y recibe un token, mientras que la empresa ingresa con usuario y contraseña. Esta separación respeta la forma de trabajo de cada usuario: el conductor necesita un acceso rápido, y la central necesita un acceso con más garantías.

Defensa en dos capas. La aplicación web restringe la navegación según el rol, y el backend vuelve a verificar cada petición. Esto evita que la seguridad dependa solo de la interfaz, ya que ocultar una pantalla no impide invocar el servicio.

Despliegue reproducible y sin secretos en el repositorio. El secreto de firma de los tokens y las credenciales de la base de datos se configuran por variables de entorno, y la aplicación se niega a iniciar si falta el secreto. Además, se documentó el despliegue completo en Azure y Firebase, con las lecciones aprendidas sobre CORS y la configuración de variables, lo que permite que cualquier integrante lo repita.

Experiencia de sesión consistente. El interceptor de peticiones adjunta el token automáticamente y cierra la sesión cuando vence, lo que evita pantallas con datos que ya no se pueden consultar.

Trabajo colaborativo transversal. La seguridad atravesó todos los bounded contexts, y el equipo la integró mediante aspectos coordinados, GitFlow y Pull Requests, manteniendo el historial ordenado y trazable.

**Recomendaciones**

Se recomienda priorizar una experiencia de uso sencilla y rápida, especialmente en funcionalidades destinadas a situaciones de emergencia, evitando procesos complejos que puedan dificultar su utilización por parte del conductor.

Es importante continuar validando las necesidades de conductores y empresas de transporte, con el propósito de asegurar que las funcionalidades desarrolladas respondan a situaciones reales presentes durante los recorridos.

También se recomienda garantizar la confiabilidad de funciones críticas como el botón de pánico, la verificación mediante QR y el monitoreo, debido a que su correcto funcionamiento resulta fundamental dentro de la propuesta de seguridad de SecurityBus.

Finalmente, se recomienda desarrollar SecurityBus de manera progresiva, evaluando los resultados obtenidos con los usuarios y utilizando esta información para mejorar las funcionalidades y adaptar la plataforma a las necesidades del transporte público.

Comunicación en tiempo real. Las alertas y la posición de las unidades hoy se consultan de la Fake API. Para que la central reaccione a tiempo, se necesitaría un mecanismo como WebSockets o actualización periódica.

Reemplazar la Fake API por los Web Services reales y documentarlos con OpenAPI, ya que json-server no valida datos ni ofrece seguridad.

Comunicación en tiempo real. Las alertas y las posiciones se consultan por solicitud. Para que la central reaccione a tiempo se necesita un mecanismo como WebSockets o actualización periódica.

Gestión de la vigencia de las sesiones. Hoy el token dura 8 horas y, al vencer, el usuario debe ingresar de nuevo. Conviene evaluar un mecanismo de renovación para no interrumpir un turno en curso.

Protección contra intentos repetidos. Se recomienda limitar los intentos fallidos de inicio de sesión y registrar los accesos, para detectar el uso indebido de credenciales.

Gestión de secretos. Para un entorno real, se recomienda guardar el secreto de firma y las credenciales en un servicio de gestión de secretos, como Azure Key Vault, y rotarlos periódicamente.

Credenciales de los datos de ejemplo. Los usuarios de ejemplo tienen contraseñas conocidas, por lo que deben desactivarse o reemplazarse antes de operar con usuarios reales.

Pruebas automatizadas y despliegue continuo. Los casos de autorización se verificaron de forma manual. Se recomienda automatizarlos y publicar los cambios mediante un flujo de integración continua.

Servicios pendientes y comunicación en tiempo real. Quedan por implementar las Technical Stories de ocupación (TS09), baja lógica (TS11) y métricas (TS12), y un mecanismo de actualización en tiempo real, como WebSockets, para que la central reaccione a las alertas y a las posiciones sin consultarlas.

---

## Bibliografía

Brandolini, A. (2021). Introducing EventStorming: An act of deliberate collective learning. Leanpub. https://leanpub.com/introducing_eventstorming

Brown, S. (2020). The C4 model for visualising software architecture. C4 Model. https://c4model.com/

Cucumber. (s.f.). Gherkin Reference: Syntax and Keywords. https://cucumber.io/docs/gherkin/

EmailJS. (2024). EmailJS Official Documentation. https://www.emailjs.com/docs/

Evans, E. (2003). Domain-Driven Design: Tackling Complexity in the Heart of Software. Addison-Wesley Professional. https://www.oreilly.com/library/view/domain-driven-design-tackling/0321125215/

GitHub. (2024). GitHub Actions and GitHub Pages Documentation. https://docs.github.com/

Gothelf, J., & Seiden, J. (2021). Lean UX: Designing Great Products with Agile Teams (3.ª ed.). O'Reilly Media. https://www.oreilly.com/library/view/lean-ux-3rd/9781492048596/

---

## Anexos

**<center>Anexo A: Guía de entrevistas por segmentos</center>**<br>

Segmento 1: Empresas y organizaciones de transporte publico

|#|Preguntas de Entrevista|
|-|-----------------------|
|1|¿Cómo gestionan actualmente las emergencias que ocurren durante el recorrido de sus unidades?|
|2|¿Cuándo ocurre un asalto, extorsión o incidente, ¿cuál es el procedimiento que siguen para atenderlo?|
|3|¿Qué dificultades encuentran para conocer en tiempo real lo que sucede dentro de una unidad?|
|4|¿Cuáles son los riesgos de seguridad que más afectan a su empresa y a sus conductores?|
|5|¿Cuánto tiempo suele transcurrir entre el incidente y que la empresa sea informada?|
|6|¿Qué herramientas tecnológicas utilizan actualmente para monitorear sus vehículos y conductores?|
|7|¿Considera útil que el conductor pueda activar un botón de pánico con envío automático de ubicación GPS? ¿Por qué?|
|8|¿Qué información sería indispensable que reciba la central al momento de una alerta de emergencia?|
|9|¿Qué factores influirían en la decisión de implementar este sistema en su organización?|
|10|¿Qué beneficios esperaría obtener de una plataforma de seguridad y monitoreo de transporte publico?|

Segmento 2: Conductores de transporte público

|#|Preguntas de Entrevista|
|-|-----------------------|
|1|¿Qué situaciones de inseguridad has vivido o presenciado durante tu jornada laboral?|
|2|¿Qué tipo de apoyo o asistencia esperas recibir por parte de tu empresa después de reportar una emergencia?|
|3|¿En qué momentos del recorrido sientes que existe mayor riesgo de sufrir un asalto o una amenaza?|
|4|¿Cuando ocurre una emergencia, ¿cómo solicitas ayuda actualmente?|
|5|¿Qué tan seguro te sentirías utilizando un botón de pánico que envíe una alerta de forma silenciosa?|
|6|¿Qué tan importante consideras que la empresa conozca tu ubicación en tiempo real durante una emergencia?|
|7|¿Qué dificultades enfrentas para comunicarte con tu empresa mientras estás conduciendo?|
|8|¿Qué información te gustaría que recibiera la central al activar una alerta de emergencia?|
|9|¿Crees que un sistema de seguridad y seguimiento podría ayudarte a reaccionar mejor ante situaciones de riesgo? ¿Por qué?|
|10|¿Qué características considerarías indispensables en una aplicación de seguridad para conductores?|

**<center>Anexo B: Gestión del Product Backlog en Trello</center><br>

**Referencia:** AstroBus. (2026). Product Backlog de SecurityBus. Trello.

<a href="https://trello.com/invite/b/6aada76451c89821aa1c576d/ATTI9ede0c7d6fa24ae911466aeadaa1cec5C94715BC/sprint-1-astrobusteam">https://trello.com/invite/b/6aada76451c89821aa1c576d/ATTI9ede0c7d6fa24ae911466aeadaa1cec5C94715BC/sprint-1-astrobusteam</a>

Se presenta el desglose tecnico de las historias seleccionadas para esta iteracion inicial. El proposito prioritario del Sprint abarca el despliegue de la pagina de aterrizaje y el cimiento de la arquitectura tecnologica del proyecto. Seguidamente, se incluye la imagen del tablero de Trello y la tabla de estados correspondiente a los elementos de trabajo.

![Trello](docs/assets/Cap5/EvidenciaTrello.png)


**<center>Anexo C: Prototipado y Diseño de Interfaces en Figma</center><br>

**Referencia:** AstroBus. (2026). Design System & Mockups de SecurityBus. Figma.

<a href="https://www.figma.com/design/dZGVlWuEfGy76GBO9a8nmO/SecurityBus?node-id=194-17020&t=qkGb9pUHIXJa9Tu6-0">https://www.figma.com/design/dZGVlWuEfGy76GBO9a8nmO/SecurityBus?node-id=194-17020&t=qkGb9pUHIXJa9Tu6-0</a>

<center>Captura o Evidencia del Diseño de Interfaces - Figma</center><br>

![Diseño UX/UI](docs/assets/Cap5/figmaWireframesMockups.png)

