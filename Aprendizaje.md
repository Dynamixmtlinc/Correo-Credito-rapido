# Aprendizaje — Approbations de Factures

> Documento vivo de la skill `/aprendizaje`. Acumula todas las preguntas técnicas y sus
> respuestas hasta dominar el problema y resolverlo sin fallos.
>
> **Estados de pregunta:** ❓ Abierta · 🔎 Investigando · ✅ Resuelta · ⏸ Bloqueada (espera al usuario)

## Objetivo / necesidad

**Objetivo 1 — ✅ LOGRADO el 2026-07-19.** Verificar y dejar funcionando el login con
Microsoft Entra ID en producción. Causa: `UntrustedHost`; fix: `AUTH_TRUST_HOST=true`.
Login humano confirmado por el usuario.

**Objetivo 2 — 🔄 EN CURSO desde el 2026-07-19.** Dos piezas ligadas:
  1. **Procesar los correos** que llegan al buzón `admin@dynamixmtl.com` enviados por
     `acostasalcedo.d@csdm.qc.ca`, para que generen facturas en el sistema.
  2. **Página de respuesta para aprobador externo**: una ruta a la que un usuario externo
     (sin cuenta / sin login) pueda entrar mediante un enlace y responder a la factura con
     opciones ya predefinidas (aprobar / rechazar / comentar).

## Rol asumido

- **Objetivo 1:** Ingeniero de identidad Azure / NextAuth v5.
- **Objetivo 2:** **Integrador de sistemas + arquitecto de flujos de aprobación** — el reto es
  el contrato de datos entre los correos reales de SGDI/CSDM y el modelo `Factura`, más el
  diseño de un acceso externo sin sesión que sea seguro.

## Progreso

- **Objetivo 2 — % de información:** 85%
- **Objetivo 1 — % de información:** 100% (cerrado)
- **Resumen del estado actual:** Objetivo 1 cerrado. Objetivo 2: la ingesta **nunca ha corrido**
  (0 suscripciones de Graph, P8) y el parser actual **no sirve** — se escribió contra un formato
  `CLAVE: valor` con prefijo `[FACTURE]` que no existe en la realidad (P9). **Pero los datos sí
  llegan**: están en el PDF adjunto `CertificatCR.pdf`, que es texto extraíble y de plantilla
  estable (P10-bis, corrige mi error inicial). Los documentos viven en SharePoint (P19).
  La página de aprobación externa no existe y es obra nueva (P11).
  **Bloqueantes reales:** los emails de los aprobadores no aparecen en ninguna parte (P21), y
  las 2 muestras disponibles son datos de prueba con campos vacíos (P23).

## Fuentes recibidas / consultadas

- Sondeo HTTP directo a producción (2026-07-19) — evidencia primaria del fallo.
- `gh run list` (2026-07-19) — historial de despliegues; el último éxito es del 2026-07-08.
- `src/lib/auth.ts`, `.github/workflows/azure-deploy.yml`, `deploy_pkg/server.js` (build real).
- `az account list` — la suscripción de este proyecto NO está en la sesión actual del CLI.

## Preguntas y respuestas

### P1 — ¿El login funciona hoy en producción? · ✅ Resuelta
- **Por qué importa:** es el objetivo; todo lo demás depende de la respuesta.
- **Respuesta:** **NO funciona.** Sondeo del 2026-07-19:
  - `GET /` → **200** (la app arranca y sirve).
  - `GET /auth/signin` → **200** (la página de login renderiza).
  - `GET /api/auth/providers` → **500** `{"message":"There was a problem with the server
    configuration..."}`
  - `GET /api/auth/csrf` → **500** (mismo error)
  - `GET /api/auth/session` → **500** (mismo error)
  - `GET /api/auth/signin` → 302
  Que `/api/auth/csrf` falle es determinante: ese endpoint no toca Entra ID, solo necesita la
  configuración base de NextAuth. El fallo es **anterior a cualquier interacción con Azure AD**.

### P2 — ¿El código con el fix de `AUTH_SECRET` llegó realmente a producción? · ✅ Resuelta
- **Por qué importa:** si el último commit nunca se desplegó, el diagnóstico sería trivial.
- **Respuesta:** Sí llegó. `gh run list` muestra el run del commit `144fd89`
  ("ajouter AUTH_SECRET explicite") **completado con éxito** el 2026-07-08T23:25Z. Por tanto el
  código desplegado ya lee `AUTH_SECRET ?? NEXTAUTH_SECRET` y **sigue fallando** → el problema
  es que la variable no existe en runtime, o hay una segunda causa.

### P3 — ¿Está `trustHost` configurado? · ✅ Resuelta (y es sospechoso principal)
- **Por qué importa:** NextAuth v5 fuera de Vercel exige confiar explícitamente en el host.
  Detrás del proxy de App Service, sin esto lanza `UntrustedHost`, que se presenta al cliente
  con **exactamente** el mensaje genérico de "server configuration" que estamos viendo.
- **Respuesta:** **No está.** `grep` de `trustHost` / `AUTH_TRUST_HOST` / `AUTH_URL` sobre
  `src/` y `.github/` no devuelve ninguna coincidencia. `auth.ts` no pasa `trustHost: true` y
  el workflow no define `AUTH_TRUST_HOST`. → **Hipótesis H1**, fix de código.

### P4 — ¿El workflow inyecta las variables de entorno al App Service? · ✅ Resuelta
- **Por qué importa:** si el CI no las pone y nadie las puso a mano, NextAuth arranca sin
  secreto ni credenciales y falla exactamente así.
- **Respuesta:** **No las inyecta.** El workflow define `NEXTAUTH_URL` **solo en el step de
  build** (paso 5), lo cual afecta al build de Next pero **no persiste como app setting del
  App Service**. No hay ningún `az webapp config appsettings set` en el pipeline, y por diseño
  se eliminaron los secrets de GitHub ("aucun secret GitHub requis", commit `7b12d3a`).
  → Las variables **deben existir manualmente** en el App Service. **Hipótesis H2**.
  - Efecto colateral confirmado: `NEXTAUTH_URL` tampoco existe en runtime, así que
    `POST /api/webhook/suscripcion` devolvería "NEXTAUTH_URL non configurée" y los enlaces de
    los correos de aprobación (`aprobar/route.ts:90`) saldrían con URL vacía.

### P5 — ¿Qué app settings tiene hoy el App Service `cr-dynamixmtl`? · ✅ Resuelta
- **Por qué importa:** distingue H1 de H2 y es la comprobación definitiva.
- **Respuesta:** (tras `az login` del usuario al tenant dynamixmtl, 2026-07-19). El recurso vive
  en el resource group **`rg-creditrapide`**, no en `rg-approbations-factures`: es un App
  Service **reutilizado de otro proyecto** (Credit Rapide). Estado de las variables:
  - `AUTH_SECRET` → **AUSENTE**, pero `NEXTAUTH_SECRET` presente (44 chars) y el código hace
    fallback → **el secreto sí llega**. H2 refutada en su parte principal.
  - `AZURE_AD_CLIENT_ID` (36), `AZURE_AD_CLIENT_SECRET` (40), `AZURE_AD_TENANT_ID`
    (`0f0db576-…`, coincide con el workflow), `WEBHOOK_SECRET` (40) → todas presentes.
  - `NEXTAUTH_URL` = `https://cr-dynamixmtl.azurewebsites.net` → **correcta**. (Es decir: sí
    existe en runtime, contra lo que supuse en P4; alguien la puso a mano.)
  - `DATABASE_URL` → apunta a **Railway** (`acela.proxy.rlwy.net:27865`, db `railway`), **no a
    Azure Postgres**. Contradice `GUIA_DESPLIEGUE.md`. Registrado en `MEMORIA.md`.

### P6 — ¿Qué dice el log del servidor? · ✅ Resuelta — CAUSA RAÍZ
- **Por qué importa:** el mensaje HTTP es deliberadamente genérico; el log del App Service trae
  el error real de NextAuth y cierra el diagnóstico sin adivinar.
- **Respuesta:** Capturado en vivo (`az webapp log tail` mientras se golpeaba `/api/auth/csrf`
  12 veces, 2026-07-19T21:30Z). El error, repetido en cada request:

  ```
  [auth][error] UntrustedHost: Host must be trusted. URL was:
  https://cr-dynamixmtl.azurewebsites.net/api/auth/csrf
  https://errors.authjs.dev#untrustedhost
      at /home/site/wwwroot/.next/server/chunks/842.js:404:54187
  ```

  **H1 confirmada al 100%.** No tenía nada que ver con el secreto ni con Entra ID: NextAuth v5
  fuera de Vercel exige declarar la confianza en el host, y detrás del proxy de App Service la
  cabecera `Host` no se acepta por defecto. Los 4 commits de julio atacaron la causa
  equivocada.
