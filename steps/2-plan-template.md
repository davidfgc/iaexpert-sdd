# Plan: [NOMBRE DE LA FUNCIONALIDAD]
**Spec de Referencia**: [Resumen corto o nombre del Spec]

## Contexto Técnico (Stack)
* **Lenguaje/Framework**: [El stack que proporcionaste]
* **Base de Datos**: [La BBDD que proporcionaste]
* **Consideraciones**: [Otras notas de tu contexto]

## Decisiones de Diseño Técnico
1. **[Decisión Clave 1]**: [Ej: "Se creará un nuevo endpoint API (REST) en `/articles/{id}/like`"].
2. **[Decisión Clave 2]**: [Ej: "Se usará un método `PUT` para 'like' y `DELETE` para 'unlike' (o un solo `POST` que haga toggle)"].
3. **[Decisión Clave 3]**: [Ej: "Se añadirá una nueva tabla `article_likes` con `user_id` y `article_id` como clave primaria compuesta para garantizar un solo 'me gusta' por usuario"].
4. **[Decisión Clave 4]**: [Ej: "En el frontend, el estado del 'me gusta' se manejará con un hook de React (useLike) que hará la petición de forma optimista"].

## Estructura de Archivos Propuesta
<!--
Lista de archivos nuevos o modificados.
Usa esto como un mapa para las tareas.
-->
/src
│
├── /api
│ └── /routes
│ └── articles.py <-- MODIFICADO (añadir endpoint)
│
├── /core
│ └── like_service.py <-- NUEVO (lógica de negocio)
│
├── /models
│ └── like_model.py <-- NUEVO (definición de la tabla)
│
│
└── /frontend
├── /components
│ └── LikeButton.tsx <-- NUEVO (componente de UI)
└── /hooks
└── useLike.ts <-- NUEVO (hook de lógica)