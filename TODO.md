# TODO — speclab

Testbed de spec-driven development (SDD) con IA.

> ⚠️ Este repo **será público** en algún momento. No comitear secretos/credenciales desde el primer commit — el historial viaja con el repo.

## Definición
- [ ] Concretar el enfoque de SDD a testear (¿spec-kit de GitHub? ¿EARS de Kiro? ¿flujo propio constitution→spec→plan→tasks?).
- [ ] Definir el/los experimentos: qué se quiere validar (¿que specs EARS+Gherkin producen mejor código de agentes? ¿trazabilidad requisito→test→tarea?).

## Estructura
- [ ] Montar la estructura de SDD elegida (constitution / spec / plan / tasks).
- [ ] Escribir specs de prueba usando la skill `sdd-requirements` del workspace (EARS para requisitos + Given/When/Then para criterios de aceptación).
- [ ] Definir cómo se mide el resultado (¿los agentes downstream ejecutan la spec sin re-preguntar?).

## Notas
- Apoyarse en el agente `sdd-expert` y la skill `sdd-requirements`.
- Repo público (previsto) — máximo cuidado con secretos.