- **Fix aplicado:** `trustHost: true` en `src/lib/auth.ts` (2026-07-19). `tsc --noEmit` exit 0.
  **Pendiente de desplegar y revalidar.**

### P7 — ¿El redirect URI registrado en Entra ID coincide con el dominio real? · ✅ Resuelta
- **Respuesta (2026-07-19):** Sí, coincide exacto. App registration `app-facturacion`
  (`ab66ed5f-06b6-4402-91ea-eb211e88be0f`), `signInAudience: AzureADMyOrg`, redirect URI
  `https://cr-dynamixmtl.azurewebsites.net/api/auth/callback/microsoft-entra-id` — idéntico al
  `callbackUrl` que expone `/api/auth/providers`. No hubo `AADSTS50011`. Login humano
  confirmado por el usuario.

<!-- contexto original de la pregunta -->

- **Por qué importa:** aunque se arreglen H1/H2, si el registro de la app apunta al dominio de
  la guía (`app-approbations-factures`) y no a `cr-dynamixmtl`, el callback fallará con
  `AADSTS50011` en cuanto el flujo llegue a Entra ID.
- **Respuesta:** pendiente. `GUIA_DESPLIEGUE.md` documenta el redirect URI con el nombre viejo
  `app-approbations-factures.azurewebsites.net`, pero el App Service real se llama
  `cr-dynamixmtl`. **Discrepancia a verificar.**

## Decisiones de diseño / arquitectura

- El diagnóstico se hace **de fuera hacia dentro**: sondeo HTTP (hecho) → app settings → logs →
  flujo OIDC completo en navegador. No tocar código hasta confirmar la causa con el log.
- `AUTH_TRUST_HOST` / `trustHost: true` es necesario en App Service **independientemente** de
  cuál resulte ser la causa: es correctitud, no parche. Se aplicará igual.
- Las variables de entorno se gestionarán como **app settings del App Service**, no como
  secrets de GitHub, para no romper el diseño OIDC sin secretos ya adoptado.

## Plan de solución

1. **(Bloqueante)** `az login` contra el tenant `0f0db576-…` para recuperar acceso al recurso.
2. Leer `az webapp config appsettings list` → confirmar si faltan `AUTH_SECRET`,
   `AZURE_AD_*`, `NEXTAUTH_URL`, `DATABASE_URL`.
3. Leer el log real (`az webapp log tail`) mientras se golpea `/api/auth/csrf` → nombre exacto
   del error de NextAuth.
4. Aplicar el fix según el error: `trustHost: true` en `auth.ts` (H1) y/o poblar los app
   settings (H2).
5. Verificar el redirect URI en el registro de Entra ID contra `cr-dynamixmtl` (P7).
6. **Validación final end-to-end**: `/api/auth/csrf` → 200 con token, y login real en navegador
   hasta ver la sesión creada y la galería de facturas cargando.

## Riesgos y cómo se mitigan

- **Reiniciar el App Service tras cambiar app settings**: Azure lo hace solo, pero hay que
  esperar a que el contenedor levante antes de re-sondear, o se lee un falso negativo.
- **Arreglar solo H2 y no H1**: quedaría fallando por `UntrustedHost` y parecería que el fix no
  sirvió. Por eso se aplican ambos y luego se valida.
- **Secretos**: nunca copiar valores de app settings a este archivo ni a `MEMORIA.md`; solo se
  registra si la variable existe o no.
- **Tenant equivocado**: el proyecto vive en dynamixmtl, no en CSDM. No confundir credenciales
  entre ambos al hacer login.

---

# Objetivo 2 — Ingesta de correos + página de aprobación externa

## Hallazgos de la investigación (2026-07-19)

### P8 — ¿Está viva la ingesta de correos? · ✅ Resuelta
- **Por qué importa:** es la premisa del objetivo.
- **Respuesta:** **NO.** Consulta a Graph `/subscriptions` con el token app-only:
  **0 suscripciones activas**. El webhook nunca se ha activado (o expiró: las suscripciones de
  correo de Graph duran ~3 días). Ningún correo se ha procesado jamás.
- **Consecuencia crítica:** las suscripciones de Graph son **push solo para correo NUEVO**.
  Aunque se cree la suscripción hoy, **los correos que ya están en el buzón NO se procesarán**.
  Hace falta un mecanismo aparte de *backfill* que recorra el inbox existente.

### P9 — ¿El formato real de los correos coincide con lo que el parser espera? · ✅ Resuelta — BLOQUEANTE
- **Por qué importa:** determina si "procesar los correos" es configurar algo o reescribir.
- **Respuesta:** **No coinciden en absoluto.** Ni un solo correo real pasaría el parser.

  **Lo que `email-parser.ts` espera:** asunto con prefijo `[FACTURE]` y cuerpo con campos
  `CLAVE: valor` — `FACTURE:`, `PROJET:`, `ECOLE:`, `FOURNISSEUR:`, `MONTANT:`,
  `DATE_FACTURE:`, más `CP:`, `REGISSEUR:`, etc. con los **emails** de los aprobadores.

  **Lo que llega de verdad** (3 correos de acostasalcedo en el buzón, leídos vía Graph):

  | Fecha | Asunto | Adjunto |
  |---|---|---|
  | 2026-07-08 | `SRM_Projet 150 / . / CR08-07_31477 ,Crédit Rapide` | `CertificatCR.pdf` |
  | 2026-06-22 | `SRM_Projet 500 / . / 21junCR_30895 ,Crédit Rapide` | `CertificatCR.pdf` |
  | 2026-05-29 | `CreditRapide` | (ninguno) |

  Son **notificaciones generadas por SGDI**, en prosa francesa, con una tabla de flujo de
  aprobación (rol, nombre, fecha, comentario, estado) y un enlace "Cliquer ici" a los
  documentos. **Ningún campo `CLAVE: valor`. Ningún prefijo `[FACTURE]`.**

  Además, el filtro `subject.startsWith("[FACTURE]")` descarta los 3 correos **antes incluso**
  de intentar parsearlos: fallarían en silencio, sin avisar a nadie.

### P10 — ¿Los datos que exige el modelo `Factura` están en el correo? · ✅ Resuelta — BLOQUEANTE
- **Por qué importa:** si el dato no viene, no hay parser que lo invente.
- **Respuesta:** **Faltan campos obligatorios.**
  - *Sí* está: `srmProjet` (150 / 500), `nombreFactura` (`CR08-07_31477`), nombres de los
    aprobadores y sus fechas/estados, el PDF.
  - **NO está:** `montant`, `fournisseur`, `ecole`, `dateFacture` — **los cuatro obligatorios**
    en el parser y en el schema. Tampoco los **emails** de los aprobadores (solo nombres:
    "Recuerda Maximilien", "Acosta Salcedo Deyby De Jesus").
  - Candidatos para obtenerlos: el PDF `CertificatCR.pdf` adjunto, o el enlace "Cliquer ici"
    (SGDI, `SGDI_BASE_URL`, solo alcanzable desde el servidor).
  - **Sin resolver de dónde salen esos 4 campos + los emails, la ingesta no se puede construir.**

### P11 — ¿Existe ya alguna página de acceso externo sin login? · ✅ Resuelta
- **Por qué importa:** define si el objetivo 2.2 es extender o construir de cero.
- **Respuesta:** **No existe nada.** Se construye de cero.
  - Páginas actuales: `/`, `/auth/signin`, `/auth/error`, `/facturas/nouvelle`,
    `/facturas/[id]/modifier`. **No hay ruta pública ni tokenizada.**
  - No hay modelo de token de acceso en `schema.prisma` ni middleware.
  - `POST /api/facturas/[id]/aprobar` identifica al aprobador **por el email de la sesión**
    (`session.user.email` contra `cpEmail`/`regisseurEmail`/…). Para un externo sin sesión
    **este endpoint no sirve tal cual**: hace falta una vía que identifique al aprobador por
    token en vez de por sesión.

### P12 — Bug encontrado de paso: los enlaces de los correos apuntan a un 404 · ✅ Resuelta
- **Respuesta:** `aprobar/route.ts:90` y el webhook construyen enlaces
  `${appUrl}/facturas/${facturaId}`, pero **esa página no existe** (solo existe
  `/facturas/[id]/modifier`). Todo correo de decisión enviado hasta hoy lleva un enlace roto.

