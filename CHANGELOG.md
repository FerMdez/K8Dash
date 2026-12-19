# Changelog

Todos los cambios notables de **K8Dash** se documentan en este fichero.

El formato se basa en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/)
y este proyecto sigue [Versionado Semántico](https://semver.org/lang/es/).

Cada entrada agrupa los cambios incluidos en una versión (imagen
`fermdez96/k8dash:<versión>`), enumerando los commits mergeados desde `master`
hacia la rama de publicación desde la release anterior.

## [1.61.1] - 2026-12-18

- Mejora visual en la interfaz de detalle de una carga de trabajo para añadir mayor visibilidad al namespace correspondiente.

## [1.61.0] - 2026-12-11

- Añadido nuevo mapa de topología del clúster en la sección de Nodos.

## [1.60.0] - 2026-12-03

- Añadida sub-sección para la gestión y administración de cargas de trabajo KEDA, si este está instalado.

## [1.59.8] - 2026-11-28

- Añadidas configuraciones de permisos de ejemplo para 'IngressClasses' y 'Gateways' en el despliegue en Kubernetes.
- Mejora en los detalles de cada nodo.
- Mejoras en límites de texto de tarjetas.

## [1.59.7] - 2026-11-28

- Mejoras visuales en los detalles de información del resto de artefactos, para armonizar diseño con el de las cargas de trabajo.

## [1.59.6] - 2026-11-28

- Mejoras visuales en etiquetas selectoras de subsecciones dentro del detalle de cada workload.

## [1.59.5] - 2026-11-26

- Añadidos iconos nuevos.
- Mejoras en diseño de detalles de cargas de trabajo.

## [1.59.4] - 2026-11-26

- Añadido icono de etiquetas de imágenes Docker para los contenedores.
- Mejoras en el detalle de la imagen docker correspondiente a cada InitContainer y Container en los detalles de los PODs.

## [1.59.3] - 2026-11-26

- Mejoras en datalles de cargas de trabajo para ver PV y PVC asociados.
- Mejoras en datalles de cargas de trabajo para ver Secrets y ConfigMaps asociados.

## [1.59.2] - 2026-11-24

- Mejora en página de error al entrar en un reenvío de puerto ya cerrado.

## [1.59.1] - 2026-11-19

- Mejora y corrección en funcionalidad para cerrar por completo un terminal interactivo al escribir el comando 'exit'.

## [1.59.0] - 2026-11-13

- Alternar a inglés como primer idioma en la descripción de GitHub y DockerHub.
- Añadida configuración de RBAC crítica de ejemplo, comentada por defecto.
- Añadidas gráficas de métricas específicas en los detalles en los Deployments, Statefulsets, Daemonsets y Nodos.

## [1.58.1] - 2026-11-12

- Mejoras visuales en gráficas para ver rendimiento de PODs.
- Mejoras visuales en gráficas para ver rendimiento de PODs.

## [1.58.0] - 2026-11-12

- Mejora en detalles de los PODs para mostrar gráficas de uso de CPU y Memoria de cada POD.

## [1.57.1] - 2026-11-01

- Ajuste en formateo de código fuente.
- Incluida posibilidad de ajustar el tiempo entre muestras para métricas de CPU y Memoria del cluster.

## [1.57.0] - 2026-10-28

- Añadido banner informativo para nuevas versiones de K8Dash.

## [1.56.5] - 2026-10-26

- Mejoras en diseño de logo de K8Dash.

## [1.56.4] - 2026-10-24

- Mejora en edición de manifiestos, cuando estos incluyen bloques de código.
- Mantener preferencias de 'Timestamp' y 'Ajuste de línea' en logs de contenedores.

## [1.56.3] - 2026-10-17

- Mejoras en sección de CronJobs para mostrar accesos rápidos en función del estado del CronJob.

## [1.56.2] - 2026-10-17

- Correcciones en formateo de código fuente.
- Mejora en acceso directo a PODs según estado, desde la pantalla de resumen.

## [1.56.1] - 2026-10-13

- Añadida fucnionalidad para seleccionar todos los elementos de una sección, también en la versión para smartphones.

## [1.56.0] - 2026-10-12

- Mejoras y corrección de errores en desplazamineto y selección de tarjetas en versión móvil de la aplicación.

## [1.55.1] - 2026-10-07

- Añadida funcionalidad para permitir abrir URLs directamente desde la pantalla de logs.

## [1.55.0] - 2026-10-05

- Añadida posibilidad de forzar la eliminación de un PVC.
- Mejoras en reenvío de puertos para permitir HTTPS.

## [1.54.1] - 2026-10-03

- Mejoras en contraste de colores y formato ANSI para registros destacados.

## [1.54.0] - 2026-09-30

- Actualizadas librerías y dependencias.

## [1.53.7] - 2026-09-30

- Ajuste de pipeline para adaptarse a despliegue tanto con Depoyment como con Daemonset.
- Añadidos logs conjuntos de todos los PODs correspondientes a los DaemonSets y ReplicaSets.
- Mejoras en formato de logs del servidor.

## [1.53.6] - 2026-09-29

- Mejora de rendimiento en pantalla de Resumen.

## [1.53.5] - 2026-09-29

- Mejora en selección de escala (absoluta o relativa) para gráficos.

## [1.53.4] - 2026-09-28

- Mejora en formato de logs para respetar códigos ANSI.

## [1.53.3] - 2026-09-28

- Mejora visual en tarjetas de 'Analítica del cluster', para pantallas ultra-anchas.

## [1.53.2] - 2026-09-27

- Corrección de posición automática de cursor en diálogo para escalado de artefactos.

## [1.53.1] - 2026-09-27

- Mejora en orden inteligente de lista de nodos del clúster.

## [1.53.0] - 2026-09-20

- Mejora en compilación de imagen Docker multi-arch.
- Mejora en compilación de imagen Docker multi-arch.
- Mejora en compilación de imagen Docker multi-arch.
- Mejora en compilación de imagen Docker multi-arch.
- Mejora en compilación de imagen Docker multi-arch.
- Mejoras en orden y personalización de tablas.

## [1.52.4] - 2026-09-18

- Mejoras visuales en interfaz de usuario.

## [1.52.3] - 2026-09-16

- Mejoras en traducciones en general.
- Mejoras en traducciones en general.

## [1.52.2] - 2026-09-16

- Mejoras en traducción de títulos de notificaciones y eventos.

## [1.52.1] - 2026-09-15

- Ajuste en traducciones de texto.
- Añadida visualización de logs con ajuste de línea para PODs (igual que en los Deployments).

## [1.52.0] - 2026-09-13

- Mejoras en búsquedas en tiempo real, para proporcionar resultados ampliados (actual búsqueda) o precisos (nueva funcionalidad).

## [1.51.3] - 2026-09-08

- Mejora en interfaz de configuración de 2FA.

## [1.51.2] - 2026-09-08

- Mejoras visuales en configuración 2FA.

## [1.51.1] - 2026-09-08

- Mejoras y solución de errores en decodificación de QR.

## [1.51.0] - 2026-09-08

- Ajuste en formato de código fuente.

## [1.50.9] - 2026-09-03

- Mejoras en tema de alto contraste.
- Añadido tema de alto contraste, para mejorar la accesibilidad de la interfaz de usuario.

## [1.50.8] - 2026-09-02

- Ajuste de etiquetas con enlaces a DNS de Ingress y Gateways, para mantener un aspecto acorde a las preferencias del usuario.
- Mejora en estilos de detalles de Ingress y Gateways, para reglas de enrutado y listeners y rutas.

## [1.50.7] - 2026-09-02

- Mejora en detalles de Ingress y Gateways para añadir enlaces de acceso a los DNS expuestos.

## [1.50.6] - 2026-09-02

- Mejora para incluir los 'hostnames' de un Gateway en la tabla de la sección Gateways, similar a como sucede con los Ingress.

## [1.50.5] - 2026-08-31

- Corregido comportamiento en opción de configuración para seleccionar tiempos absolutos o relativos en la vista de la interfaz de usuario.
- Corregido comportamiento de 'Forzar eliminación' de PODs al desactivar la opción de configuración para 'Confirmar acciones destructivas'.

## [1.50.4] - 2026-08-31

- Corrección de problema con caché al guardar configuración de 'Seguridad y Acceso', cuando hay múltiples PODs de la aplicación desplagados.

## [1.50.3] - 2026-08-31

- Mejora en páginas y control de errores al conectar con un proveedor de identidad externo (OIDC).
- Mejora en guardado de configuración en sección de 'Seguridad y Acceso'.

## [1.50.2] - 2026-08-30

- Mejoras en configuración y guardado de cambios en 'Seguridad y Acceso'.

## [1.50.1] - 2026-08-30

- Mejora en gestión de errores de proveedor externo de autenticación mediante OIDC.

## [1.50.0] - 2026-08-30

- Corrección en formateo del código.
- Mejora en flujo de control e identificación de errores en caso de fallo en conexión con proveedor de autenticación externo mediante OIDC.

## [1.49.22] - 2026-08-29

- Añadidos nuevos iconos para tarjeta de documentación oficial.

## [1.49.21] - 2026-08-29

- Mejoras en sección de información de la aplicación: añadida documentación oficial.

## [1.49.20] - 2026-08-27

- Mejora en interacción con botones de la interfaz del terminal en PWA.

## [1.49.19] - 2026-08-27

- Ajuste de diseño en terminal interactivo para no interferir con botones nativos de PWA.

## [1.49.18] - 2026-08-27

- Ajuste visual de rendija de redimensionamiento para ventanas de detalles en PWA.

## [1.49.17] - 2026-08-27

- Ajuste visual de rendija de redimensionamiento para ventanas de detalles en PWA.

## [1.49.16] - 2026-08-27

- Mejora al dibujar la tarjeta de detalles.

## [1.49.15] - 2026-08-27

- Ajuste en tamaño de margen para botones nativos de la interfaz en PWA.

## [1.49.14] - 2026-08-27

- Cambio en icono de Namespaces por el icono de StatefulSets y viceversa.

## [1.49.13] - 2026-08-27

- Corregida funcionalidad de botón para cerrar detalle de una carga de trabajo, en PWA.

## [1.49.12] - 2026-08-27

- Mejora en nuevo icono para Namespaces.

## [1.49.11] - 2026-08-27

- Cambio en el icono de 'Namespaces' para diferenciarlo de 'StatefulSets'.
- Mejoras en PWA.

## [1.49.10] - 2026-08-25

- Corrección en comportamiento errático del editor de artefactos YAML.

## [1.49.9] - 2026-08-24

- Mejoras en traducciones de textos.
- Mejoras en traducciones de textos.

## [1.49.8] - 2026-08-24

- Mejoras en traducciones de textos.

## [1.49.7] - 2026-08-22

- Corrección en traducciones.

## [1.49.6] - 2026-08-22

- Mejoras para forzar la eliminación de PODs: 1. Añadido botón para "Forzar eliminación" de PODs en la vista de detallada del POD. 2. Corregidas traducciones de mensajes de confirmación para forzar la eliminación de un POD.

## [1.49.5] - 2026-08-19

- Mejoras en textos y traducciones.

## [1.49.4] - 2026-08-16

- Mejora de estilos en menús contextuales de opciones al selecionar cargas de trabajo.

## [1.49.3] - 2026-08-16

- Añadida funcionalidad para 'Forzar eliminación' de un POD.

## [1.49.2] - 2026-08-15

- Ajuste de nombre de tema 'ocre' a inglés.

## [1.49.1] - 2026-08-15

- Añadido tema 'Ocre' a la interfaz de usuario: seleccionable desde la configuración de apariencia.

## [1.49.0] - 2026-08-15

- Mejora en estilo claro de la interfaz de usuario.

## [1.48.8] - 2026-08-08

- Mejora visual en icono para mostrar/ocultar secrets.

## [1.48.7] - 2026-08-08

- Mejoras en interfaz de usuario. * Volver al detalle de un recurso desde el editor YAML, no a la tabla completa. * Añadido botón para copiar el contenido completo de un ConfigMap.

## [1.48.6] - 2026-08-07

- Solucionado error en vista de registro de eventos en Kubernetes Gateways.

## [1.48.5] - 2026-08-05

- Mejora en cambio automático en estado de botón al supender/activarun cronjob desde la vista en detalle.

## [1.48.4] - 2026-08-02

- Corrección de erratas en textos.

## [1.48.3] - 2026-07-30

- Mejora en filtros de búsqueda para PODs pendientes.

## [1.48.2] - 2026-07-30

- Mejora en filtros de búsqueda para PODs pendientes o fallidos.

## [1.48.1] - 2026-07-29

- Mejora en funcionamiento y documentación de cierre forzado de todas las sesiones en otros navegadores.

## [1.48.0] - 2026-07-29

- Mejoras y optimizaciones para federación de autenticación con proveedores de identidad externos mediante OIDC.

## [1.47.0] - 2026-07-28

- Rediseño y mejora de terminal virtual en teclados virtuales y pantallas táctiles.

## [1.46.0] - 2026-07-27

- Mejoras e implementaciones de seguridad. > Estas mejoras afectan principalmente a instancias expuestas en internet.

## [1.45.2] - 2026-07-27

- Ajuste de interfaz de usuario para coincidir color de detalle de sección de 'Namespaces' con color de énfasis del usuario.

## [1.45.1] - 2026-07-27

- Mejoras y solución de errores con caché de navegador.

## [1.45.0] - 2026-07-27

- Añadida subsección de 'Ingresses Classes', en sección de 'Red'.
- Corregida información de Wiki.

## [1.44.2] - 2026-07-27

- Eliminar caracteres Unicode ambiguos de la Wiki.
- Mejoras en CI/CD al publicar Wiki del proyecto.
- Mejoras en CI/CD al publicar Wiki del proyecto.
- Añadida Wiki del proyecto.
- Añadida función de búsqueda en logs de contenedor.

## [1.44.1] - 2026-07-27

- Solución de error que no permitía escribir mayúsculas intencionales en termianl de un contenedor.

## [1.44.0] - 2026-07-24

- Mejora en lógica de la aplicación para reanudar el autorefresco, una vez se haya cerrado la vista de detalles de un workload, tras pausa en segundo plano.

## [1.43.7] - 2026-07-24

- Se ha implementado el buscador y el resaltado de sintaxis YAML en las pestañas 'Valores' y 'Manifiesto' del detalle de una release de Helm.

## [1.43.6] - 2026-07-23

- Mejoras en editor de manifiestos YAML para destacar sintaxis.

## [1.43.5] - 2026-07-22

- Corrección de error visual en detalles de puntos de tendencia.

## [1.43.4] - 2026-07-21

- Mejoras en animación de cambio de tema claro/oscuro en Android.

## [1.43.3] - 2026-07-21

- Mejoras en animación de cambio de tema claro/oscuro.

## [1.43.2] - 2026-07-20

- Mejoras en animación de cambio de tema claro/oscuro.

## [1.43.1] - 2026-07-20

- Corrección de errores en animación de cambio de tema claro/oscuro.

## [1.43.0] - 2026-07-20

- Ajuste de formato de ficheros.
- Añadidos nuevos test para CI/CD.
- Optimización de código, compresión de respuesta y mejora del rendimiento general del dashboard.
- Optimización de código, compresión de respuesta y mejora del rendimiento general del dashboard.

## [1.42.5] - 2026-07-19

- Mejoras específicas para navegadores en iOS.

## [1.42.4] - 2026-07-19

- Mejoras en supresión de predicciones de teclado en smartphones.

## [1.42.3] - 2026-07-19

- Eliminar autoespaciado tras inserción de '-' o '.' en terminal para smartphones.

## [1.42.2] - 2026-07-19

- Mejoras en corrección de funcionalidades predeterminadas en teclados de pantallas táctiles.

## [1.42.1] - 2026-07-19

- Mejoras en corrección de funcionalidades predeterminadas en teclados de pantallas táctiles.

## [1.42.0] - 2026-07-19

- Anuladas funciones predeterminadas de los teclados táctiles para mejora en interacción con terminal: * Anulada función de primera letra de párrafo en mayúscula. * Anulada autocorrección de palabras. * Anulado autocompletado de palabras.

## [1.41.2] - 2026-07-18

- Mejorados iconos RBAC.

## [1.41.1] - 2026-07-18

- Añadidos iconos RBAC.

## [1.41.0] - 2026-07-18

- Añadidas nuevas secciones de RBAC en apartado de Acceso: Roles, Role Bindings, Cluster Roles y Cluster Role Bindings.

## [1.40.3] - 2026-07-17

- Mejora en animación de cambio de tema, para adoptar compatibilidad con más navegadores y sistemas.

## [1.40.2] - 2026-07-17

- Actualizada documentación interna de la aplicación.
- Actualizada documentación interna de la aplicación.
- Añadida opción para eliminar: Services, Ingresses, Gateways, Endpoints, ConfigMaps, Secrets, HPA (Autoscalers), Pod Disruption Budgets, Volúmenes (PV), Claims (PVC) y Service Accounts.

## [1.40.1] - 2026-07-17

- Añadidos iconos a notificaciones internas de la aplicación.

## [1.40.0] - 2026-07-17

- Mejora en el sistema de notificaciones de la aplicación. * Nuevas pancartas de notificaciones nativas en la propia interfaz. * Nueva configuración propia para este tipo de notificaciones, independiente de las notificaciones PUSH. * Notificaciones interactivas con filtros de acción.

## [1.39.1] - 2026-07-17

- Eliminar fichero innecesario.
- Corrección para poder detener una sesión de reenvío de puertos, correctamente.

## [1.39.0] - 2026-07-16

- Corrección de errores en formato de código.
- Solución para que Port-forward stateless (funcione con N réplicas).

## [1.37.6] - 2026-07-16

- Mejora en diseño en iconos de Configuración.

## [1.37.5] - 2026-07-16

- Mejora en sección de Información con indicaciones de cómo actualizar según tipo de despliegue, plataforma y arquitectura.

## [1.37.4] - 2026-07-16

- Mejora en estilo de enlaces de sección de Información.

## [1.37.2] - 2026-07-16

- Añadidos nuevos iconos a la aplicación.

## [1.37.0] - 2026-07-16

- Mejoras en generación de CHANGELOG público.
- Actualizadas librerías a última versión estable.

## [1.36.17] - 2026-07-15

- Corrección de errores en generación de CHANGELOG público.
- Añadido soporte multi-arquitectura.
- Mejora para firma de commits públicos.
- Mejoras en expresión regular sin cambio de comportamiento.
- Añadido README público en inglés.
- Ajuste de formato Linux.
- Cambios en generación de CHANGELOG público.
- Reducción de Bytes en descripción corta de DockerHub.
- Publicación automática de la overview de DockerHub.
- Mejoras en documentación.
- Añadido CI/CD para repositorio público.
- Mejora de estilo en versión para smartphone: corregir error con la pancarta de doble confirmación.

## [1.36.16] - 2026-07-15

- Ajuste de milicores.

## [1.36.15] - 2026-07-14

- Mejoras en navegación nativa de smartphones.

## [1.36.14] - 2026-07-14

- Mejoras visuales en botón de iniciar sesión con proveedor de identidad externo, en pantallas para smartphones.

## [1.36.13] - 2026-07-14

- Mejoras en dock de terminales abiertas.

## [1.36.12] - 2026-07-14

- Mejoras en dock de terminales abiertas.

## [1.36.11] - 2026-07-14

- Mejoras visuales en cinta de terminales minimizadas.

## [1.36.10] - 2026-07-14

- Mejoras en navegación nativa de smartphones.

## [1.36.9] - 2026-07-14

- Mejoras en emulador de terminal para mantener sesiones abiertas durante la navegación por el dashboard.

## [1.36.8] - 2026-07-14

- Mejoras en emulador de terminal para mantener sesiones abiertas durante la navegación por el dashboard.

## [1.36.7] - 2026-07-14

- Mejoras en emulador de terminal para mantener sesiones abiertas durante la navegación por el dashboard.

## [1.36.6] - 2026-07-14

- Mejoras en emulador de terminal al editar ficheros.

## [1.36.5] - 2026-07-14

- Mejoras en emulador de terminal al editar ficheros.

## [1.36.4] - 2026-07-13

- Mejora en traducción.

## [1.36.3] - 2026-07-13

- Mejora en traducción.

## [1.36.2] - 2026-07-13

- Mejoras en tarjetas con información de uso de CPU y Memoria.

## [1.36.0] - 2026-07-13

- Mejoras en tarjetas con información de uso de CPU y Memoria.

## [1.35.2] - 2026-07-13

- Mejoras en estilos de selectores.

## [1.35.1] - 2026-07-12

- Mejoras en tarjetas de sección Resumen.

## [1.35.0] - 2026-07-12

- Mejoras en tarjetas de sección Resumen.

## [1.34.2] - 2026-07-11

- Mejoras y corrección de rrores

## [1.34.1] - 2026-07-11

- Añadidos iconos restantes.

## [1.34.0] - 2026-07-11

- Mejoras en funcionalidad de barra de búsqueda.

## [1.33.3] - 2026-07-11

- Mejoras al cambiar de sección rápido, evitar que se queden en pantalla los datos anteriores.

## [1.33.2] - 2026-07-11

- Solución de problema con filas de tablas de workloads.
- Solución de problema con filas de tablas de workloads.

## [1.33.1] - 2026-07-11

- Mejora en orden de detalles de workloads.

## [1.33.0] - 2026-07-11

- Añadidos nuevos iconos.
- Mejoras en detalles de workloads.

## [1.32.3] - 2026-07-11

- Mejora en copia de datos de PDBs.

## [1.32.2] - 2026-07-11

- Corrección de errores de formato y estilo en código.
- Mejoras en PDBs.

## [1.32.1] - 2026-07-11

- Mejoras en PDBs.

## [1.32.0] - 2026-07-11

- Añadidos PDBs.

## [1.31.10] - 2026-07-11

- Mejoras visuales en tablas de workloads para pantallas anchas.

## [1.31.9] - 2026-07-10

- Añadidas traducciones.

## [1.31.8] - 2026-07-10

- Mejora en pipeline para realizar pruebas previas.
- Mejoras en estilo de botón de login mediante OIDC.

## [1.31.7] - 2026-07-09

- Mejora en estilos de pantallas de smartphone.

## [1.31.6] - 2026-07-09

- Mejorasen botón de copiar para pantallas de smartphones.

## [1.31.5] - 2026-07-09

- Mejora en estilos de pausa para adaptarse a pantallas de smartphone.

## [1.31.4] - 2026-07-09

- Mejora en estilos de pausa para adaptarse a pantallas de smartphone.

## [1.31.3] - 2026-07-09

- Mejoras en configuraciones de auto-refrescos.

## [1.31.2] - 2026-07-09

- Corrección de error con botor copiar.
- Mejorasen botón de copiar para pantallas de smartphones.

## [1.31.1] - 2026-07-09

- Mejora en sección de eventos.

## [1.31.0] - 2026-07-09

- Mejora en sección de events

## [1.30.1] - 2026-07-09

- Completadas traducciones restantes.

## [1.30.0] - 2026-07-08

- Añadido selector de idioma español/inglés.

## [1.29.5] - 2026-07-08

- Mejora en animación de 'go-up'.

## [1.29.4] - 2026-07-08

- Mejora de estilo en tarjetas para smartphones.

## [1.29.3] - 2026-07-08

- Mejora de estilo en tarjetas para smartphones.

## [1.29.2] - 2026-07-08

- Mejora de estilo en tarjetas para smartphones.

## [1.29.1] - 2026-07-08

- Eliminar paso de test a pipeline Drone.
- Añadido paso de test a pipeline Drone.
- Añadido paso de test a pipeline Drone.
- Corregido namespace de la aplicación.
- Añadido paso de test a pipeline Drone.

## [1.29.0] - 2026-07-08

- No distinguir entre mayúsculas y minúsculas para el nombre de usuario.
- Añadido 'rate limit' a intento de introducir usuario y contraseña.

## [1.28.2] - 2026-07-07

- Mejoras y correción de errores en sistema de autenticación.
- Mejoras y correción de errores en sistema de autenticación.

## [1.28.1] - 2026-07-07

- Mejoras y correción de errores en sistema de autenticación.
- Mejoras y correción de errores en sistema de autenticación.

## [1.28.0] - 2026-07-07

- Añadido login (opcional) para proteger dashboard.

## [1.27.1] - 2026-07-07

- Añadido botón para copiar sólo nombre de workload.

## [1.27.0] - 2026-07-05

- Mejoras en documentación.
- Mejoras en gráficas de tendencia.

## [1.26.12] - 2026-07-05

- Mejoras en navegación de smartphones.

## [1.26.11] - 2026-07-05

- Mejoras en gráficas de tendencia.

## [1.26.10] - 2026-06-18

- Mejoras en interfaz con las advertencias en contenedores con eventos de error.

## [1.26.9] - 2026-06-18

- Mejoras en interfaz con las advertencias en contenedores con eventos de error.
- Mejoras en interfaz para incluir advertencias en contenedores con eventos de error.

## [1.26.8] - 2026-06-17

- Mejoras en estilos para versión de smartphones.

## [1.26.7] - 2026-06-17

- Mejoras en estilos para versión de smartphones.
- Añadida tarjeta de PODs en resumen de Workloads.

## [1.26.6] - 2026-06-17

- Mejoras en eventos en versiones para smartphones.

## [1.26.5] - 2026-06-17

- Mejoras y corrección de errores en funcionamiento de reenvio de puertos.

## [1.26.4] - 2026-06-17

- Mejoras y corrección de errores en funcionamiento de reenvio de puertos.

## [1.26.3] - 2026-06-17

- Mejoras y corrección de errores en funcionamiento de reenvio de puertos.

## [1.26.2] - 2026-06-17

- Cambio de orden en lista de Workloads.

## [1.26.1] - 2026-06-17

- Mejoras y corrección de errores en funcionamiento de reenvio de puertos.

## [1.26.0] - 2026-06-17

- Añadida subsección de Namespaces.

## [1.25.0] - 2026-06-16

- Añadido icono faltante.

## [1.24.0] - 2026-06-16

- Añadidas múltiples secciones y fucnionalidades.

## [1.23.1] - 2026-06-16

- Añadido icono faltante.

## [1.23.0] - 2026-06-16

- Añadidas releases de HELM a la interfaz.

## [1.22.0] - 2026-06-16

- Añadida funcionalidad para eliminar ReplicaSets sin uso.

## [1.21.0] - 2026-06-16

- Mejoras en detalles de diferentes recursos.

## [1.20.1] - 2026-06-16

- Mejora en enlace a POD desde Workload para poder retroceder y volver.

## [1.20.0] - 2026-06-16

- Mejora en paneles de información de servicios, almacenamiento y cuentas.

## [1.19.0] - 2026-06-16

- Mejora en paneles de información de Workloads.

## [1.18.7] - 2026-06-16

- Añadidas métricas a sección de Nodos.

## [1.18.6] - 2026-06-16

- Mejoras en descarga de logs.

## [1.18.5] - 2026-06-16

- Mejoras en animación de botón 'go-up'.

## [1.18.4] - 2026-06-16

- Corregido icono de notificaciones.

## [1.18.3] - 2026-06-16

- Añadidos iconos para PWA.

## [1.18.1] - 2026-06-16

- Añadido banner para activar notificaciones tras instalación de PWA.

## [1.18.0] - 2026-06-16

- Añadidos iconos en para configuración de notificaciones.
- Añadida posibilidad de descarga de logs.

## [1.17.0] - 2026-06-16

- Mejoras en editor de manifiestos YAML.

## [1.16.0] - 2026-06-16

- Añadidas notificaciones a la PWA para avisar al usuario de errores.

## [1.15.2] - 2026-06-16

- Mejoras para auto-refresco tras eliminar manualmente un POD.

## [1.15.1] - 2026-06-16

- Mejora en barra de búsqueda para mantener búsqueda hasta que se cierre la aplicación.

## [1.15.0] - 2026-06-16

- Mejora en personalización de ancho de barra de menú.

## [1.14.2] - 2026-06-16

- Mejoras en la búsqueda al pulsar 'CTRL+F'.

## [1.14.1] - 2026-06-16

- Mejoras en detalles de PODs.

## [1.14.0] - 2026-06-16

- Implementación de selecctor de varias entradas de cada tabla, para poder realizar acciones masivas.

## [1.13.0] - 2026-06-16

- Mejoras en detalles de PODs.

## [1.12.4] - 2026-06-16

- Mejoras en editor YAML de manifiestos.

## [1.12.3] - 2026-06-16

- Mejoras en página de Nodos.

## [1.12.2] - 2026-06-16

- Mejoras en interfaz de Workloads.

## [1.12.1] - 2026-06-16

- Correcciones.

## [1.12.0] - 2026-06-16

- Incluida funcionalidad para ver los logs de todos los PODs de un Deployment o StatefulSet.

## [1.11.2] - 2026-06-15

- Añadida posibilidad de ver logs previos de un contenedor.
- Mejoras en la búsqueda de palabras clave en los manifiestos de Kubernetes.

## [1.11.1] - 2026-06-15

- Mejoras en la búsqueda de palabras clave en los manifiestos de Kubernetes.

## [1.11.0] - 2026-06-15

- Mejoras en animación de cambio de modo claro/oscuro.

## [1.10.12] - 2026-06-15

- Corrección
- Mejoras en sección de PODs: acceder directamente a los logs de un contenedor al pulsar sobre su icono.

## [1.10.11] - 2026-06-15

- Solución de problema con tarjetas de eventos en pantallas de smartphone.

## [1.10.10] - 2026-06-15

- Añadida columna para próxima ejecución de un Cronjob.

## [1.10.9] - 2026-06-15

- Añadida columna para próxima ejecución de un Cronjob.
- Mejoras de rendimiento y carga de datos dinámica en segundo plano para pantalla de Resumen.

## [1.10.8] - 2026-06-15

- Mejoras en animación de botón para subir.

## [1.10.7] - 2026-06-15

- Mejoras para mostrar por defecto logs de contenedor principal.

## [1.10.5] - 2026-06-15

- Mejoras en animaciones de botón para subir arriba.

## [1.10.4] - 2026-06-15

- Añadida referencia visual de contenedores por POD
- Añadida posibilidad de ver logs de initContainers.
- Añadido botón para subir a la parte superior de la página.

## [1.10.3] - 2026-06-15

- Etiqueta compacta en selecctor de namespaces para pantallas de smartphone.

## [1.10.2] - 2026-06-15

- Actualizados y mejorados gráficos de tenddencias CPU y Memoria.

## [1.10.1] - 2026-06-15

- Mejoras y corrección de errores en Secrets.

## [1.10.0] - 2026-06-15

- Añadida posibilidad de ver logs de un Job directamente desde la lista de Jobs.
- Añadida posibilidad de ver y editar valores de Secrets del clúster.

## [1.9.5] - 2026-06-15

- Mejoras y corrección de errores.

## [1.9.4] - 2026-06-15

- Añadida opción de copiado de información relevante.

## [1.9.3] - 2026-06-15

- Mejoras y corrección de errores en smartphones.

## [1.9.2] - 2026-06-15

- Mejoras y corrección de errores.

## [1.9.1] - 2026-06-15

- Incluir botón para volver, cuando se edita un manifiesto.
- Añadida personaliación del nombre del cluster.

## [1.9.0] - 2026-06-15

- Mejora de analíticas en panel principal.

## [1.8.1] - 2026-06-15

- Mejoras y corrección de errores.
- Mejoras en banner para instalar PWA.

## [1.8.0] - 2026-06-15

- Mejoras en navegación por dashboard.
- Añadido banner para instalar PWA.

## [1.7.0] - 2026-06-14

- Permitir acceso directo a los hosts de la lista de Ingress.
- Mejora en iconos de configuración para personalizar interfaz.
- Añadida opción de configuración para personalizar interfaz.

## [1.6.1] - 2026-06-14

- Mejoras en interfaz web: página de Resumen.
- Añadida barra de búsqueda dentro de editor de manifiestos.

## [1.6.0] - 2026-06-14

- Quitar 'go vet' para construcción rápida de imagen Docker.
- Mejoras en interfaz web: página de Resumen.
- Corrección en construcción de imagen Docker.
- Corrección en construcción de imagen Docker.
- Añadida capacidad de editar manifiestos de Kubernetes.

## [1.5.1] - 2026-06-14

- Mejoras en detalles de PODs

## [1.5.0] - 2026-06-14

- Mejoras en terminal.

## [1.4.3] - 2026-06-14

- Mejoras en terminal.

## [1.4.2] - 2026-06-14

- Mejoras en terminal.

## [1.4.1] - 2026-06-14

- Mejoras.
- Corrección de errores: problema de acceso mediante WSS.
- Mejoras en interfaz gráfica.

## [1.4.0] - 2026-06-14

- Añadida la posibilidad de filtrar por uno o varios namespaces.

## [1.3.0] - 2026-06-14

- Implementados terminales para contenedores.

## [1.2.1] - 2026-06-14

- Mejoras de rendimiento.

## [1.2.0] - 2026-06-14

- Mejoras en interfaz gráfica.

## [1.1.1] - 2026-06-14

- Corregida posición de icono de menú en interfaz para móviles.
- Obtener versión de constante JS.

## [1.1.0] - 2026-06-14

- Añadidos gráficos y analíticas.

## [1.0.1] - 2026-06-14

- Mejoras y corrección de errores.

## [1.0.0] - 2026-06-14

- Mejoras y corrección de errores.

