# IMG2MAIL

Workspace con dos proyectos:

- `BackEnd_IMG2MAIL`: API de envío de imágenes/PDF por correo. [Here](https://github.com/IMG2MAIL/IMG2MAIL_BackEnd)
- `FrontEnd_IMG2MAIL`: interfaz web para subida y envío. [Here](https://github.com/IMG2MAIL/IMG2MAIL_FrontEnd)

## Arquitectura

1. El usuario sube imágenes desde `FrontEnd_IMG2MAIL`.
2. Frontend envía payload JSON al backend (`POST /api`).
3. `BackEnd_IMG2MAIL`:
   - procesa imágenes,
   - opcionalmente genera PDF,
   - envía email por SMTP.

## Estructura

```text
IMG2PDF/
├── BackEnd_IMG2MAIL/
├── FrontEnd_IMG2MAIL/
```

## Variables de entorno

### BackEnd

- `SMTP_HOST`
- `SMTP_PORT`
- `SMTP_USER`
- `SMTP_PASS`
- `EMAIL_FROM`

### FrontEnd

- No requiere variables obligatorias.

## Orden recomendado de arranque (local)

1. Arrancar backend.
2. Arrancar frontend.

### Comandos

#### BackEnd

```bash
deno task start
```

#### FrontEnd

```bash
deno task start
```

## Documentación por proyecto

- [BackEnd README](https://github.com/IMG2MAIL/IMG2MAIL_BackEnd/blob/main/README.md)
- [FrontEnd README](https://github.com/IMG2MAIL/IMG2MAIL_FrontEnd/blob/main/README.md)