### P13 — ¿Los aprobadores reciben algún aviso hoy? · ✅ Resuelta
- **Respuesta:** **No.** Los únicos correos que salen son: `[ERREUR]` y `[CRÉÉE]` al remitente
  (acostasalcedo), y `[APPROUVÉE]`/`[REFUSÉE]` al `responsableEmail`. **A los aprobadores
  (CP, Régisseur, Coordo, Dir. adj., Dir. gén., COO) nunca se les escribe.** El circuito de
  aprobación depende hoy de que cada uno entre por su cuenta a la app.

## Preguntas abiertas — NECESITAN RESPUESTA DEL USUARIO

### P14 — ¿De dónde salen `montant`, `fournisseur`, `ecole` y `dateFacture`? · ⏸ Bloqueada
Del PDF adjunto, del enlace SGDI, o ¿los completa alguien a mano después? Es **la** decisión
que define toda la arquitectura de la ingesta.

### P15 — ¿Los aprobadores externos tienen cuenta Microsoft de CSDM? · ⏸ Bloqueada
Si la tienen, lo correcto es login normal (ya funciona) en vez de enlaces con token. Si no la
tienen, hace falta el modelo de token firmado + ruta pública.

### P16 — ¿Qué "opciones ya configuradas" debe ver el aprobador externo? · ⏸ Bloqueada
¿Solo Approuver / Refuser + comentario? ¿O también los checks del modelo
(`raisonSocialConforme`, `dixPourcentVerifier`, `fourHomologue`, `paimentRapide`…)?

### P17 — ¿Hay que procesar los 3 correos ya recibidos (backfill)? · ⏸ Bloqueada
El webhook solo dispara con correo nuevo. Si esos 3 deben entrar al sistema, hay que
construir además un proceso de recuperación del histórico.

### P18 — ¿Sigue siendo `acostasalcedo` el único remitente autorizado? · ⏸ Bloqueada
Hoy está hardcodeado en `webhook/correo/route.ts:14`.

---

## ⚠️ CORRECCIÓN a P9/P10 (2026-07-19) — me equivoqué

El usuario corrigió: *"los correos de acostasalcedo SÍ tienen los datos"*. **Tenía razón.**
Mi error: leí **solo el cuerpo** del correo y no abrí el **PDF adjunto**. Los datos están en
`CertificatCR.pdf`. Lo que sigue reemplaza la conclusión de P10.

### P10-bis — ¿Dónde están los datos de la factura? · ✅ Resuelta — EN EL PDF ADJUNTO
`CertificatCR.pdf` es una **"DEMANDE D'APPROBATION DE FACTURE"** con todos los campos.
Verificado en los 2 adjuntos del buzón (2026-07-08 y 2026-06-22).

**Es parseable sin OCR:** metadatos `/Creator (Chromium)` + `/Producer (Skia/PDF m126)` → es un
HTML renderizado a PDF por Chrome headless, con **capa de texto completa**. `pdftotext -layout`
lo extrae limpio y la maquetación es idéntica entre ambos → plantilla estable.

**Contenido (ejemplo real del 2026-07-08):**

| Campo del PDF | Valor | → campo del modelo |
|---|---|---|
| N° DE FACTURE | `CR08-07_31477` | `nombreFactura` |
| MONTANT TOTAL (TAXES INCL.) | `150 $` | `montant` (⚠️ ver nota) |
| MONTANT À PAYER (TAXES INCL.) | `100 $` | ⚠️ **no existe en el schema** |
| DATE DE LA FACTURE | `1 juillet 2026` | `dateFacture` (fecha en francés → parsear) |
| DATE DE LA SAISIE | `8 juillet 2026` | `dateSaisie` |
| PROJET | `150` | `noProjet` |
| AGENT ADMINISTRATIF | `Acosta Salcedo Deyby De Jesus` | `responsableNombre` (nombre, **sin email**) |
| PAIEMENT RAPIDE | `Oui` | `paimentRapide` |
| SRM / FOURNISSEUR HOMOLOGUÉ | `Non` | `fourHomologue` |
| Fournisseur : | `.` (vacío en las muestras) | `fournisseurId` |
| ÉCOLE | (vacío en las muestras) | `ecoleId` |
| INDICE COMPTABLE | (vacío en las muestras) | `indiceComptable` |
| Badge `⚠ EXIGE CRÉDIT` | presente | ⚠️ sin campo equivalente claro |
| CHAÎNE D'APPROBATION | tabla: rol, nombre, fecha, comentario, estado | `historialAprobacion` + `etat*` |

