# SeguroCar – Gestor de Seguros (PWA + Netlify + Mailgun)

App instalable para gestionar pólizas de coche con avisos por email 45 días antes de la renovación.

## Campos
- Compañía
- Número de póliza
- Fecha de efecto
- Matrícula
- Riesgo
- Modelo
- Plazo: anual o semestral

## Despliegue rápido
1. Crea un proyecto en Supabase y la tabla `policies` con columnas indicadas en el canvas (o aquí abajo).
2. Añade variables en Netlify: `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE`, `MAILGUN_API_KEY`, `MAILGUN_DOMAIN`, `EMAIL_TO`, `TIMEZONE=Europe/Madrid`.
3. Conecta repo GitHub → Netlify. `npm run build` por defecto con Vite.
4. La función `send-reminders` corre cada día a las 09:00 (Madrid aprox) y envía Mailgun si faltan 45 días.

### SQL sugerido (Supabase)
```
create extension if not exists "uuid-ossp";

create table if not exists public.policies (
  id uuid primary key default uuid_generate_v4(),
  company text not null,
  policy_number text not null,
  effect_date date not null,
  plate text not null,
  risk text,
  model text,
  term text not null check (term in ('anual','semestral')),
  created_at timestamp with time zone default now()
);
```