# Flutter: de los fundamentos a la práctica de proyectos - Listados de código

[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Deutsch](README.de.md) | Español

## Sobre este libro

«Flutter: de los fundamentos a la práctica de proyectos» es un tutorial de desarrollo multiplataforma con Flutter, escrito con la línea base estable actual como referencia y orientado a la práctica de ingeniería: basado en Flutter 3.4x stable + Dart 3, cubre características generacionales como el tema predeterminado Material 3, el motor de renderizado predeterminado Impeller y records/patterns, y llena de frente un vacío de versiones de unos 3-4 años en el contenido sobre Flutter en chino. El libro adopta «todo es un Widget + las restricciones fluyen hacia abajo + UI=f(state)» como modelo mental central; parte de una preparación previa de Dart, sigue la línea principal de ingeniería de gestión de estado, navegación, red y pruebas, y termina con la práctica de proyectos para Android y Web en dos repositorios de ejemplo reales con etiquetas congeladas. El texto principal no fija números de parche concretos: la referencia de versión sigue la medición real del pubspec congelado de los repositorios de ejemplo, y la deriva de versiones se documenta en el apéndice.

El libro consta de 32 capítulos en cuatro volúmenes: el volumen 1, Fundamentos, construye el modelo mental de Flutter (preparación del entorno, modelo de Widget, Material 3, renderizado de listas); el volumen 2, Avanzado, cubre ciclo de vida, principios de diseño y diseño de componentes (restricciones que fluyen hacia abajo, concurrencia asíncrona, animación y control de rendimiento); el volumen 3, Capacidades integrales, cubre enrutamiento, datos, estado y aseguramiento de la calidad (go_router, dio, Riverpod y la decisión de selección entre cuatro opciones, pruebas en tres capas y puertas de CI); y el volumen 4, Práctica de proyectos, pasa de la ingeniería multiplataforma a dos proyectos reales ejecutables (canales de plataforma, compilación y publicación, integración con el backend, migración desde versiones antiguas, con la entrega de dos clientes Flutter: el sistema de gestión de laboratorio y la plataforma de identidad SaaS multiinquilino y multiaplicación). Basta con la sintaxis básica de cualquier lenguaje de programación y saber usar la línea de comandos para empezar a leer; los ingenieros nativos de Android/iOS pueden entrar por la comparación de opciones multiplataforma del capítulo 20, y los ingenieros de frontend/backend por los capítulos 13 y 15.

## Características del libro

**Primera, línea base de versión fijada y código ejecutable.** Todos los ejemplos están escritos y probados sobre Flutter 3.4x stable + Dart 3, y la referencia de versión sigue los registros de bloqueo de los repositorios de ejemplo; características generacionales como Material 3, Impeller y records/patterns están todas incluidas en el texto principal: el código que aprendes funciona en el SDK actual, no es un libro de historia.

**Segunda, dos repositorios de ejemplo reales recorren todo el libro; la meta no es una herramienta de demostración.** Los 8 capítulos de casos del volumen 4 aterrizan en dos repositorios de nivel empresarial con etiquetas congeladas y pruebas en verde: el cliente del sistema de gestión de laboratorio (inicio de sesión nativo, guardia de sesión 401, CRUD de órdenes de recepción de muestras, motor de procesos de siete etapas) y el cliente de la plataforma de identidad SaaS multiinquilino y multiaplicación (multiinquilinato, cadena de autorización RBAC, integración de aplicaciones OAuth, regresión de CI y publicación en producción). Basta con arrancarlo según el README para que funcione en Android y Web, sin API Key de terceros.

**Tercera, orientación a decisiones: cada elección tiene fundamento.** Las cuatro opciones de gestión de estado (setState/InheritedWidget/Riverpod/Bloc) responden a la misma pregunta en paralelo y producen una tabla de decisión de selección con una nueva dimensión de amigabilidad con la IA; la comparación multiplataforma Flutter/React Native/KMP también se obtiene de mediciones reales: «qué opción en qué escenario» es el criterio que el libro entrena una y otra vez.

**Cuarta, un código para varias plataformas, de extremo a extremo.** Diferencias entre Android/iOS/Web, canales de plataforma, flavors para múltiples entornos, internacionalización l10n, publicación firmada y despliegue por CI se cubren en una sola parada; la cadena de producción de los repositorios de ejemplo —«regresión de CI → release web → contenedor estático Docker → despliegue en VPS»— se presenta completa en el libro.

