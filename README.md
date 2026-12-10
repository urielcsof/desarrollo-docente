# SIAC — Sistema Integral de Asignación y Evaluación Docente

Base de datos y panel académico para el registro de licenciaturas, modalidades, cuatrimestres, asignación de materias, antigüedad y evaluación docente por alumnos y coordinación.

Repositorio: https://github.com/urielcsof/desarrollo-docente

## Qué hace

- **Licenciaturas:** registra licenciaturas con su modalidad y cuatrimestres, y edítalas cuando cambian.
- **Directorio de profesores:** alta, edición y consulta de profesores con sus datos.
- **Asignación de materias:** asigna materias a profesores y consulta la carga académica en una cuadrícula.
- **Planes curriculares:** registra y edita los planes de estudio por licenciatura.
- **Evaluación docente:** evalúa a los profesores desde la mirada de los alumnos y de la coordinación.
- **Antigüedad:** lleva el registro de antigüedad de cada docente.
- **Métricas y analítica:** indicadores y gráficas para leer la operación académica.
- **Inicio de sesión y usuarios:** acceso con usuario y gestión de usuarios del sistema.
- **Administración de la base de datos:** respaldo y gestión de los datos guardados.
- **Datos de ejemplo:** incluye datos iniciales para empezar a usarlo de inmediato.
- **Datos en local:** la información se guarda en el equipo, sin servidores externos.

## Stack

- React 19 + TypeScript
- Vite 8
- Tailwind CSS 4
- Google Gen AI SDK (`@google/genai`)
- Express (servidor)

## Instalación y uso

Requisitos: Node.js 20 o superior.

```bash
git clone https://github.com/urielcsof/desarrollo-docente.git
cd desarrollo-docente
npm install
```

Para las funciones con IA, crea un archivo `.env` a partir del ejemplo y agrega tu clave de Gemini:

```bash
cp .env.example .env
# GEMINI_API_KEY=tu_clave
```

Para arrancar en desarrollo:

```bash
npm run dev
```

La app queda disponible en `http://localhost:3000`.

Otros comandos:

```bash
npm run build    # compila la app para producción
npm run preview  # sirve la compilación local
npm run lint     # revisa tipos con TypeScript
```

## Estructura del proyecto

```text
desarrollo-docente/
├── src/
│   ├── App.tsx
│   ├── main.tsx
│   ├── components/      # Cuadrícula académica, directorio de profesores,
│   │                    # asignación, planes curriculares, evaluación,
│   │                    # métricas, login y gestión de usuarios
│   ├── data/            # Datos iniciales de ejemplo
│   ├── services/        # Almacenamiento local
│   ├── types/
│   └── utils/
├── index.html
├── package.json
├── vite.config.ts
└── .env.example
```

## Autor

Uriel Chávez Sánchez — https://github.com/urielcsof
