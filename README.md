# Manual de Implementación Técnica y SOP — Semillero de Escritura

## Sistema Integrado de Asistencia Lectora y Evaluación

Documentación Maestra, Arquitectura de Datos y Standard Operating Procedure (SOP)

---

## 1. Visión, Alcance y Objetivos del Proyecto

Este sistema dota al semillero de escritura de una infraestructura técnica autónoma que automatiza la extracción, clasificación y consulta de figuras literarias y estructuras gramaticales, separando el análisis de obras de referencia de la evaluación privada de ejercicios de los participantes.

### Alcance funcional del sistema

* **Biblioteca de análisis no destructivo:** Los textos de referencia cargados en el sistema permanecen inmutables. Los hallazgos morfosintácticos y estilísticos se almacenan como capas de coordenadas superpuestas que se consultan de forma independiente sin consumir cuota de inteligencia artificial en cada búsqueda.
* **Ingesta con deduplicación criptográfica:** Antes de analizar un texto, el sistema normaliza su contenido, calcula su huella digital SHA-256 y realiza búsqueda difusa sobre autor y título para impedir cargas duplicadas.
* **Fragmentación (*chunking*) sistémica:** La división de textos largos en bloques manejables (párrafos o escenas) se ejecuta automáticamente en el servidor intermediario sin intervención manual del usuario.
* **Extracción híbrida de doble motor:** Combina un motor de procesamiento de lenguaje natural (`spaCy`) para análisis morfológico y desambiguación sintáctica exacta con una cascada de modelos abiertos en `OpenRouter` para figuras semánticas, retóricas y narrativas.
* **Evaluación y puntaje en Web y Discord:** Los participantes disponen de una interfaz web con inicio de sesión y comandos en Discord para enviar borradores propios, verificar el cumplimiento de consignas estilísticas o gramaticales y acumular puntaje.

---

## 2. Experiencia del Usuario: qué ven las semillas

Los participantes del semillero interactúan con el sistema a través de dos canales sincronizados con el mismo perfil y puntaje:

### En la página web (Cloudflare Pages)

* **Inicio de sesión y perfil personal:** Acceso con cuenta propia para consultar el historial de ejercicios enviados, las devoluciones obtenidas y el puntaje acumulado.
* **Explorador de biblioteca con resaltado dinámico:** Buscador por autor, obra o figura literaria/estructura gramatical que muestra los párrafos originales con las citas detectadas resaltadas visualmente (`<mark>`) y acompañadas de su explicación técnica.
* **Formulario de ingesta de textos:** Interfaz para cargar cuentos o textos de referencia (indicando autor, título y texto completo) con verificación automática de duplicados antes del procesamiento.
* **Zona de validación de ejercicios:** Espacio privado donde cada semilla pega un borrador propio, selecciona la figura o restricción gramatical a practicar y recibe una verificación inmediata de cumplimiento.

### En el servidor de Discord

* **Comando `/buscar`:** Permite consultar desde cualquier canal ejemplos reales de una figura literaria o estructura sintáctica almacenados en la biblioteca, mostrando el fragmento exacto y su referencia bibliográfica.
* **Comando `/validar`:** Permite enviar un párrafo de ejercicio directamente en Discord indicando la consigna buscada; el sistema responde con el veredicto (`Cumple` / `No cumple`), la justificación técnica y la actualización del puntaje del participante.

---

## 3. Activos, Cuentas y Límites Operativos (Plan Gratuito)

Para operar el sistema a costo **$0/mes** durante el piloto de 20 participantes se requieren las siguientes cuentas y activos:

* **Cloudflare (Plan Free — Proxy, Orquestación y Web):**
  * **Cloudflare Pages:** Alojamiento de la aplicación web con ancho de banda ilimitado, hasta 500 compilaciones (*builds*) por mes, 20,000 archivos por sitio y límite de 25 MiB por archivo.
  * **Cloudflare Workers:** Capa de seguridad y enrutamiento con hasta 100,000 peticiones diarias y 10 ms de tiempo de CPU por invocación (las esperas de red hacia servicios externos no consumen tiempo de CPU).
