# Tasks: [NOMBRE DE LA FUNCIONALIDAD]

## Fase 1: Setup / Fundacional
<!-- Tareas que deben hacerse primero y que bloquean las historias -->
* [ ] **[Setup]** Crear la migración de base de datos para la nueva tabla `article_likes` (según `like_model.py`).
* [ ] **[Setup]** Aplicar la migración a la base de datos.
---

## Fase 2: Historia 1 - [Título de la Historia 1 del Spec] (MVP)
<!-- Tareas específicas para implementar la primera historia -->
* [ ] **[Historia 1 - Backend]** Crear el modelo en `src/models/like_model.py`.
* [ ] **[Historia 1 - Backend]** Implementar la lógica de negocio en `src/core/like_service.py` (funciones `add_like`, `remove_like`, `get_like_count`).
* [ ] **[Historia 1 - Backend]** Añadir el/los endpoint(s) en `src/api/routes/articles.py` que usen el `like_service`.
* [ ] **[Historia 1 - Frontend]** Crear el componente visual `LikeButton.tsx` en `src/frontend/components/`.
* [ ] **[Historia 1 - Frontend]** Crear el hook `useLike.ts` en `src/frontend/hooks/` que llame a la API.
* [ ] **[Historia 1 - Frontend]** Integrar `LikeButton.tsx` en la página del artículo.
---

## Fase 3: Historia 2 - [Título de la Historia 2 del Spec]
* [ ] **[Historia 2]** [Tarea A para la Historia 2...]
* [ ] **[Historia 2]** [Tarea B para la Historia 2...]