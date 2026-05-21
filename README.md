# QACohorte2026

🌲 Cypress QA Automation — Learning Path

Technology with Purpose · by Santex

Repositorio de aprendizaje para dominar QA Automation usando Cypress, siguiendo el enfoque de Technology with Purpose de Santex: código con intención, calidad desde el primer commit.

📌 ¿Qué vas a encontrar acá?
Una colección progresiva de ejercicios, ejemplos y proyectos de práctica en Cypress, ordenados para que cualquier persona que quiera iniciarse o profundizar en QA Automation tenga una guía clara.

🗂️ Estructura del repositorio
cypress-qa-learning/
│
├── 01-fundamentos/
│   ├── primeros-pasos.cy.js        # Instalación, configuración, primer test
│   ├── selectores.cy.js            # cy.get, cy.contains, cy.find
│   └── assertions.cy.js            # should, expect, assert
│
├── 02-interacciones/
│   ├── formularios.cy.js           # click, type, select, check
│   ├── navegacion.cy.js            # visit, go back/forward, URL assertions
│   └── upload-files.cy.js          # Manejo de archivos
│
├── 03-red-y-api/
│   ├── intercept.cy.js             # cy.intercept, mocks y stubs
│   ├── request.cy.js               # cy.request para API testing
│   └── fixtures/                   # Datos de prueba (JSON)
│
├── 04-patrones-avanzados/
│   ├── page-objects/               # Patrón Page Object Model (POM)
│   ├── custom-commands.js          # Comandos reutilizables
│   └── hooks.cy.js                 # before, beforeEach, after, afterEach
│
├── 05-ci-cd/
│   ├── github-actions.yml          # Pipeline de CI con Cypress
│   └── cypress.config.js           # Configuración para entornos
│
└── cypress/
    ├── e2e/                        # Tests end-to-end
    ├── fixtures/                   # Datos mock
    ├── support/
    │   ├── commands.js             # Comandos globales
    │   └── e2e.js                  # Setup global
    └── screenshots/ & videos/      # Evidencia de ejecución

🚀 Primeros pasos
Requisitos

Node.js >= 18.x
npm o yarn

Instalación
bash# Cloná el repo
git clone https://github.com/tu-usuario/cypress-qa-learning.git
cd cypress-qa-learning

# Instalá dependencias
npm install

# Abrí Cypress en modo interactivo
npx cypress open

# O corré todos los tests headless
npx cypress run

🧪 Temas cubiertos
MóduloTemaEstado01Fundamentos: selectores, assertions, comandos básicos✅02Interacciones: clicks, formularios, navegación✅03Red y API: cy.intercept, cy.request, fixtures🔄 En progreso04Patrones avanzados: POM, custom commands, hooks🔄 En progreso05CI/CD: integración con GitHub Actions📅 Próximamente06Reportes: Allure, Mochawesome📅 Próximamente

💡 Conceptos clave de QA Automation
¿Por qué Cypress?

Ejecución en el navegador real (no WebDriver)
Recarga automática en desarrollo
Time travel debugging con capturas de estado
Intercepción de red nativa
Excelente documentación y comunidad

Buenas prácticas aplicadas

Arrange → Act → Assert: estructura clara en cada test
Selectores robustos: preferencia por data-cy attributes
Tests independientes: cada test puede correr solo
No mockear lo que no hace falta: usar datos reales cuando es posible
Page Object Model: abstracción de la UI para tests mantenibles

El enfoque Santex: Technology with Purpose
Escribir tests no es solo "hacer que pase el pipeline". Es documentar el comportamiento esperado del sistema, proteger la experiencia del usuario y habilitar al equipo a moverse rápido con confianza.

"Quality is not an act, it is a habit." — Aristotle


📚 Recursos recomendados

📖 Documentación oficial de Cypress
🎓 Cypress Real World App
🧠 Testing Trophy — Kent C. Dodds
🏢 Santex — Technology with Purpose


🤝 Contribuciones
¿Encontraste algo para mejorar? ¿Querés agregar un módulo?

Hacé un fork del repo
Creá tu branch: git checkout -b feat/nuevo-modulo
Commiteá tus cambios: git commit -m 'feat: agrego módulo de accesibilidad'
Pusheá: git push origin feat/nuevo-modulo
Abrí un Pull Request 🚀


📄 Licencia
MIT — libre para usar, modificar y compartir.

<div align="center">
  <sub>Hecho con 💚 · <strong>Technology with Purpose</strong> by Santex</sub>
</div>