**Cadena de aprobación en las muestras:** `Chargé de projet` (Recuerda Maximilien — "Crédit
Rapide") y `Régisseur` (Acosta Salcedo — "Approuvé") ya resueltos; **`Coordonnateur`,
`Direction adjointe de service` y `Direction de service` vacíos, pendientes.**

### P19 — ¿Dónde están los documentos de la factura? · ✅ Resuelta — SHAREPOINT
El enlace "Accéder au dossier" del PDF (y el "Cliquer ici" del correo) apunta a:
`https://csdma.sharepoint.com/sites/SitedeFacturationPublic/MULTI  APPROBATION PUBLIC/<N° FACTURE>`
Una carpeta de SharePoint **nombrada con el número de factura**. Esto explica por qué
`GUIA_DESPLIEGUE.md` pide los permisos `Sites.ReadWrite.All` y `Files.ReadWrite`, que hasta
ahora no se usaban en el código.

### P20 — ¿Qué papel juega esta app en el circuito? · 🔎 Hipótesis fuerte, a confirmar
Los correos dicen *"vient d'être approuvée…"* y en el PDF los 3 últimos niveles están vacíos.
→ **Hipótesis:** SGDI/SharePoint resuelve `Chargé de projet` + `Régisseur`, y **esta app se
encarga de los niveles restantes** (Coordonnateur → Direction adjointe → Direction de service),
que son precisamente los "usuarios externos" que deben responder por enlace. Encaja con lo que
pidió el usuario. **Confirmar antes de construir.**

## Lo que SIGUE faltando (revisado)

### P21 — Los **emails** de los aprobadores no están en ninguna parte · ⏸ Bloqueada
El PDF y el correo traen **nombres** ("Recuerda Maximilien"), nunca direcciones. Para enviar el
enlace de aprobación hace falta el email. Opciones: (a) directorio interno que mapee nombre →
email, (b) buscarlos en Entra ID vía Graph, (c) que el correo/PDF los incluya en el futuro.
**Sin esto no se puede notificar a nadie.** Es ahora el bloqueante nº 1.

### P22 — `MONTANT TOTAL` vs `MONTANT À PAYER` · ⏸ Bloqueada
El PDF trae dos importes distintos (150 $ / 100 $); el schema solo tiene `montant`.
¿Cuál se usa, o hay que añadir un segundo campo?

### P23 — Las muestras son datos de prueba · ⏸ Bloqueada
`Fournisseur = "."`, `ÉCOLE` e `INDICE COMPTABLE` vacíos, importes redondos. Hace falta **un
correo real con los campos poblados** para confirmar el formato definitivo (sobre todo cómo se
escribe el fournisseur y la école, que hay que casar contra las tablas `Fournisseur` y `Ecole`).

### Nota sobre el asunto del correo
`SRM_Projet 150 / . / CR08-07_31477 ,Crédit Rapide` → patrón
`SRM_Projet <projet> / <fournisseur> / <n° facture> ,<type>`. Sirve de verificación cruzada
contra el PDF, pero **el filtro actual `startsWith("[FACTURE]")` los descarta todos** y hay que
sustituirlo por este patrón real.

---

## Flujo confirmado por el usuario (2026-07-19) — resuelve P14/P15/P16 parcialmente

### P24 — ¿Cómo llega el proveedor a la página y cuándo escribe la app? · ✅ Resuelta
- **Respuesta del usuario (literal):** la app **no envía correos a nadie salvo a acostasalcedo**,
  y **solo cuando el proveedor ya respondió**. El proveedor llega a la página por un correo que
  **acostasalcedo escribe y envía él mismo**, deduciendo la URL: es **siempre la misma ruta base
  + `/{número de factura}`**.

**Flujo definitivo:**

```
1. acostasalcedo ──correo + CertificatCR.pdf──> admin@dynamixmtl.com
2. la app parsea el PDF y crea/actualiza la factura
3. acostasalcedo ──correo con el enlace DEDUCIDO──> proveedor
      (él mismo concatena la ruta base + el nº de factura;
       NO espera a que la app genere ni envíe nada)
4. el proveedor abre la ruta pública, ve la factura y responde
      con las opciones predefinidas
5. la app ──correo con la respuesta──> acostasalcedo   ← ÚNICO correo que emite la app
6. acostasalcedo reenvía al proveedor si corresponde
```

**Consecuencias de diseño (importantes):**
- **No hace falta generar ni almacenar tokens de acceso.** La URL es determinista. Esto elimina
  el bloqueante P21 (los emails de los aprobadores) por completo: la app nunca les escribe.
- La ruta pública se indexa por **`nombreFactura`** (`CR08-07_31477`), **no** por el `id` cuid.
- ⚠️ **`nombreFactura` NO es `@unique` en el schema** (solo `@@index`). Para servir de clave de
  URL **tiene que serlo**, o dos facturas colisionarían en la misma ruta.
- ⚠️ **El proveedor puede llegar ANTES de que la factura exista.** El usuario dijo que
  acostasalcedo "puede enviar un enlace previo a que se genere el enlace desde la app". La
  página debe manejar con elegancia el caso "factura todavía no procesada", no dar un 404 seco.
- ⚠️ **Riesgo aceptado a confirmar:** una URL adivinable significa que cualquiera que conozca o
  deduzca un nº de factura puede ver y responder. Es consecuencia directa del requisito
  (acostasalcedo debe poder construir el enlace sin la app). Mitigaciones posibles **sin romper
  el requisito**: aceptar una sola respuesta por factura, registrar IP/fecha de la respuesta,
  limitar por rate, y no exponer datos sensibles de más en la página. **Planteárselo al usuario.**

## Preguntas que siguen abiertas

### P16-bis — ¿Qué opciones exactas ve el proveedor? · ⏸ Bloqueada
Sigue sin responderse. ¿Approuver / Refuser + comentario? ¿O también los checks
(`raisonSocialConforme`, `dixPourcentVerifier`, `fourHomologue`…)? ¿Puede adjuntar algo?

### P25 — ¿Cuál es la ruta base exacta? · ⏸ Bloqueada
Hay que fijarla y no cambiarla nunca (acostasalcedo la escribe a mano). Propuesta:
`https://cr-dynamixmtl.azurewebsites.net/facture/{nombreFactura}`. Confirmar el segmento.

### P26 — ¿Qué ve el proveedor de la factura? · ⏸ Bloqueada
¿Todos los datos del PDF, o solo un subconjunto? Importa por confidencialidad, dado que la URL
es adivinable.

---

# Objetivo 3 — El primer correo real no generó factura (2026-07-27)

**Necesidad declarada por el usuario:** llegó un correo nuevo de `acostasalcedo` al buzón de
`admin@dynamixmtl.com`, pero en la plataforma **no apareció ninguna línea nueva** con esa
factura, y por tanto tampoco se puede abrir su página pública.

**Rol asumido:** ingeniero de plataforma / *build & runtime* de Next.js en Azure App Service —
el problema resultó no ser de negocio ni de Graph, sino de **empaquetado del bundle**.

## Progreso

- **% de información para el objetivo: 100%** — causa raíz identificada, reproducida y
  corregida; el arreglo está verificado sobre el bundle compilado.

## Fuentes consultadas (2026-07-27)

| Fuente | Qué aportó |
|---|---|
| `gh run list --workflow=renouveler-souscription.yml` | La renovación corrió **OK hoy a las 10:00 UTC**. Descarta suscripción muerta. |
| Graph `/subscriptions` (app-only) | Suscripción `11e745f3-…` **viva**, apunta a nuestro webhook, expira 2026-07-30. |
| Graph `inbox/messages` de `admin@dynamixmtl.com` | El correo **sí llegó**: 2026-07-27T16:53:44Z, de `acostasalcedo.d@csdm.qc.ca`, asunto `SRM_Projet 321 / . / Now2707_31758 ,Crédit Rapide`, `hasAttachments=true`. |
| Graph `sentitems` | La app **respondió en 3 segundos** con `[ERREUR]` + `[ERREUR SYSTÈME]` a acostasalcedo. |
| Cuerpo del `[ERREUR]` | El mensaje exacto del fallo (ver P27). |
| `CertificatCR.pdf` descargado del correo | Parseado en local → **datos perfectos** (ver P28). |
| `node_modules/pdfjs-dist/legacy/build/pdf.mjs` | El mecanismo del *fake worker* y su escotilla de escape (ver P29). |

## Preguntas y respuestas

### P27 — ¿Por qué no se creó la factura? · ✅ Resuelta
- **Por qué importa:** es el primer correo real que atraviesa la suscripción de Graph; sin la
  causa exacta no se puede saber si falla la ingesta, el parser o la base.
- **Respuesta:** **la cadena entera funcionó salvo el último paso.** Graph notificó, el webhook
  se ejecutó, el remitente y el PDF pasaron los filtros, y `parseCertificat()` falló con:

  > `PDF illisible: Setting up fake worker failed: "Cannot find module`
  > `'/home/site/wwwroot/.next/server/chunks/pdf.worker.mjs' imported from`
  > `/home/site/wwwroot/.next/server/chunks/301.js"`

  Es decir: **la ingesta por correo nunca había funcionado en el servidor**. Las 2 facturas
  históricas se cargaron con `scripts/backfill-courriels.mts` ejecutado **en local**, donde
  `pdfjs` se resuelve desde `node_modules` y el worker sí existe. Producción nunca había
  parseado un PDF. (Fuente: cuerpo del correo `[ERREUR]` + `git log`.)

### P28 — ¿El PDF nuevo es parseable, o cambió de formato? · ✅ Resuelta
- **Por qué importa:** si además hubiera cambiado la plantilla, el arreglo del worker no
  bastaría.
- **Respuesta:** **el PDF es perfecto para el parser actual.** Ejecutado `parseCertificat()` en
  local sobre el adjunto real: `ok: true`, `nombreFactura: "Now2707_31758"`, `projet: "321"`,
  `montantTotal: 123`, `montantAPayer: 100`, `dateFacture: 2026-07-15`,
  `dateSaisie: 2026-07-18`, `paiementRapide: true`, `exigeCredit: true`, `dossierUrl` de
  SharePoint, y la cadena de 5 aprobadores con Chargé de projet (Pageau Vincent) y Régisseur
  (Acosta Salcedo) rellenos. Único warning: `Fournisseur absent dans le PDF` (el campo viene
  como `.`, como en las muestras anteriores). (Fuente: ejecución local del parser.)

### P29 — ¿Por qué falta `pdf.worker.mjs` solo en producción? · ✅ Resuelta
- **Por qué importa:** determina si el arreglo es de configuración, de despliegue o de código.
- **Respuesta:** en Node no hay Web Workers, así que `pdfjs` monta siempre un **"fake worker"**
  en el hilo principal — pero para ello **importa igualmente** el módulo del worker:

  ```js
  // pdfjs-dist/legacy/build/pdf.mjs
  if (isNodeJS) { GlobalWorkerOptions.workerSrc ||= "./pdf.worker.mjs"; }
  ...
  const worker = await import(/* webpackIgnore: true */ this.workerSrc);
  ```

  La marca `webpackIgnore` hace que **el bundler no toque ese import**. Tras `next build`,
  `pdf.mjs` acaba dentro de `.next/server/chunks/301.js`, y ese `"./pdf.worker.mjs"` relativo
  pasa a resolverse contra `.next/server/chunks/` — donde no hay ningún worker. En local nunca
  se ve porque el módulo se carga desde `node_modules`. (Fuente: código de `pdf.mjs`.)

### P30 — ¿Cuál es el arreglo correcto? · ✅ Resuelta
- **Por qué importa:** hay tres caminos posibles y solo uno no depende del empaquetado.
- **Respuesta:** `pdfjs` consulta **primero** `globalThis.pdfjsWorker?.WorkerMessageHandler`
  antes de intentar el import dinámico. Basta con rellenarlo con un import **normal** (sin
  `webpackIgnore`), que el bundler sí sigue:

  ```ts
  globalThis.pdfjsWorker = await import("pdfjs-dist/legacy/build/pdf.worker.mjs");
  ```

  Implementado como `precargarWorker()` en `src/lib/certificat-parser.ts`, llamado justo antes
  del primer `getDocument()`. Descartadas las alternativas: `serverExternalPackages:
  ["pdfjs-dist"]` depende de que el *file tracing* de `output: "standalone"` arrastre un
  archivo al que nadie importa estáticamente, y copiar el worker a mano en el workflow es
  frágil ante cualquier cambio de rutas de Next.

  **Verificado sobre el bundle compilado** (no solo por typecheck):
  - `chunks/0.js` → `e.pdfjsWorker || (e.pdfjsWorker = await r.e(159).then(...))`
  - `chunks/159.js` → `var s = globalThis.pdfjsWorker = {}; r.d(s,{WorkerMessageHandler:…})`
  - `chunks/301.js` → `globalThis.pdfjsWorker?.WorkerMessageHandler || null` ← lo encuentra
  - `.next/standalone/.next/server/chunks/159.js` existe ⇒ viaja en el paquete de despliegue.

### P31 — ¿Por qué se enviaron DOS correos de error? · ✅ Resuelta
- **Por qué importa:** `[ERREUR]` y `[ERREUR SYSTÈME]` salieron **en el mismo segundo**
  (16:53:47Z), y el código hace `return` tras el primero — un solo paso por
  `processEmailNotification()` no puede emitir los dos.
- **Hipótesis inicial (descartada):** notificación duplicada de Graph. La descartó el propio
  arreglo: al reprocesar **una sola** notificación salieron `[CRÉÉE]` **y** `[ERREUR SYSTÈME]`
  a la misma hora (17:15:19Z). Un envío correcto no puede producir un error… salvo que el
  error llegue **después** de enviar.
- **Respuesta — es un segundo bug, independiente:** `sendMail` de Graph contesta **202 con el
  cuerpo vacío**, y `graphAppFetch()` solo trataba el **204** como "sin cuerpo":

  ```ts
  if (res.status === 204) return undefined as T;
  return res.json() as Promise<T>;   // ← 202 + cuerpo vacío ⇒ SyntaxError
  ```

  Es decir: **cada `sendAdminEmail()` enviaba el correo y acto seguido lanzaba.** En el webhook
  ese throw cae en el `catch` general → `[ERREUR SYSTÈME]` al remitente detrás de **cada correo
  bueno**. Por eso el patrón se repite en las 4 tandas del día.
  En `facture/[numero]/repondre` y `facturas/[id]/aprobar` el mismo fallo era mudo: llaman con
  `.catch(console.error)`, así que el correo salía y el error solo iba al log.
- **Fix:** decidir por el cuerpo y no por el código de estado —
  `const t = await res.text(); return (t ? JSON.parse(t) : undefined) as T;`
  (Fuente: `sentitems` de Graph + `src/lib/graph-app.ts`.)

### P32 — ¿Por qué llegan dos correos por tanda? · ✅ Resuelta
- **Por qué importa:** parecía otra señal de notificaciones duplicadas.
- **Respuesta:** no lo es. acostasalcedo envía **dos correos seguidos**: uno de asunto
  `prueba de correo a proveedor` **sin adjunto** (17:07:39, 17:09:59) y el del certificat
  **con adjunto** (17:07:41, 17:10:01). El webhook ignora el primero en silencio —
  comportamiento deseado y ya documentado: el mismo remitente manda correos que no son
  facturas. (Fuente: `inbox` de Graph.)

## Plan de solución

1. ✅ Confirmar que el correo llegó y que la suscripción vive → sí a ambas.
2. ✅ Leer el error real que la propia app envió por correo → `fake worker`.
3. ✅ Comprobar que el PDF nuevo parsea bien en local → sí, sin tocar el parser.
4. ✅ Precargar el worker en `globalThis.pdfjsWorker` y verificar sobre el bundle.
5. ✅ Desplegado a producción (commit `ff164e9`, run 30288008054, 2026-07-27T17:14Z).
6. ✅ Reprocesado el mensaje ya recibido reenviando al webhook la misma notificación que manda
   Graph. Resultado: correo `[CRÉÉE] Facture Now2707_31758` y **la página pública
   `/facture/Now2707_31758` sirve la factura completa** (123,00 $, projet 321, cadena de
   aprobadores, formulario de respuesta). Antes decía `pas encore disponible`.
7. ✅ Corregido el segundo bug descubierto al verificar (P31): `graphAppFetch` y el 202 vacío.
   Desplegado (commit `7f4c5cb`, run 30288667879) y **verificado en producción**: al reprocesar
   de nuevo salió `[MISE À JOUR] Facture Now2707_31758` (17:23:14Z) **sin** ningún
   `[ERREUR SYSTÈME]` detrás. Una notificación → un solo correo.

## Riesgos y cómo se mitigan

- **El fallo era invisible para el usuario**: la app avisó por correo a acostasalcedo, no a la
  plataforma ni a nadie del equipo técnico. Mientras no haya un registro de ingestas fallidas
  en la propia app, un error así solo se detecta preguntando al cliente. → Candidato claro para
  `PROPUESTAS.md`.
- **El bundle es el punto ciego**: `tsc` y `next build` pasaron en verde durante semanas con
  la ingesta rota. Cualquier librería que use `webpackIgnore` o cargue archivos hermanos en
  runtime merece verificarse **sobre `.next/`**, no solo compilando.

---

# Objetivo 4 — Correo de respuesta completo + plazo de 30 días (2026-07-30)

**Necesidad declarada por el usuario:**
1. Cuando el proveedor responde, que salga un correo a acostasalcedo con **fecha de la
   respuesta, n° de factura, la respuesta (aprobada/rechazada) y los comentarios**.
2. **Límite de 30 días** desde que se procesó el correo para que el enlace deje de aceptar
   respuestas, y que la página avise del plazo / fecha máxima.

**Rol asumido:** arquitecto de flujos de aprobación — el reto no es el código sino fijar bien
la regla temporal (qué la ancla, si se mueve, qué pasa en los bordes y en qué zona horaria).

## Progreso

- **% de información para el objetivo: 100%** — implementado y verificado, incluidos los casos
  de borde y el intento de saltarse la UI.

## Preguntas y respuestas

### P33 — ¿Dónde se ancla el plazo? · ✅ Resuelta
- **Por qué importa:** define qué enlace vive y cuál muere; equivocarse deja facturas
  irrespondibles o enlaces abiertos para siempre.
- **Respuesta:** en `Factura.createdAt` (cuando se procesó el correo la primera vez).
  **No se reutiliza el campo `dateLimite` del schema**: ya significa "Date limite (paiement
  rapide)" en el formulario de admin (`FacturaForm.tsx:195`), y mezclar los dos conceptos en
  una columna habría roto esa pantalla. El plazo se **calcula**, no se almacena → cero
  migración y ninguna fila vieja con el campo en null. (Fuente: schema + grep de `dateLimite`.)