* **Render (Plan Free — Microservicio Morfosintáctico en Python Nativo):**
  * **Despliegue y recursos:** Ejecuta directamente un entorno Python nativo (`requirements.txt` + `main.py`, sin Docker) con 512 MB de RAM, 0.1 vCPU y 750 horas de instancia gratuitas por mes calendario por espacio de trabajo, suficientes para mantener un servicio activo las 24 horas durante un mes completo de 31 días (744 horas).
  * **Suspensión y continuidad:** El servicio entra en reposo tras 15 minutos de inactividad y requiere entre 50 y 60 segundos para reactivarse; este reposo se evita mediante una tarea programada (*Cron Trigger*) de Cloudflare cada 12 minutos.
* **Supabase (Plan Free — Base de Datos y Autenticación):**
  * **Recursos y cuota:** Incluye base de datos PostgreSQL de 500 MB (con soporte para `pgvector` y `pg_trgm`), hasta 2 proyectos activos y 50,000 usuarios activos mensuales (MAU).
  * **Suspensión y continuidad:** El proyecto se pausa automáticamente tras 7 días de inactividad y no incluye respaldos automáticos; la actividad continua se garantiza mediante el mismo *Cron Trigger* de Cloudflare junto con exportaciones periódicas manuales.
* **OpenRouter (Cuenta API — Cascada de Modelos `:free`):**
  * **Recursos y cuota:** Acceso unificado a múltiples modelos abiertos con sufijo `:free` bajo un límite de 20 solicitudes por minuto (RPM) y 50 solicitudes por día (RPD) en cuentas sin saldo.
  * **Resiliencia:** El Worker enruta las peticiones en cascada entre varios modelos `:free` para absorber saturaciones individuales y valida el formato JSON de salida.
* **Discord Developer Portal:**
  * Aplicación configurada mediante **Interactions Endpoint URL** apuntando directamente al Cloudflare Worker para ejecutar comandos diagonal (`/buscar`, `/validar`) sin mantener un servidor de bots encendido de forma permanente.
* **Repositorio GitHub y Activos Editoriales:**
  * Repositorio centralizado para despliegue continuo (*CI/CD*), acompañado del catálogo inicial de 6 a 10 figuras literarias con sus criterios operativos y el corpus semilla de cuentos cortos.

---

## 4. Arquitectura y Flujo de Datos

El sistema opera bajo una arquitectura de capas aisladas. Ningún cliente (navegador web o Discord) tiene acceso directo a la base de datos ni a las llaves de API.

```text
                       [ESTUDIANTES Y EQUIPO EDITORIAL]
                                      |
              +-----------------------+-----------------------+
              v                                               v
  [App 1: Web en Cloudflare Pages]             [App 2: Comandos Discord]
  - Inicio de sesion y puntajes                - /buscar y /validar
  - Ingesta y explorador de figuras            - Interactions HTTP (Serverless)
              |                                               |
              +-----------------------+-----------------------+
                                      v
                +-------------------------------------------+
                |   CLOUDFLARE WORKER (PROXY Y ORQUESTADOR) |
                | - Normalizacion + Hash SHA-256 (Dedup)    |
                | - Chunking automatico del sistema (\n\n)  |
                | - Orquestacion hibrida (spaCy + LLM)      |
                | - Cron Trigger cada 12 min (Keep-Alive)   |
                +-----+---------------+---------------+-----+
                      |               |               |
        +-------------+               |               +-------------+
        v                             v                             v
[RENDER: PYTHON NATIVO]     [SUPABASE: POSTGRES]         [OPENROUTER: CASCADA]
- FastAPI + spaCy           - user_profiles + scores     - Modelo 1 (:free)
- es_core_news_sm           - authors & works (SHA-256)  - Modelo 2 (:free)
- Morfologia (POS/Lemas)    - chunks (raw_text)          - Modelo 3 (:free)
- Dependencias sintacticas  - literary_figures           - Figuras semanticas
                            - student_submissions (RLS)
```

---

## 5. Árbol de Directorios del Repositorio

El código fuente se organiza bajo la siguiente estructura para facilitar el trabajo colaborativo y los despliegues automatizados:

```text
/
├── supabase/
│   └── schema.sql                               <-- Esquema completo de tablas, índices y RLS
├── nlp-service/
│   ├── main.py                                  <-- API FastAPI con spaCy (es_core_news_sm)
│   └── requirements.txt                         <-- Dependencias Python (fastapi, uvicorn, spacy y modelo .whl)
├── worker/
│   ├── src/
│   │   ├── index.js                             <-- Enrutador principal y Cron Trigger (12 min)
│   │   ├── chunker.js                           <-- Normalización, SHA-256 y chunking sistémico
│   │   ├── nlp_client.js                        <-- Cliente HTTP hacia Render (spaCy)
│   │   ├── openrouter.js                        <-- Cascada de modelos :free y validación JSON
│   │   ├── supabase.js                          <-- Conector DB mediante Service Role
│   │   └── discord.js                           <-- Verificación Ed25519 y Deferred Responses
│   └── wrangler.toml                            <-- Configuración de Worker, secretos y Cron
├── app-web/
│   ├── index.html                               <-- Interfaz de biblioteca, ingesta y ejercicios
│   └── js/
│       ├── auth.js                              <-- Gestión de sesión con Supabase Auth
│       ├── api.js                               <-- Comunicación con Cloudflare Worker
│       └── highlighter.js                       <-- Resaltado dinámico (<mark>) sobre raw_text
├── sop.html                                     <-- Versión web de la documentación maestra
├── .env.example                                 <-- Plantilla de variables de entorno
└── README.md                                    <-- Documentación maestra y guía del proyecto
```

---

## 6. Esquema Relacional de Base de Datos (Supabase)

**Ubicación:** `/supabase/schema.sql`

```sql
CREATE EXTENSION IF NOT EXISTS vector;
CREATE EXTENSION IF NOT EXISTS pg_trgm;

-- 1. Perfiles de Usuarios (Unifica Web Auth, Discord y Puntajes)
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

-- 5. Anotaciones Morfosintácticas y Estilísticas (Capas Superpuestas)
CREATE TABLE literary_figures (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    chunk_id UUID NOT NULL REFERENCES chunks(id) ON DELETE CASCADE,
    figure_type TEXT NOT NULL,
    detection_source TEXT CHECK (detection_source IN ('spacy_nlp', 'llm_cascade')) NOT NULL,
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
```

---

## 7. Contratos de Intercambio JSON

### A. Microservicio Morfosintáctico (`nlp-service/main.py`)

Ejecuta `spaCy` (`es_core_news_sm`, ~12 MB en disco y ~200 MB en RAM bajo un único proceso `uvicorn main:app --host 0.0.0.0 --port $PORT --workers 1`) para resolver etiquetado POS, lematización, tiempos verbales y árboles de dependencias sintácticas (subordinadas `acl`/`advcl`/`ccomp`, coordinadas verbales `conj` y elipsis `orphan`).

* **Endpoints:** `GET /health` (verificación de estado), `POST /parse` (extracción en obras) y `POST /validate` (auditoría de consignas gramaticales en ejercicios).
* **Respuesta estándar (`POST /parse`):**

```json
{
  "figures": [
    {
      "figure_type": "subordinada_adverbial",
      "detection_source": "spacy_nlp",
      "matched_substring": "cuando cayó la tarde sobre el patio",
      "explanation": "Cláusula subordinada adverbial (advcl) dependiente del verbo principal."
    }
  ],
  "morph_summary": {
    "sentence_count": 3,
    "subordinate_clauses": 2,
    "coordinated_verbs": 1,
    "verb_tenses": ["Imp", "Past"]
  }
}
```

### B. Cascada Semántica (`worker/src/openrouter.js`)

El Worker consulta secuencialmente la lista de modelos `:free` en OpenRouter para figuras semánticas o retóricas (estilo indirecto libre, metáfora, anáfora, ironía) y verifica mediante `raw_text.includes(matched_substring)` que cada cita exista literalmente antes de persistirla en Supabase:

```json
{
  "figures": [
    {
      "figure_type": "estilo_indirecto_libre",
      "detection_source": "llm_cascade",
      "matched_substring": "Cadena extraída literalmente del raw_text sin alteraciones.",
      "explanation": "Justificación técnica breve acorde al criterio editorial."
    }
  ]
}
```

---

## 8. Standard Operating Procedures (SOP-01 a SOP-07)

* **SOP-01 — Ingesta, Deduplicación Real y Chunking Sistémico:**
  1. El usuario envía Autor, Título y texto completo desde el formulario web.
  2. El Worker normaliza el texto (minúsculas y colapso de espacios redundantes) y calcula su huella SHA-256.
  3. El Worker verifica en Supabase si existe el `content_hash` o una coincidencia difusa (`pg_trgm`) de autor y título. Si existe, detiene el reprocesamiento y devuelve los nodos almacenados.
  4. Si la obra es nueva, `chunker.js` divide automáticamente el texto por párrafos o escenas (`\n\n`) y almacena los bloques inmutables en `chunks`.
