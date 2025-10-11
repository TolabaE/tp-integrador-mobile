### Desarrollo de Aplicaciones para Dispositivos Moviles

## Trabajo Practico Grupal Integrador
Martes y Mi´ercoles Turno Noche.
Comisi´on: 2° A˜no ”B”
Encuadre General
El presente trabajo pr´actico propone el desarrollo desde el dise˜no hasta la puesta en producci´on de una
aplicaci´on para dispositivos m´oviles con persistencia, debiendo para esto aplicar buenas pr´acticas de arquitectura, dise˜no, pruebas, integraci´on y documentaci´on. La consigna es de tipo abierta, es decir, los
equipos de trabajo deber´an elegir el dominio real, justificar adecuadamente el problema que se pretende
resolver y dise˜nar la soluci´on.
El trabajo contar´a con 2 entregas disponibles en el cronograma, las cuales resultar´an de car´acter obligatorio.
1. H1 - Obligatorio: Figma, flujo de pantallas, repositorio inicializado, tablero de seguimiento, y APK
Demo (puede ser mockeado). Diagrama inicial de arquitectura con descripci´on de las tecnolog´ıas
elegidas.
2. H2 - Obligatorio: Feature set completo, pruebas, m´etricas, apk RC, documentaci´on final y defensa.
En t´erminos de gesti´on del proyecto se deber´an tener en cuenta los siguientes criterios:
1. Equipo con roles (rotativos o fijos): Product Owner, Tech Lead, UX/UI, Backend Lead, QA/DevOps
u otros que el equipo considere.
2. Tablero de seguimiento del proyecto con acceso docente (Jira/GitHub Projects).
Objetivos de Aprendizaje
A continuaci´on se detallan los objetivos de aprendizaje:
1. Aplicar el concepto de dise˜no centrado en el usuario, esto es realizar una breve investigaci´on,
prototipado y validaci´on.
2. Realizar de forma satisfactoria la implementaci´on de arquitecturas modernas tales como MVVM,
capas y repositorios.
3. Dise˜nar e integrar en la aplicaci´on persistencia a nivel local y consulta de datos hacia un servidor de
backend utilizando para ello API Rest/GraphQL
4. Dise˜nar e implementar pruebas unitarias y de calidad con m´etricas.
5. Elaborar docuemntaci´on t´ecnica y de usuario de calidad.
6. Presentar y defender t´ecnicamente el producto soluci´on.
1
Requisitos funcionales
Se deber´a implementar m´ınimamente los siguientes requisitos funcionales:
1. La aplicaci´on deber´a contar con un flujo de onboarding inicial al momento de la instalaci´on inicial.
2. Al menos 2 flujos de pantallas diferentes, teniendo en consideraci´on al menos un CRUD completo
referente al dominio principal.
3. Deber´a contar con al menos un listado compuesto por cards view.
4. Uso de al menos un sensor y/o dispositivo de captura (audio o c´amara).
5. Los tama˜nos de fuente deber´an ser escalables.
Requisitos no funcionales
1. El cold start deber´a ser menor a 2.5 segundos en un dispositivo Google Pixel 9 Pro con 4GB de
RAM y 2 Cores. Scroll fluido (mayor a 54 fps).
2. Buen manejo de errores de conectividad.
3. Evaluar de forma correcta el m´ınimo API Level de acuerdo con el p´ublico objetivo.
4. Opcionalmente se deber´a implementar al menos 1 control de OWASP Top Ten Mobile.
Requisitos arquitect´onicos
1. Lenguaje: La aplicaci´on deber´a ser desarrollada integramente en Java.
2. Patr´on MVVM + Repository
3. Vistas en XML o ViewBinding.
4. Uso de librer´ıas como retrofit2/Gson o similares para consumo de API / servicios de backend.
5. Accesibilidad: temas: Material 3, dark mode, dynamic color.
Requisitos UI/UX y CX
1. Aplicar Material Design 3 y heur´ısticas de Nielsen (evidenciar en un checklist).
2. Wireframes: prototipo de alta fidelidad en Figma
Ciclo de Desarrollo y colaboraci´on
1. Repositorio en GitHub/GitLab (p´ublico o privado con acceso docente).
2. Estrategia de ramas: trunk-based o GitFlow (definir pol´ıtica de PRs). Se deber´a evidenciar trabajo
en qrupo.
3. Diagrama de alto nivel de la arquitectura de la soluci´on.
Lineamientos para presentaci´on final
1. Demo en vivo (10 min) + QA (5 min). Se realizar´an preguntas grupales e individuales.
2. Pitch: problema, usuarios, m´etricas, arquitectura, decisiones clave y aprendizajes.
3. Entrega de RC (Release Candidate) + documentaci´on completa.
4. Puntaje minimo de 60 sobre 100 y haber cumplido todos los hitos H1–H2.
5. Repos accesibles, builds reproducibles, demo funcional.
2
0.1 Uso responsable de IA
Se permite apoyo con IA (copilots, LLMs) declarando: prompts relevantes, fragmentos generados y revisi´on
humana realizada. Prohibido subir claves o datos de terceros.