### P34 — ¿El plazo se reinicia si acostasalcedo reenvía el certificat? · ✅ Resuelta
- **Por qué importa:** `procesarCertificat()` es idempotente y **actualiza** la factura en un
  reenvío. Si el plazo se recalculara, un enlace ya vencido volvería a aceptar respuestas.
- **Respuesta:** **se mantiene el del primer procesamiento.** Decisión del usuario el
  2026-07-30, eligiendo explícitamente "que un enlace vencido no pueda revivir" por encima de
  "un PDF corregido da plazo completo". Como el ancla es `createdAt` (que Prisma no toca en un
  `update`), sale gratis: no hay nada que proteger a mano.

### P35 — ¿"Fin del día 30" o instante exacto? · ✅ Resuelta
- **Por qué importa:** el servidor corre en UTC y el proveedor está en Montréal (UTC-4).
- **Respuesta:** **instante exacto** (`createdAt + 30 días`). Primero lo implementé con
  `endOfDay()` y al probarlo salió el fallo: `endOfDay` usa la zona **del proceso**, así que el
  mismo código cortaba en un momento distinto en local que en Azure. Con un instante exacto no
  hay ambigüedad, y la hora se muestra siempre en horario de Montréal vía `Intl` con
  `timeZone: "America/Montreal"` (`formatDateHeure()` en `utils.ts`), que es también el formato
  de la "date de la réponse" del correo.
  **Verificado:** la misma tabla de 9 casos con `TZ=UTC` y `TZ=Asia/Tokyo` da salida idéntica.

### P36 — ¿Basta con esconder el formulario? · ✅ Resuelta
- **Por qué importa:** la ruta es pública y `POST /api/facture/{n°}/repondre` se puede llamar a
  mano; esconder el botón no protege nada.
