🚀 Explorador Interactivo de Evolve (Launch Stack Modular)
Este proyecto es una aplicación de una sola página (SPA) diseñada para explicar visual e interactivamente los conceptos fundamentales del Evolve Launch Stack y la arquitectura de los Sovereign Rollups.

El objetivo es educar de forma concisa sobre el "dilema del desarrollador" y la solución que ofrece Evolve en un formato moderno y profesional, adoptando un diseño en modo oscuro (azul oscuro) para mejorar la concentración y la estética.

🛠️ Tecnología
HTML5: Estructura base.

Tailwind CSS: Framework utilizado para todo el diseño, incluyendo la paleta de colores oscuros, responsividad y componentes de UI.

JavaScript Vainilla: Se utiliza para la lógica de interactividad, especialmente para la animación del Flujo de Transacción y la navegación activa.

✨ Características Clave
Diseño en Modo Oscuro: Fondo azul oscuro (bg-slate-900) con acentos en azul claro, optimizado para legibilidad.

Navegación Activa: Barra de navegación lateral fija que resalta la sección activa basada en el scroll (clase .nav-link.active).

Flujo Interactivo de Transacción: Un diagrama de flujo que guía al usuario paso a paso a través del ciclo de vida de una transacción en Evolve, resaltando los componentes del nodo (Executor, Reaper, Aggregator, Submitter, Syncer).

Analogía de Soberanía: Comparación clara entre ser Propietario (Rollup Soberano) e Inquilino (Rollup de Contrato Inteligente).

💻 Instalación y Ejecución Local
Dado que esta es una aplicación de un solo archivo HTML y no tiene dependencias de servidor ni de Node.js, la instalación es trivial:

Clonar el repositorio:

git clone [TU REPO AQUÍ]
cd [nombre-del-repo]

Abrir el archivo:
Simplemente abre el archivo evolve_interactive_explorer.html directamente en tu navegador.

# Ejemplo en Linux/macOS
open evolve_interactive_explorer.html

# Ejemplo en Windows
start evolve_interactive_explorer.html

📄 Estructura de Secciones (Hoja 1)
El contenido está dividido lógicamente para cubrir la propuesta de valor de Evolve:

Evolve: Redefiniendo el Lanzamiento: (Nueva sección principal) Presenta la definición central y los objetivos del Launch Stack.

Dilema del Desarrollador: Contextualiza el problema que Evolve resuelve (crear una L1 vs. usar una L1 existente).

Arquitectura Modular: Explica la delegación de responsabilidades (Ejecución, DA, Consenso, Asentamiento).

Anatomía de un Nodo: Define las funciones de los componentes clave (Executor, Aggregator, etc.).

Flujo de Transacción: La sección interactiva que muestra el ciclo de vida de un bloque.

Soberanía: La analogía del Propietario vs. Inquilino.

Diseñado y desarrollado para el equipo de Evolve.
