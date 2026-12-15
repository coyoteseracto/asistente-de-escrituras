Manual de Implementación Técnica y SOP v2.0 — Sistema Integrado de Asistencia Lectora y Evaluación
Esta actualización integra la arquitectura base documentada en sop.html con las definiciones operativas acordadas: deduplicación criptográfica, fragmentación (chunking) ejecutada por el sistema, motor híbrido (reglas deterministas + cascada de modelos gratuitos en OpenRouter), autenticación web con sistema de puntajes, Discord sin servidor persistente (serverless) y gobernanza para un equipo de tres roles.

1. Visión, Alcance (Scope) y Objetivos
El sistema dota al semillero de escritura de una infraestructura autónoma que automatiza la extracción, clasificación y consulta de figuras literarias y estructuras sintácticas, separando el análisis de obras de referencia de la evaluación privada de ejercicios de los participantes.

Incluido en el prototipo (v1):

Análisis no destructivo sobre párrafos inmutables: Los textos originales permanecen intactos; las figuras detectadas se almacenan como capas de coordenadas superpuestas que pueden consultarse de forma independiente sin consumir tokens en cada búsqueda.

Ingesta con deduplicación real: Verificación automática mediante huella digital SHA-256 del texto normalizado y búsqueda difusa de autor/título antes de ejecutar análisis.

Fragmentación (chunking) sistémica: División automática de textos largos en párrafos o escenas ejecutada por el servidor intermediario (Worker), sin intervención manual del usuario.

Extracción híbrida y cascada de modelos abiertos: Combinación de reglas sintácticas deterministas para conteos exactos y una cascada de modelos gratuitos (:free) en OpenRouter para recursos estilísticos y narrativos, evitando censura literaria y caídas por saturación.

Evaluación y puntaje en Web y Discord: Inicio de sesión en la web (Cloudflare Pages) y comandos en Discord para validar borradores propios, recibir retroalimentación inmediata y acumular puntaje.

Fuera de alcance en v1:

Entrenamiento o ajuste fino (fine-tuning) de modelos propios.

Carga masiva de libros completos de cientos de páginas en una sola operación.

Pasarelas de pago integradas dentro de la aplicación.

2. Activos y Cuentas Necesarias
Supabase (Plan Free): Base de datos PostgreSQL (pgvector + pg_trgm), autenticación de usuarios y políticas de seguridad por fila (Row Level Security).

OpenRouter (Cuenta con llave API): Acceso unificado a múltiples modelos gratuitos (:free) configurados en cascada.

Cloudflare (Plan Free): Alojamiento de la aplicación web (Cloudflare Pages), ejecución del proxy de seguridad y lógica de negocio (Cloudflare Workers) y tareas programadas (Cron Triggers).

Discord Developer Portal: Aplicación registrada con Interactions Endpoint URL apuntando al Cloudflare Worker (sin servidor de bots encendido 24/7).

Repositorio GitHub: Control de versiones centralizado para despliegue continuo (CI/CD) y sincronización entre los tres integrantes del equipo.

Catálogo Editorial y Corpus Semilla: Lista inicial de 6 a 10 figuras/estructuras con criterios explícitos de validación (ejemplos válidos e inválidos) y cuentos cortos de prueba.

3. Arquitectura y Flujo de Datos (Tres Capas Aisladas)
Ningún cliente (navegador o Discord) tiene acceso directo a la base de datos ni a las llaves de OpenRouter.