- **Respuesta:** no basta — el corte está **en la API**, que responde **410 Gone** con la fecha
  de vencimiento, antes de tocar la base. La página es solo cortesía.
  **Verificado de verdad:** con el plazo puesto en 0 días, un `POST` directo devolvió 410 y la
  base quedó intacta (`etatFacture: OUVERT`, `historialAprobacion: []`).

## Verificación realizada

| Caso | Resultado |
|---|---|
| Plazo vigente, página real | "Vous avez jusqu'au 26 août 2026 à 13 h 15 — il reste 27 jours" |
| Plazo vencido, página | Bloque "Délai de réponse expiré" + fecha, **sin formulario** |
| `POST` con plazo vencido | **410** + mensaje con la fecha, **sin escribir en la BD** |
| Lógica pura, 9 casos de borde | Correcta e **idéntica** con `TZ=UTC` y `TZ=Asia/Tokyo` |

## Riesgos y cómo se mitigan

- **⚠️ Incidente durante la verificación (2026-07-31).** Al probar el caso vencido, un servidor
  local anterior seguía escuchando en el mismo puerto y se llevó el `POST`: como ese build aún
  tenía el plazo de 30 días, **registró una respuesta de proveedor falsa** en `Now2707_31758`
  (aprobada, IP `127.0.0.1`) contra la **base de producción**, y **envió un correo real** a
  acostasalcedo (`[RÉPONSE APPROUVÉE]`, 2026-07-31T01:05:42Z).
  **Reparado:** fila de `historialAprobacion` borrada y `etatFacture` de vuelta a `OUVERT`;
  la factura vuelve a estar disponible para que el proveedor responda de verdad.
  **No reparable:** el correo ya salió — hay que avisar a acostasalcedo de que lo ignore.
  **Lección:** antes de un `POST` contra un servidor local, **confirmar con un GET qué build
  está sirviendo**; `kill` no garantiza que el puerto quedara libre. Y no reutilizar puertos.

---

# Objetivo 5 — «Se envían dos correos, deja solo uno» (2026-08-17)

**Rol asumido:** ingeniero backend de integraciones (Microsoft Graph + webhooks).

## Objetivo / necesidad

El cliente reporta que **después de responder una factura llegan dos correos** y pide
eliminar el de la captura — el que dice *«La facture T17_32309 a été créée dans le
système»* con el enlace y *«À vérifier: Fournisseur "*SERVICE DES FINANCES" introuvable
dans le catalogue»* — dejando **solo el otro**.

## Preguntas y respuestas

### P37 — ¿Es una duplicación (dos notificaciones de Graph) o son dos correos distintos? · ✅ Resuelta
- **Por qué importa:** determina el arreglo. Si Graph notifica dos veces hay que deduplicar
  por `messageId`; si son dos correos por diseño, basta con quitar uno. En julio ya hubo un
  falso positivo de "duplicados" que resultó ser el bug del 202 de `sendMail`.
- **Respuesta:** **no hay duplicación.** Leyendo `sentitems` del buzón admin vía Graph
  (app-only, solo lectura), cada factura reciente produce **exactamente un par**, en dos
  momentos distintos separados por minutos:

  | Envío | Asunto | Origen |
  |---|---|---|
  | 2026-08-18T00:26:29Z | `[CRÉÉE] Facture T17_32309` | ingesta del certificat |
  | 2026-08-18T00:28:21Z | `[J'ACCEPTE] Facture T17_32309` | respuesta del fournisseur |

  Mismo patrón en `t14_32175`, `test13_32059`, `13T_32035`, `10aug_31866`. El de la captura
  es el **acuse de ingesta**; el que se conserva es el de la **respuesta**.
  (Fuente: `sentitems` de `WEBHOOK_ADMIN_EMAIL`, consultado el 2026-08-17.)

### P38 — ¿Se pierde algo al quitar el acuse de ingesta? · ✅ Resuelta
- **Por qué importa:** ese correo llevaba el **enlace para el fournisseur** y los **avisos**
  de catálogo. Borrarlo a ciegas podría romper el flujo de trabajo del cliente.
- **Respuesta:** nada operativo.
  1. **El enlace no hace falta**: la URL es deducible **a propósito** (`/facture/{n°}`) y
     acostasalcedo la construye a mano incluso antes de que la factura exista (ver MEMORIA,
     "Flujo de la factura").
  2. **Los avisos eran ruido, no señal**: los catálogos `Ecole`/`Fournisseur` están vacíos
     (pendiente nº4), así que *«introuvable dans le catalogue»* saltaba en **todas** las
     facturas. Ahora van al log del servidor.
  3. **Los fallos siguen avisando**: `[ERREUR]` y `[ERREUR SYSTÈME]` no se tocaron. Era
     obligatorio conservarlos — sin ellos, un fallo de ingesta quedaría totalmente mudo.

### P39 — ¿Cómo verificar que el correo ya no sale, sin mandar un correo real? · ✅ Resuelta
- **Por qué importa:** la lección de julio es que `tsc` y `next build` pasan en verde con la
  ingesta rota; hay que verificar **sobre `.next/`**, no compilando. Y disparar un correo de
  prueba escribe de verdad en producción (incidente del 2026-07-31).
- **Respuesta:** se comprueba en el **bundle compilado**, sin tocar el buzón ni la BD:
  `grep` sobre `.next/server/app/api/webhook/correo/route.js` →
  `transmettre` **0**, `MISE` **0** (el acuse desapareció), `ERREUR` **2**
  (las dos ramas de fallo intactas). `tsc --noEmit` y `next build` en verde.

## Solución aplicada

`src/app/api/webhook/correo/route.ts`: se elimina el `sendAdminEmail` del camino de éxito
y los helpers `buildSuccessHtml()` / `urlFacture()` que quedaban sin uso. En su lugar, un
`console.log` con el nº de factura, si se creó o actualizó, y los avisos — para que la
ingesta correcta deje **traza en el servidor** aunque ya no escriba a nadie.

## Riesgos y cómo se mitigan

- **Una ingesta correcta ya no se confirma por ningún canal visible para el cliente.**
  Es la contrapartida aceptada del cambio. Mitigación parcial: la traza en el log del
  App Service. Refuerza el pendiente **5-bis** de MEMORIA (registrar los intentos de
  ingesta en la app, consultables desde la UI).
- **No desplegado todavía**: el cambio está en el working tree. Hasta que no entre por CI a
  `cr-dynamixmtl`, producción sigue mandando los dos correos.

## Progreso

- **% de información para el objetivo:** 100 %
- **Estado:** resuelto y verificado sobre el build. Falta desplegar.

---

## Objetivo 5 (2026-09-03) — Recortar la página del proveedor a 7 campos

**Objetivo / necesidad.** En `/facture/{n°}` —la página que abre el proveedor para responder
«J'accepte» / «Je conteste»— mostrar **solo los 7 campos** que el cliente marcó en verde
sobre una captura, y quitar los que tachó en rojo.

**Rol asumido.** Diseñador de la superficie pública / responsable de minimización de datos:
la decisión no es estética, es **qué información sale de la CSDM hacia un tercero** por una
URL deducible a propósito.

### Fuentes recibidas
- Captura anotada por el cliente (2026-09-03): verde = conservar, rojo = quitar, más la
  corrección manuscrita «Reception» sobre «DATE DE LA SAISIE».

### Preguntas y respuestas

#### P40 — ¿Cuáles son exactamente los 7 campos? · ✅ Resuelta
- **Por qué importa:** quitar de más deja al proveedor sin poder reconocer su factura;
  quitar de menos filtra datos internos.
- **Respuesta (captura + «solo son 7 campos» del usuario):** N° de facture · Montant total
  (taxes incl.) · Projet · Date de la facture · **Date de réception** · Fournisseur · École.
  Coincide exacto con los 7 subrayados en verde.

#### P41 — La `Chaîne d'approbation`: ¿se va entera o se queda «Chargé de projet»? · ✅ Resuelta
- **Por qué importa:** en la captura las 4 filas de abajo están tachadas pero la de
  «Chargé de projet» no; el encabezado «CHAÎNE D'APPROBATION» sí lleva raya roja.
- **Respuesta:** **se va entera.** El recuento manda: con «Chargé de projet» serían 8 campos
  y el usuario dijo 7; además el encabezado del bloque está tachado, y no tiene sentido dejar
  una tabla de un solo renglón. Se eliminó el componente `ChaineApprobation` y la tabla
  `ROLES_AFFICHES`. *(Si el cliente lo quería, es un revert de un bloque.)*

