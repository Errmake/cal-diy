# Cal.diy en meetwith.errmake.dev: plan

## Qué es Cal.diy
Edición comunitaria de Cal.com (agenda tipo Calendly), 100% MIT, sin licencia ni funciones "Enterprise".
El propio proyecto avisa: pensada para uso personal, no para producción de empresa.
Repo: https://github.com/calcom/cal.diy · Docs: https://cal.diy

**Lo importante:** Cal.com ya no publica imagen Docker de Cal.diy (lo confirmaron al lanzarlo y
`calcom/cal.diy` no existe en Docker Hub). Hay que compilarla. Compilar pide ~8 GB de RAM
(Node con 6 GB de heap), lo mismo que tiene el VPS entero: hacerlo allí pondría en riesgo errmake.dev y Coolify.
Además los tags `v6.x` del repo son del Cal.com antiguo; se compila desde `main` fijando el commit.

## Arquitectura
- **Compilación:** GitHub Actions en un repo privado `Errmake/cal-diy` (solo contiene el workflow
  `construir-imagen.yml`). Sube la imagen a `ghcr.io/errmake/cal-diy:<fecha>-<commit>`.
  Los secretos de compilación son de relleno; la imagen no lleva nada sensible.
- **Ejecución:** recurso Docker Compose en Coolify (`docker-compose.coolify.yml`):
  - `calcom` (puerto 3000) + `postgresql` 16 con volumen persistente.
  - Sin Redis ni API v2 (solo hacen falta para la API pública; se puede añadir luego).
  - Contraseñas y claves las genera Coolify (variables `SERVICE_*`).
  - Al arrancar aplica las migraciones de base de datos solo.
- **Red:** meetwith.errmake.dev ya resuelve por el DNS comodín `*` (proxy Cloudflare) y el Origin Certificate
  cubre `*.errmake.dev`. No hay que tocar DNS ni certificados.
- **Consumo estimado:** ~1–1,5 GB de RAM y ~4 GB de disco. Cabe en el KVM2.

## Pasos
1. Crear repo privado `Errmake/cal-diy` con el workflow y lanzarlo (Actions > Run workflow). ~30–45 min.
2. En GitHub > Packages > cal-diy: dejar el paquete **público** (no contiene secretos) para que Coolify
   lo descargue sin credenciales. Alternativa: dejarlo privado y hacer `docker login ghcr.io` en el servidor con un token `read:packages`.
3. En Coolify: + New > Docker Compose Empty, pegar el compose, poner la etiqueta exacta de la imagen,
   dominio del servicio `calcom` = `https://meetwith.errmake.dev:3000`.
4. Claves VAPID (notificaciones push), en la terminal del servidor de Coolify:
   `docker run --rm node:22-alpine npx -y web-push generate-vapid-keys`
   y pegarlas en las variables `VAPID_PUBLIC_KEY` y `VAPID_PRIVATE_KEY` del recurso.
5. Correo saliente: rellenar `EMAIL_SERVER_*` y `EMAIL_FROM` (ver abajo).
6. Deploy. Abrir https://meetwith.errmake.dev → asistente inicial → crear la cuenta de admin.
   El registro público queda cerrado (`NEXT_PUBLIC_DISABLE_SIGNUP=true`).
   Si el asistente se empeña en conectar calendario, saltarlo yendo a `/event-types`.
7. Backups: activar backup programado del volumen/BD en Coolify (o `pg_dump` diario).

## Correo saliente (Email Routing solo recibe)
Recomendado: **Brevo** (francés, UE, 300 correos/día gratis). Se verifica errmake.dev añadiendo
en Cloudflare su DKIM y el `include` en el SPF; imprescindible porque DMARC está en `p=reject`
(sin DKIM correcto, los correos desde @errmake.dev se rechazan). SMTP: `smtp-relay.brevo.com:587`.
Atajo: Gmail con contraseña de aplicación (`smtp.gmail.com:465`), pero el remitente será la dirección de Gmail.

## Cloudflare WAF (bloqueo fuera de Europa)
- Quien reserve desde fuera de Europa verá un bloqueo. Si vas a tener contactos fuera, añadir excepción
  para el host `meetwith.errmake.dev` (o solo para las páginas públicas de reserva).
- Google Calendar (fase 2): el login OAuth pasa por tu navegador, funciona. Los avisos push de Google
  no son necesarios: Cal.diy consulta tu disponibilidad al momento de reservar.
  URL de retorno en Google Cloud: `https://meetwith.errmake.dev/api/integrations/googlecalendar/callback`.
- Bot Fight Mode puede interferir con el embebido o widgets; vigilar al probar.

## Pendiente / fase 2
- Google Calendar / Meet (credenciales OAuth en Google Cloud, app "interna" o en pruebas).
- Cron de recordatorios (workflows) llamando a `/api/cron/...` con `CRON_API_KEY` (tarea programada de Coolify).
- Actualizar: relanzar el workflow con `main` y cambiar la etiqueta en Coolify.