Plaintext
                       [ESTUDIANTES Y EQUIPO EDITORIAL]
                                      │
              ┌───────────────────────┴───────────────────────┐
              ▼                                               ▼
  [App 1: Web en Cloudflare Pages]             [App 2: Comandos Discord]
  - Login / Perfil y Puntajes                  - /buscar y /validar
  - Formulario de Ingesta y Explorador         - Webhook HTTP (Sin bot 24/7)
              │                                               │
              └───────────────────────┬───────────────────────┘
                                      ▼
                ┌───────────────────────────────────────────┐
                │   CLOUDFLARE WORKER (PROXY Y ORQUESTADOR) │
                │ - Normalización + Hash SHA-256 (Dedup)    │
                │ - Chunking automático del sistema (\n\n)  │
                │ - Motor sintáctico determinista (conteos) │
                │ - Cascada OpenRouter (:free) + JSON check │
                │ - Cron Trigger cada 5 días (Keep-Alive)   │
                └─────────────────────┬─────────────────────┘
                                      │
              ┌───────────────────────┴───────────────────────┐
              ▼                                               ▼
  [SUPABASE (POSTGRES + RLS + AUTH)]             [OPENROUTER API (CASCADA)]
  - user_profiles (auth + discord + score)       - Modelo 1 (:free) -> Primario
  - authors & works (content_hash UNIQUE)        - Modelo 2 (:free) -> Respaldo 1
  - chunks (raw_text inmutable)                  - Modelo 3 (:free) -> Respaldo 2
  - literary_figures (matched_substring)
  - student_submissions (privado por RLS)

    
4. Árbol de Directorios del Repositorio
Se actualiza la estructura previa para trasladar el chunking al Worker y reemplazar el bot persistente por un manejador serverless de interacciones:

Plaintext
/
├── supabase/
│   └── migrations/
│       ├── 20261015_initial_schema.sql          <-- Esquema base v1
│       └── 20261215_v2_dedup_auth_scores.sql    <-- Hash SHA-256, perfiles, puntajes y RLS
├── worker/
│   ├── src/
│   │   ├── index.js                             <-- Enrutador principal y Cron Keep-Alive
│   │   ├── chunker.js                           <-- Normalización, SHA-256 y chunking sistémico
│   │   ├── syntax_rules.js                      <-- Reglas deterministas de conteo sintáctico
│   │   ├── openrouter.js                        <-- Cascada de modelos :free y validación JSON
│   │   ├── supabase.js                          <-- Cliente DB con Service Role
│   │   └── discord.js                           <-- Verificación Ed25519 y Deferred Responses
│   └── wrangler.toml                            <-- Configuración de Worker, secretos y Cron
├── app-web/
│   ├── index.html                               <-- Interfaz de biblioteca, ingesta y ejercicios
│   └── js/
│       ├── auth.js                              <-- Gestión de sesión con Supabase Auth
│       ├── api.js                               <-- Comunicación con Cloudflare Worker
│       └── highlighter.js                       <-- Resaltado dinámico (<mark>) sobre raw_text
├── sop.html                                     <-- Documentación maestra actualizada
├── .env.example                                 <-- Plantilla de variables de entorno
└── README.md                                    <-- Guía rápida de despliegue y roles


5. Esquema Relacional de Base de Datos (Supabase)
Ubicación: /supabase/migrations/20261215_v2_dedup_auth_scores.sql

SQL
CREATE EXTENSION IF NOT EXISTS vector;
CREATE EXTENSION IF NOT EXISTS pg_trgm;

-- 1. Perfiles de Usuarios (Unifica Web Auth, Discord y Puntaje)
CREATE TABLE user_profiles (
    id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
    discord_id TEXT UNIQUE,
    display_name TEXT NOT NULL,
    role TEXT CHECK (role IN ('admin', 'editor', 'student')) NOT NULL DEFAULT 'student',
    total_score INT NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 2. Tabla de Autores
CREATE TABLE authors (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT UNIQUE NOT NULL
);

-- 3. Tabla de Obras con Deduplicación Criptográfica
CREATE TABLE works (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    author_id UUID NOT NULL REFERENCES authors(id) ON DELETE CASCADE,
    title TEXT NOT NULL,
    content_hash TEXT UNIQUE NOT NULL, -- SHA-256 del texto completo normalizado
    entity_type TEXT CHECK (entity_type IN ('canonical', 'student')) NOT NULL DEFAULT 'canonical',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(author_id, title)
);

CREATE INDEX idx_works_title_trgm ON works USING gin (title gin_trgm_ops);
CREATE INDEX idx_authors_name_trgm ON authors USING gin (name gin_trgm_ops);

-- 4. Bloques Inmutables (Fragmentación Sistémica)
CREATE TABLE chunks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    work_id UUID NOT NULL REFERENCES works(id) ON DELETE CASCADE,
    sequence_order INT NOT NULL,
    raw_text TEXT NOT NULL,
    embedding VECTOR(768)
);