#### P42 — «Date de réception»: ¿campo nuevo o reetiquetado? · ✅ Resuelta
- **Por qué importa:** si hiciera falta un dato nuevo, habría que tocar schema, parser e
  ingesta; si es solo la etiqueta, es una línea.
- **Respuesta:** **reetiquetado, solo en la página pública.** `Factura.dateSaisie` sale del
  «Date de saisie» del PDF (`certificat-parser.ts:368`) y es, de hecho, cuando la CSDM
  registró/recibió la factura. Admin (`FacturaDetalle`, `FacturaForm`) mantiene «Date de
  saisie». Mismo patrón que «J'accepte / Je conteste»: cambia el idioma del proveedor,
  no el modelo.

### Solución aplicada
`src/app/facture/[numero]/page.tsx`: la rejilla de datos baja de 8 a 4 campos (los 3 de la
cabecera no se tocan), «Date de la saisie» → «Date de réception», y se borran el bloque
`<ChaineApprobation>`, su componente y `ROLES_AFFICHES`. **Nada más se tocó**: ni la API
`repondre`, ni el correo de respuesta, ni la vista de admin.

### Verificación
- `node node_modules/typescript/bin/tsc --noEmit` → **exit 0**.
- Sin imports ni componentes huérfanos (`ChaineApprobation` y `ROLES_AFFICHES` eliminados
  junto con su único uso; los iconos importados siguen todos en uso).

### Riesgos
- **No desplegado**: el cambio vive en el working tree; producción sigue mostrando los 11
  campos y la cadena hasta que entre por CI a `cr-dynamixmtl`.
- **Efecto lateral bueno, no buscado:** deja de exponerse en una URL adivinable el nombre y
  la decisión de los aprobadores internos de la CSDM.

### Progreso
- **% de información para el objetivo:** 100 %
- **Estado:** resuelto y typecheck en verde. Falta desplegar.

---

## Objetivo 6 (2026-09-08) — Quitar el comentario de la respuesta del proveedor

**Objetivo / necesidad.** Eliminar el campo `Commentaire` del formulario de `/facture/{n°}`
y la fila `Commentaire` del correo que se envía a acostasalcedo.

**Rol asumido.** Ingeniero de flujo de aprobación: el reto no es borrar un `<textarea>`,
es detectar qué reglas de negocio colgaban de ese campo y no dejarlas rotas.

### Preguntas y respuestas

#### P43 — ¿Se puede quitar el campo sin tocar nada más? · ✅ Resuelta — NO
- **Por qué importa:** si solo se borra el `<textarea>`, «Je conteste» queda **inutilizable**.
- **Respuesta:** la API exigía motivo para contestar
  (`if (decision === "REFUSE" && !comentario)` → 400). Sin caja de texto, `comentario` llega
  siempre vacío y **toda contestación devolvería 400**. Había que quitar las dos cosas a la
  vez. El formulario tenía además su propio espejo de esa regla (`commentaireRequis`), que
  bloqueaba el botón de envío: también fuera.

#### P44 — ¿Hay que borrar la columna `comentario` de la base? · ✅ Resuelta — NO
- **Por qué importa:** borrarla destruiría los motivos de las contestaciones ya recibidas.
- **Respuesta:** se conserva. `registrarRespuestaFournisseur` ya la tenía opcional
  (`comentario?: string`), así que basta con dejar de pasarla. Mismo criterio que con
  «J'accepte / Je conteste»: **cambia la UI, no el modelo**. Las respuestas históricas
  siguen visibles en el tooltip de la galería del admin y en `ReponseDeja`.

#### P45 — ¿Qué otros «Commentaires» hay en la app y cuáles NO se tocan? · ✅ Resuelta
- **Por qué importa:** `grep` da 35 coincidencias; tocar de más rompe el flujo del admin.
- **Respuesta:** son **tres cosas distintas**. Solo se toca la primera:
  1. **Comentario del proveedor** (`ReponseForm` + `api/facture/[numero]/repondre`) → eliminado.
  2. `commentairesResponsable` / `commentairesAdmin` (`FacturaForm`, `FacturaDetalle`,
     `api/facturas`) → **intactos**, son del formulario interno.
  3. Comentario de la cadena interna (`api/facturas/[id]/aprobar`) → **intacto**, es de los
     6 aprobadores de la CSDM, otro actor.

#### P46 — ¿Sigue haciendo falta `escapeHtml` en el correo? · ✅ Resuelta — SÍ
- **Por qué importa:** era «el comentario lo escribe un tercero»; sin comentario parecería
  código muerto y el impulso es borrarlo.
- **Respuesta:** sigue necesario. El **n° de factura** y el **n° de projet** vienen del PDF y
  se interpolan en el HTML; ya ha entrado uno con apóstrofo (`Fact_J'accepte_33689`). Se
  conservó la función y se corrigió su comentario, que había quedado mintiendo.

### Verificación
- `tsc --noEmit` → exit 0 · `next build` → exit 0.
- **Sobre `.next/`** (no solo compilando, según la lección de julio):
  - `.next/server/app/api/facture/[numero]/repondre/route.js`: `Commentaire` **0**,
    `obligatoire pour contester` **0**; `Montant` 1 y `Je conteste` 1 → el correo sigue entero.
  - chunk cliente de `/facture/[numero]`: `Commentaire` **0**, `facultatif` **0**,
    `Indiquez le motif` **0**; `Je conteste` 1 → los botones siguen.
- **No se probó un POST real**: escribiría una respuesta falsa y mandaría un correo de
  verdad (incidente del 2026-07-31). La verificación se queda en el bundle.

### Riesgos
- **El motivo de una contestación deja de viajar por el sistema.** Contrapartida asumida.
- **Se pierde una compensación ante la URL adivinable** (rechazo sin motivo denegado);
  quedan la respuesta única (409) y el registro de IP.

### Progreso
- **% de información para el objetivo:** 100 %
- **Estado:** resuelto y verificado sobre el build. Falta desplegar.

---

## Objetivo 7 (2026-09-08) — Leer el «ID» del formato nuevo del certificat

**Objetivo / necesidad.** La plantilla de Power Automate añade al final
`<a>ID: @{triggerBody()?['text_27']}</a>`. Ese ID debe viajar al correo de acostasalcedo,
con la etiqueta **`ID Facture`** en vez de `N° de facture`, para que no se confundan.

**Rol asumido.** Ingeniero de integración de documentos: el contrato ya no es un formato
sino **dos**, conviviendo, y el parser es posicional y frágil.

### Preguntas y respuestas

#### P47 — ¿El formato nuevo ya está llegando al buzón? · ✅ Resuelta — NO
- **Por qué importa:** si ya llegara, un parser que exija el ID sería válido; si no, exigirlo
  **rompe toda la ingesta** desde el primer correo.
- **Respuesta:** los **4 certificats más recientes** del buzón son del formato **viejo**,
  incluido el de hoy 2026-09-09T00:32Z (`j'accepte01_34296`). Ninguno trae la línea `ID:`.
  → `idFactura` se diseña **opcional**, con warning al log, nunca error.
  *(Fuente: volcado de la capa de texto de los PDF reales vía Graph, solo lectura.)*

#### P48 — ¿Se puede parsear el ID por posición, como el resto? · ✅ Resuelta — NO
- **Por qué importa:** todos los demás campos son etiqueta-encima-de-valor y hay helper
  (`valorDe`) para eso.
- **Respuesta:** el `<a>ID: …</a>` es **una sola línea**: etiqueta y valor comparten fila, así
  que `valorDe` no sirve. Se busca por prefijo. **Clave:** hay que **juntar los items de la
  fila antes de comparar**, porque pdfjs parte el texto en trozos arbitrarios y `ID:` puede
  llegar separado de su valor. Verificado sobre un PDF renderizado.

#### P49 — ¿El ID que imprimirá la plantilla es realmente un ID? · ⚠️ NO — defecto del cliente
- **Por qué importa:** determina si el correo dirá algo útil o un dato equivocado.
- **Respuesta:** **el `<a>` usa `text_27`, el mismo token que «Direction adjointe de service →
  Nom, Prénom».** Reproducido: se renderizó la plantilla con Chromium (mismo generador,
  `Producer Skia/PDF`) y el parser devolvió `idFactura: "MARTIN Sophie"` — un nombre de
  persona. **El arreglo es en Power Automate, fuera de este repo.** Escalado al usuario.