**Quinta, cada capítulo orientado a entregables, con fallos deliberados en la enseñanza.** El criterio para dar por terminado un capítulo es si lograste construir por tu cuenta el resultado ejecutable de ese capítulo; para los accidentes frecuentes (desajuste de estado sin key, fugas de memoria por olvidar dispose, carreras asíncronas tras destruir un componente) hay secciones de «fallo deliberado»: primero reproducir con tus propias manos, luego corregir con tus propias manos; así las trampas se pisan en el libro y no en tu proyecto.

**Sexta, cadena de frontend y backend de nivel empresarial guiada por contratos.** Contrato TypeSpec → cliente generado por dart-dio → interceptor de inyección de token → guardia de sesión 401: esta cadena real de integración se presenta completa en el capítulo 22 y en los dos repositorios de ejemplo, alineada con los mismos repositorios de backend; es aguas profundas de ingeniería que los tutoriales de Flutter del mercado rara vez cubren.

## Repositorios de ejemplo

| Repositorio | Descripción |
| :--- | :--- |
| lab-management-system-flutter @ v0.2.1-20261011 | Cliente Flutter del sistema de gestión de laboratorio de ingeniería civil (puerto de desarrollo web 5208), proyecto transversal de los capítulos 24-27: inicio de sesión nativo y guardia de sesión 401, CRUD de órdenes de recepción de muestras, motor de procesos de siete etapas, pruebas y entrega |
| saas-identity-platform-flutter @ v0.2.2-20261010 | Cliente Flutter de la plataforma de identidad SaaS multiinquilino y multiaplicación (puerto de desarrollo web 5108), proyecto transversal de los capítulos 28-31: arquitectura SaaS y multiinquilinato, autorización de roles y menús, gestión de miembros e integración de aplicaciones, aceptación de integración y publicación en producción |

> Los repositorios de ejemplo que acompañan al libro son proyectos reales e independientes, todos publicados con etiquetas congeladas y anclados a los capítulos del manuscrito; tras clonar, cambia a la etiqueta correspondiente y sigue capítulo a capítulo; las direcciones de los repositorios se anuncian junto con los recursos adicionales del libro.

## Sobre los listados de código

Todos los listados de código del libro están recopilados en este directorio y corresponden a los bloques de título "代码清单 N-M" (Listado N-M) del manuscrito.

### Entorno de ejecución

```bash
# Instalación y autocomprobación del Flutter SDK (todas las mediciones del libro se anclan a Flutter 3.47.6 stable + Dart 3.13.5; el capítulo 2 incluye una sección dedicada a la preparación del entorno)
flutter doctor    # Objetivo: todo en verde
flutter --version
git --version
# Plataformas objetivo: Android + Web (editor: Android Studio o VS Code; el lado web requiere Chrome)
# En redes de China continental se pueden configurar espejos PUB_HOSTED_URL / FLUTTER_STORAGE_BASE_URL (método de configuración en el README del repositorio de ejemplo)
# Volúmenes de casos (capítulos 24-31): tras clonar los dos repositorios de ejemplo, cambia a las etiquetas congeladas (las direcciones de los repositorios se anuncian junto con los recursos adicionales del libro)
git checkout v0.2.1-20261011   # lab-management-system-flutter (capítulos 24-27)
git checkout v0.2.2-20261010   # saas-identity-platform-flutter (capítulos 28-31)
flutter create --platforms=android,web .   # Genera los directorios de plataforma (una vez por repositorio)
flutter pub get
flutter run -d chrome --web-port 5208      # para saas-identity-platform-flutter, usa --web-port 5108
# La dirección de API para la integración con el backend se pasa mediante --dart-define=API_BASE_URL=...; consulta el volumen 4 para el detalle por capítulo
```

### Estructura de directorios

```
src/
├── 代码清单1-* … 代码清单31-*   # Capítulos 1-31, 161 archivos de listado en total (nombre: 代码清单N-M_ 描述.扩展名)
└── extracted_code_manifest.json   # Índice de todos los listados (title/lang/chapter_file/line/extracted_file/source)
```