-- 5. Anotaciones Estilísticas y Sintácticas (Capas Superpuestas)
CREATE TABLE literary_figures (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    chunk_id UUID NOT NULL REFERENCES chunks(id) ON DELETE CASCADE,
    figure_type TEXT NOT NULL,
    detection_source TEXT CHECK (detection_source IN ('deterministic_rule', 'llm_cascade')) NOT NULL,
    matched_substring TEXT NOT NULL,
    explanation TEXT NOT NULL
);

-- 6. Entregas de Estudiantes (Privadas mediante RLS)
CREATE TABLE student_submissions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES user_profiles(id) ON DELETE CASCADE,
    student_discord_id TEXT,
    exercise_target TEXT NOT NULL,
    submitted_text TEXT NOT NULL,
    fulfilled BOOLEAN NOT NULL,
    points_awarded INT NOT NULL DEFAULT 0,
    analysis_json JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Políticas de Seguridad por Fila (RLS)
ALTER TABLE user_profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE student_submissions ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Usuarios ven su propio perfil"
    ON user_profiles FOR SELECT USING (auth.uid() = id);

CREATE POLICY "Estudiantes ven solo sus propias entregas"
    ON student_submissions FOR SELECT USING (auth.uid() = user_id);
6. Motor Híbrido, Cascada OpenRouter y Contrato JSON
Ubicación: /worker/src/syntax_rules.js y /worker/src/openrouter.js

Pre-procesamiento Sintáctico Determinista (syntax_rules.js): Antes de consultar un LLM, el Worker evalúa reglas exactas de conteo (cantidad de oraciones coordinadas/subordinadas por párrafo, signos de puntuación, extensión) para evitar errores aritméticos propios de los modelos de lenguaje.

Cascada de Modelos Gratuitos (openrouter.js): Para figuras semánticas y narrativas (estilo indirecto libre, anáfora, metáfora, diálogo interno/externo), el Worker itera sobre una lista ordenada de modelos :free. Si el modelo activo responde con error HTTP 429 (límite de tasa), 503 (saturación) o excede el tiempo de espera, la petición pasa automáticamente al siguiente modelo de la lista.

Validación Estricta de Subcadenas: Dado que varios modelos :free presentan inconsistencias con json_schema estricto, el Worker solicita salida JSON (response_format: { type: "json_object" }), valida la estructura en JavaScript y verifica mediante raw_text.includes(matched_substring) que cada cita exista literalmente antes de guardarla en Supabase.

JSON
{
  "figures": [
    {
      "figure_type": "estilo_indirecto_libre",
      "matched_substring": "Cadena extraída literalmente del raw_text sin modificaciones.",
      "explanation": "Justificación técnica breve de por qué cumple el criterio editorial."
    }
  ]
}
7. Standard Operating Procedures (SOP-01 a SOP-07)
SOP-01 — Ingesta, Deduplicación Real y Chunking Sistémico:

El usuario envía Autor, Título y texto completo desde el formulario web.

El Worker normaliza el texto (minúsculas, colapso de espacios y saltos de línea redundantes) y calcula su huella SHA-256.

El Worker consulta works por content_hash y ejecuta búsqueda difusa (pg_trgm) sobre autor y título. Si existe coincidencia, bloquea el reprocesamiento y devuelve los nodos ya almacenados.

Si la obra es nueva, chunker.js divide automáticamente el texto por párrafos/escenas (\n\n) y almacena los bloques inmutables en chunks.

SOP-02 — Extracción Híbrida Una Sola Vez:

El Worker ejecuta primero syntax_rules.js sobre cada fragmento para registrar hallazgos de conteo exacto (deterministic_rule).

Posteriormente envía cada fragmento a la cascada de OpenRouter (llm_cascade) con las definiciones del catálogo editorial.

Los resultados validados se insertan en literary_figures. Las consultas futuras nunca vuelven a invocar OpenRouter.

SOP-03 — Visualización y Resaltado Dinámico:

El usuario filtra por obra o figura literaria en Cloudflare Pages.

El Worker retorna los fragmentos (raw_text) y sus etiquetas asociadas, sanitizando identificadores internos.