- ℹ️ Hallazgo colateral: la fila «Direction de service» de la plantilla nueva tiene las
  celdas **fijas y vacías**, sin ningún token — ese aprobador nunca se rellenará.

#### P50 — ¿Basta con desplegar en Azure para que exista la columna? · ✅ Resuelta — NO
- **Por qué importa:** el código hace `select: { idFactura: true }`; sin columna, la ruta
  `repondre` **revienta en runtime**. Desplegar solo el código dejaría la app peor que antes.
- **Respuesta:** **la app va a Azure, pero la BD está en Railway** (`acela.proxy.rlwy.net`,
  db `railway`, schema `approbations`) — la trampa ya anotada en MEMORIA. Y el workflow de
  Azure hace `prisma generate` (solo regenera el cliente TS) y `webapps-deploy`: **nunca**
  `migrate deploy` ni `db push`. El esquema se aplica siempre a mano.
- **Aplicado:** `migrate diff` primero para ver el SQL exacto —una sola sentencia,
  `ALTER TABLE "Factura" ADD COLUMN "idFactura" TEXT;`, aditiva y sin pérdida— y después
  `db push`. Verificado en `information_schema`: columna `text`, nullable; 25 facturas
  intactas. Orden seguro: **columna primero, deploy después** (la columna anulable es
  compatible con el código viejo, así que entre ambos pasos nada se rompe).

### Verificación
- `tsc --noEmit` y `next build` → exit 0.
- Bundle del correo: `ID Facture` **1**, `N° de facture` **0**.
- Parser contra un PDF del **formato nuevo** renderizado: saca el ID y el resto de campos.
- **Sin regresión** contra los 4 certificats **reales** del buzón: siguen parseando, con el
  warning del formato viejo.

### Riesgos
- **Mientras no se corrija `text_27`, el ID guardado será un nombre de persona.** La ingesta
  funcionará —no es un error técnico—, pero el dato será falso. Solo lo arregla el cliente.
- Si la plantilla final imprimiera la etiqueta de otra forma (p. ej. `ID :` a la francesa),
  el regex la sigue cogiendo (`/^ID\s*:\s*(.+)$/i`), pero un cambio mayor la dejaría fuera.

### Progreso
- **% de información para el objetivo:** 95 % — falta ver un PDF **real** del formato nuevo.
- **Estado:** código listo y verificado, columna aplicada en Railway.

---

## Objetivo 8 (2026-10-01) — «Fact CR J'accepte» no genera la página del proveedor

**Rol:** ingeniero backend / Next.js (diagnóstico de ruteo).

### P51 — ¿Falló la ingesta o la página? · ✅ Resuelta — la página
- **Respuesta:** la ingesta fue **correcta**: en la BD existe `Fact CR J'accepte` (proyecto
  321, 5000 $, `idFactura` 36265, creada 2026-10-01 14:06Z). Producción en
  `/facture/Fact%20CR%20J'accepte` mostraba *«Facture pas encore disponible»*.
  Es el bug latente del 2026-09-03 (MEMORIA, Lecciones): Next 15 entrega el parámetro
  **sin decodificar** (`%20`), y `findFirst` no casa con el espacio real de la BD.
  El `'` no tenía la culpa. (fuente: consulta a la BD + curl a producción)

### P52 — ¿Se vuelve a pedir al cliente que no use espacios? · ✅ Resuelta — no, se arregla en código
- **Por qué:** la regla «nunca habrá espacios» del 2026-09-03 no se cumplió en origen y cada
  vez que falla se disfraza de fallo de ingesta. El arreglo es de 1 helper.
- **Aplicado:** `numerosDesdeRuta()` en `src/lib/utils.ts` (decodifica con try/catch y
  devuelve `[decodificado, crudo]`), usado en `facture/[numero]/page.tsx` y en
  `api/facture/[numero]/repondre/route.ts` con `nombreFactura: { in: … }`. El mensaje de
  «pas encore disponible» también muestra el n° decodificado.

### Verificación
- `tsc --noEmit` y `next build` → exit 0.
- Build local, **solo GET** (sin POST contra la BD de producción): `Fact%20CR%20J'accepte`
  y `Fact%20CR%20J%27accepte` → muestran la factura y los botones; `JA21` sigue igual;
  `No%20existe` → «pas encore disponible» con «No existe» legible. `bad%zz` → 400 de Next
  antes de llegar a la página, igual que sin el fix (no es regresión).
- **Revive de paso** `Je conteste_03sept_33988` y `Je conteste_33907` sin tocar la BD.

### Progreso
- **% de información para el objetivo:** 100 %. **Desplegado** (`f723549`, CI verde
  2026-10-01 14:55Z). Producción: `Fact%20CR%20J'accepte` y `Je%20conteste_33907` ya muestran
  la factura; `JA21` sin cambios. El POST real lo hará el proveedor/cliente.

## Objetivo 9 (2026-10-06) — «El enlace del correo no funciona, pero en la app sí se generan»

**Rol:** integrador de sistemas (diagnóstico de ingesta).

### P1 — ¿La app genera la página de todas las facturas que tiene? · ✅ Resuelta
- **Respuesta:** Sí. Se probaron en producción las 25 facturas más recientes de la BD por
  `/facture/{nombreFactura}`: todas responden 200 con la factura (formulario, «déjà
  répondue» o «délai expiré»). Ninguna dice «pas encore disponible». (fuente: BD + curl)

### P2 — Entonces ¿qué solicitud falla? · ✅ Resuelta
- **Respuesta:** las que **nunca entraron**. El 2026-10-02 llegaron al buzón dos certificats
  de remitentes **nuevos**: `pageau.v@csdm.qc.ca` (`VJA_36385`, 13:53Z) y
  `recuerda.m@csdm.qc.ca` (`MJC_36387`, 13:36Z). El webhook solo procesa
  `REMITENTE_AUTORIZADO = acostasalcedo.d@csdm.qc.ca` (`route.ts:10`, `:76`) y **descarta
  el resto en silencio** — sin factura, sin correo de error. La última factura en BD es del
  2026-10-01. Sus URLs dan «pas encore disponible». (fuente: Graph inbox/sentitems + BD)

### P3 — ¿Se amplía la lista de remitentes autorizados? · ⏸ Bloqueada (cliente)
- **Por qué importa:** es la única puerta de entrada. Opciones: lista explícita de correos,
  o cualquier `@csdm.qc.ca`. Tras ampliarla hay que **reprocesar** los 2 correos del
  2026-10-02 (`scripts/backfill-courriels.mts`).
- También confirmar: ¿el «correo automático» del proveedor usa `/facture/{n° de facture}`?
  Si usara el **ID** (p. ej. `36265`) tampoco abriría: la página busca por n°, no por ID.
- **Respuesta (2026-10-08, usuario):** todo el dominio `@csdm.qc.ca`, y además filtrar por
  asunto que empiece por `SRM_Projet` (el usuario escribió «SRM_Project»; los 67 asuntos
  reales dicen `SRM_Projet`, se aceptan ambos). ✅ Implementado en `src/lib/ingesta-filtro.ts`.

### P4 — Mostrar el PDF del correo en el formulario del proveedor · ✅ Resuelta
- **Conflicto:** el PDF trae lo que se quitó de la página el 2026-09-03. El usuario decidió
  mostrarlo **tal cual** (2026-10-08).
- **Solución:** ruta pública `api/facture/[numero]/certificat` (inline, `no-store`, solo
  `Certificat*.pdf`) + bloque con iframe y enlace «Ouvrir le PDF». Las 32 facturas de la BD
  tienen su `CertificatCR.pdf`. Verificado sobre el build local, solo GET.

## Objetivo 10 (2026-10-23) — Quitar el visor del certificat de la página del proveedor

- **Rol:** ingeniero full-stack (Next.js). **Información: 100 %** (cambio acotado y reversible).
- **Pedido del usuario:** dejar de mostrar en `/facture/{n°}` el certificat que llega por correo.
- **Decisión técnica:** no basta con esconder el visor; la ruta pública
  `api/facture/[numero]/certificat` seguiría sirviendo el PDF sin sesión. Se borran el
  componente `Certificat`, la ruta y `whereCertificat()` (sin otros usos). El PDF sigue en la
  BD (`Documento`) y en el admin. Reversible desde el commit `8c904ff`.
- **Verificación:** `next build` (la ruta ya no aparece en el listado) + `tsc --noEmit` en verde.
