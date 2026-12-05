# Línea Base LB-01 y Políticas de Gobernanza - Grupo 07

**Curso:** Análisis de Sistemas (AS-2026) — Semana 14  
**Proyecto:** Sistema de Gestión Académica (Academia Ciencias - Tacna)  
**Integrantes:** José Luis Chambi Copari, Elvis Juan Yana Cayo, Pablo Fernando Vilca Vera  

## 1. Línea Base LB-01
- **Duración total:** 85 días hábiles, con reserva centralizada única `RES-01` de 8 días (sin sumar exposiciones ni porcentajes arbitrarios a las duraciones individuales).
- **Elementos controlados (`EC-xx`):** `EC-01` (Catálogo v1.1 / SRS / Fichas PT-xx), `EC-02` (Cronograma Base y Pasadas CPM), `EC-03` (WBS), `EC-04` (Cronograma Base en Sheets/Gantt), `EC-05` (Registro de Riesgos ISO 16085).

## 2. Política de Ramas Git
- **`main`:** Rama principal protegida. Prohibido hacer `push` directo; todo cambio ingresa mediante *Pull Request* con revisión y aprobación de al menos 1 integrante distinto al autor.
- **Ramas temáticas por paquete (`feature/PT-xx-...` o `fix/PT-xx-...`):**
  - `feature/PT-09-interfaz-turnos`
  - `feature/PT-09-transaccion-aforo`
  - `feature/PT-09-stress-tests`
  - `feature/PT-10-upload-vouchers`
  - `feature/PT-10-carnet-qr`
  - `feature/PT-10-api-whatsapp`
  - `feature/PT-10-conciliacion-ui`
  - `feature/PT-13-auditoria-29110`
  - `feature/PT-13-transferencia-ds`

## 3. Estándar de Commits y Control de Cambios
- **Formato de commit:** `<tipo>(<PT-xx>): <descripción imperativa concisa>`, usando tipos como `feat`, `fix`, `docs` o `test`.
- **Solicitudes de cambio (`SC-xx`):** Toda modificación sobre elementos en línea base requiere registro formal (`SC-xx`) y aprobación del rol correspondiente (Coordinación para cronograma `LB-01`; Custodia del Catálogo para requisitos `EC-01`).
```[cite: 7, 8, 9, 10, 11, 12, 13, 14, 29, 30, 31, 32]