* **SOP-02 — Extracción Híbrida Una Sola Vez:**
  1. El Worker envía cada bloque a `POST /parse` del microservicio `spaCy` en Render para registrar hallazgos morfológicos y sintácticos (`spacy_nlp`).
  2. El Worker envía el mismo bloque a la cascada de modelos `:free` en OpenRouter para extraer figuras semánticas y narrativas (`llm_cascade`).
  3. Todas las etiquetas validadas se insertan en `literary_figures`. Las consultas posteriores leen directamente desde PostgreSQL sin consumir cuota de inferencia.
* **SOP-03 — Visualización y Resaltado Dinámico:**
  1. El usuario filtra por obra, autor o figura literaria en la aplicación web.
  2. El Worker obtiene los bloques `raw_text` y sus anotaciones asociadas desde Supabase, sanitizando identificadores internos.
  3. `highlighter.js` ubica cada `matched_substring` sobre el texto original y lo envuelve dinámicamente con etiquetas `<mark>` para aplicar estilos visuales por categoría.
* **SOP-04 — Evaluación de Ejercicios, Puntajes y Discord Serverless:**
  1. El participante envía su borrador desde la web (autenticado) o desde Discord mediante `/validar`.
  2. En Discord, el Worker responde en menos de 3 segundos con un estado diferido (*Deferred Response*, tipo 5), ejecuta la validación híbrida (`spaCy` para restricciones gramaticales y `OpenRouter` para restricciones estilísticas) y publica el resultado mediante el *webhook* de seguimiento.
  3. Cuando `fulfilled` es verdadero, el Worker registra la entrega en `student_submissions` y suma los puntos correspondientes en `user_profiles.total_score`.
* **SOP-05 — Gobernanza del Equipo de Tres Roles y CI/CD:**
  1. **Rol 1 (Arquitectura, Base de Datos y Motor NLP):** Administra el esquema SQL en Supabase (`supabase/schema.sql`), el servicio Python `spaCy` en Render y la cascada de OpenRouter.
  2. **Rol 2 (Integraciones, Bots y Despliegue):** Gestiona Cloudflare Pages/Workers, la configuración de secretos (`wrangler secret put`) y los comandos diagonal en Discord.
  3. **Rol 3 (Curaduría Editorial):** Define y audita las fichas de criterios de cada figura literaria y selecciona el corpus de referencia antes de su incorporación al repositorio.
* **SOP-06 — Seguridad, Privacidad RLS y Derechos de Autor:**
  1. Las credenciales de Supabase, OpenRouter y el token Bearer del servicio `spaCy` residen exclusivamente en los secretos encriptados de Cloudflare Workers.
  2. Las políticas RLS aseguran que cada participante visualice únicamente sus propios borradores y puntajes.
  3. La biblioteca restringe el acceso mediante cuentas autorizadas del semillero y presenta fragmentos acotados acompañados de la referencia bibliográfica de cada obra.
* **SOP-07 — Continuidad Operativa (Keep-Alive):**
  1. Un *Cron Trigger* configurado cada 12 minutos (`*/12 * * * *`) en `wrangler.toml` ejecuta una petición `GET /health` al microservicio de Render (evitando su suspensión tras 15 minutos de inactividad dentro de las 750 horas mensuales gratuitas) y una lectura mínima en Supabase (evitando su pausa tras 7 días sin tráfico).

---

## 9. Escalabilidad y Sostenibilidad del Piloto

El sistema opera a costo **$0/mes** durante el piloto de 20 participantes mientras el volumen diario de textos nuevos y validaciones semánticas se mantenga dentro de las 50 solicitudes diarias gratuitas de OpenRouter (apoyado por el microservicio `spaCy`, que resuelve localmente las validaciones puramente gramaticales sin consumir cuota de LLM). Al abrir el semillero con un aporte simbólico de los estudiantes, una recarga única de **$10 USD** en OpenRouter elevará el límite gratuito a **1,000 solicitudes diarias** manteniendo el saldo intacto mientras se utilicen modelos `:free`; si el crecimiento exige mayor concurrencia o disponibilidad dedicada, la cascada podrá apuntar a modelos económicos de pago (menos de **$2 USD/mes** por cada 1,000 cuentos cortos procesados), actualizar el servicio web de Render a instancia continua (**$7 USD/mes**) y activar Supabase Pro (**$25 USD/mes**) para copias de seguridad diarias automáticas.