highlighter.js envuelve dinámicamente cada matched_substring con etiquetas <mark> sin alterar el texto base.

SOP-04 — Evaluación de Ejercicios, Puntajes y Discord Serverless:

Un participante envía su borrador desde la web (autenticado) o desde Discord mediante /validar.

En Discord, el Worker responde en menos de 3 segundos con un estado diferido (Deferred Response, tipo 5), ejecuta el motor híbrido y publica el veredicto en el webhook de seguimiento.

Si fulfilled es verdadero, se registra la entrega en student_submissions y se incrementa total_score en user_profiles.

SOP-05 — Gobernanza de Equipo de Tres Roles y CI/CD:

Rol 1 (Arquitectura, Worker y Base de Datos): Mantiene el esquema SQL mediante migraciones (supabase db push), la cascada de OpenRouter y las reglas deterministas.

Rol 2 (Integraciones, Bots y Despliegue): Gestiona la configuración de Cloudflare Pages/Workers, secretos (wrangler secret put) y comandos de Discord.

Rol 3 (Curaduría Editorial): Define y audita las fichas de criterios de cada figura literaria y selecciona el corpus de referencia antes de su incorporación al código.

SOP-06 — Seguridad, Privacidad RLS y Derechos de Autor:

Las llaves de API residen exclusivamente en los secretos encriptados de Cloudflare Workers.

Las políticas RLS garantizan que cada estudiante consulte únicamente sus propios borradores y puntajes.

La biblioteca limita el acceso mediante cuentas autorizadas del semillero y exhibe fragmentos acotados acompañados de su referencia bibliográfica.

SOP-07 — Continuidad Operativa (Keep-Alive):

Un Cron Trigger configurado en wrangler.toml ejecuta una consulta mínima de lectura cada 5 días contra Supabase para evitar la suspensión automática del plan gratuito tras 7 días de inactividad.

8. Escalabilidad
El sistema operará a costo $0 mientras el volumen diario de análisis nuevos o validaciones de ejercicios no supere las 50 solicitudes de la cuota gratuita sin saldo en OpenRouter; al abrir el semillero con un aporte simbólico de los participantes, una recarga única de $10 USD en OpenRouter elevará el límite gratuito a 1,000 solicitudes diarias (manteniendo el saldo intacto mientras se utilicen modelos :free), y únicamente si la latencia o saturación en horas de sesión exige prioridad garantizada se enrutará la cascada hacia modelos económicos de pago (menos de $2 USD/mes por cada 1,000 cuentos cortos procesados) o se activará Supabase Pro ($25 USD/mes) cuando se requieran respaldos diarios automáticos.

Pasos Restantes e Insumos Requeridos
Para continuar con la ejecución técnica del proyecto, los pasos pendientes y archivos asociados son:

Actualización del archivo fuente sop.html: Trasladar esta especificación v2.0 al archivo HTML del repositorio (sop.html o docs/sop.html).

Migración SQL en Supabase (supabase/migrations/20261215_v2_dedup_auth_scores.sql): Crear las tablas user_profiles, índices pg_trgm, restricción content_hash en works y políticas RLS.

Implementación del Cloudflare Worker (worker/src/chunker.js, worker/src/syntax_rules.js, worker/src/openrouter.js, worker/src/discord.js, worker/wrangler.toml): Programar la deduplicación SHA-256, fragmentación sistémica, cascada de modelos :free, manejador de Discord y Cron Trigger.

Actualización de la Interfaz Web (app-web/index.html, app-web/js/auth.js, app-web/js/api.js): Incorporar inicio de sesión, visualización de puntaje y conexión con los nuevos endpoints del Worker (retirando ingest.js del cliente).

Archivos requeridos de usted para el siguiente paso:

Si desea generar primero el archivo sop.html completo actualizado sin alterar los estilos visuales ni la estructura DOM que ya utiliza su sitio, comparta el código fuente actual de sop.html.

Si desea avanzar directamente con la base de datos o el Worker, comparta los archivos existentes en su repositorio (20261015_initial_schema.sql, worker/src/index.js o worker/src/openrouter.js) junto con la lista de figuras literarias iniciales definidas por el equipo editorial.
