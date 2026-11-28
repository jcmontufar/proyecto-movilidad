# Stack tecnológico y selección

**Proyecto:** proyecto-movilidad · **BATCH:** 00.4.1 · **Versión:** v1.0-RC2 candidata a aprobación
**Fecha:** 27 de noviembre de 2026 (Guatemala). Fuentes: TRANSFERENCIA-BATCH-00.md y prototipo.pdf. No implementado; criterios y metas no son pruebas ejecutadas.

Monolito modular evolutivo NestJS/Node/TypeScript, DDD, arquitectura hexagonal en dominios complejos, contratos internos sin ciclos, eventos persistentes y Transactional Outbox en misma transacción de negocio. API REST stateless, instancias replicables y balanceador; workers independientes, Docker, adaptadores externos. PostgreSQL centralizado con PostGIS, contexto municipal, índices compuestos/geoespaciales. Operaciones de adjudicación y reserva/cobro de comisión atómicas; efectos secundarios asíncronos, consumidores idempotentes, reintentos y reconciliación. Supabase Auth, Storage, Realtime. No base independiente por municipio inicialmente. Segmentación municipal para solicitudes y canales privados por servicio, usuario, flotilla; autorización en backend y políticas de acceso. Redis, réplicas, particiones, GPS especializado y Realtime alternativo solo según mediciones. Finanzas y viajes permanecen juntos mientras sea útil la consistencia transaccional. No imponer Kafka/Kubernetes/microservicios desde piloto. Dominios: Identity & Access, Territory, Fleet Management, Driver Operations, Marketplace, Service Operations, Location, Pricing, Finance, Communication, Trust & Safety, Analytics. 28 módulos funcionales no implican 28 servicios independientes.

Stack aprobado explícitamente: React Native + Expo compiladas Android/iOS (cliente y conductor), Next.js + React + PWA cliente, NestJS + Node + TypeScript, Supabase (PostgreSQL/PostGIS/Auth/Storage/Realtime), pnpm/Turborepo; Google Maps Platform condicionado a cobertura, Recurrente condicionado a aprobación comercial. Complementos propuestos/consolidados: Tailwind, shadcn/ui, Expo Router, React Native Maps, Expo Location/Task Manager, REST/OpenAPI, Zod, Prisma (validar integración geoespacial), Expo Notifications/FCM/APNs, GitHub/Actions, Vitest, Playwright, Maestro, EAS Build, Vercel web, contenedor administrado backend (proveedor pendiente), pg-boss candidato, Twilio candidato SMS, Recharts, ESLint/Prettier. No inventar versiones de dependencias. Monorepo: apps/api, apps/worker, apps/web, apps/mobile-client, apps/mobile-driver; packages/database, contracts, events, validation, api-client, observability, shared (domain también fue propuesto en estructura inicial). Definir estructura final en BATCH 01.

RA-001 a RA-022 de la propuesta arquitectónica aprobada: monolito modular evolutivo; dominios; API stateless; escalado horizontal; contratos internos; sin ciclos; PostgreSQL fuente financiera; eventos persistentes; tareas asíncronas separadas; contexto municipal; índices territoriales/geoespaciales; extracción progresiva; adaptadores; Docker; idempotencia; observabilidad; pruebas carga/concurrencia; independencia proveedor; recuperación fallos; habilitar municipios/servicios sin cambiar código; límites de recursos por municipio; reemplazabilidad Realtime. Redactar verificaciones sin afirmar capacidad demostrada.

## Precedencia técnica

El backend Next.js sugerido por prototipo.pdf p. 4 queda sustituido por NestJS (DEC-052). No copiar el stack SCCVI ni asumir versiones por similitud con otros proyectos. PostgreSQL/PostGIS reemplaza la elección relacional/no relacional pendiente del PDF (DEC-001). Vercel web y complementos son propuestas consolidadas, no aprobación del proveedor backend.

## Validaciones previas

Integración geoespacial del ORM; restricciones de GPS y builds reales; autorización de Realtime; cobertura local Google Maps; condiciones de pasarela para saldo y transferencias. Evaluar puertos/adaptadores antes de ligar dominio a SDK. No instalar dependencias ni generar monorepo en este BATCH.


## Revisión de impacto BATCH 00.4.1

Stack, candidatos y arquitectura conservados. Esta revisión solo actualiza identificación documental y referencias de verificación; no elige ORM, versión, hosting, cola o proveedor adicional. Estrategia tarifaria DEC-089 permanece sin cambios.

