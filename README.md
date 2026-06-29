# Soul Webs · Panel de Gerard

Panel interno mobile-first para **Gerard**, con **sincronización en tiempo real entre todos los dispositivos** (Supabase). Dos secciones:

- **Agenda** — reuniones y llamadas. Campos: *Lugar o título* (opcional), *Teléfono del sitio* (opcional, aparece debajo del título y es pulsable para llamar), *Tipo*, *Fecha* y *Hora*. Agrupada por *Hoy / Mañana / fecha*, con reloj en vivo y saludo según la hora.
- **Demos** — apuntar un sitio con dos cajas: *Nombre del sitio* y *Teléfono* (las dos opcionales; basta rellenar una). Entra en la cola al instante. Pulsa **✓** para completarla → baja a **Completadas**. Todo se puede deshacer.

> ✅ Tus claves de Supabase **ya están puestas** en `index.html`. La agenda y las demos se sincronizan entre dispositivos en cuanto despliegas.

---

## Lo único que tienes que correr ahora en Supabase

Cambié la "Nota" de la agenda por el **teléfono del sitio**, así que la tabla necesita una columna nueva. En **SQL Editor → New query**, pega esto y dale a **Run**:

```sql
alter table public.appointments add column if not exists phone text;
```

Eso es todo. (Si montas el proyecto desde cero en el futuro, abajo tienes el SQL completo re-ejecutable.)

---

## Que NUNCA se pause (plan gratuito)

El plan gratuito de Supabase **pausa el proyecto tras ~7 días sin actividad**. Un *trigger* de base de datos no sirve para esto: un trigger solo se dispara cuando cambian datos, así que no puede mantener el proyecto despierto él solo.

La forma fiable es **hacer una petición cada día**. Ya lo dejé montado: el repo incluye `.github/workflows/keepalive.yml`, un workflow de **GitHub Actions** que hace una lectura a Supabase **una vez al día** automáticamente. Con eso el proyecto no se pausa nunca.

Para activarlo: solo sube el repo a GitHub. Entra en la pestaña **Actions** del repo y, si te lo pide, pulsa *enable*. Puedes lanzarlo a mano con **Run workflow**.

> Nota: GitHub desactiva los workflows programados si el repo pasa **60 días sin commits** (te avisa por email). Con hacer cualquier commit se reactiva. Si quieres algo aún más a prueba de balas, puedes añadir gratis [UptimeRobot](https://uptimerobot.com) apuntando a la misma URL cada 5 min.

---

## Desplegar en GitHub + Vercel

### 1. Subir a GitHub
```bash
cd soul-webs-panel
git init
git add .
git commit -m "Soul Webs panel"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/soul-webs-panel.git
git push -u origin main
```

### 2. Desplegar en Vercel
[vercel.com/new](https://vercel.com/new) → **Import** del repo → todo por defecto (Framework: **Other**, sin build) → **Deploy**. O por CLI: `npm i -g vercel` y luego `vercel --prod`. Cada push a `main` redespliega.

> Truco iPhone: abre la URL en Safari → Compartir → **Añadir a pantalla de inicio**. Se abre a pantalla completa como una app, con el icono de Soul Webs.

---

## Archivos
```
soul-webs-panel/
├── index.html                      ← toda la app (HTML + CSS + JS)
├── soul_webs_logo.jpg              ← favicon / icono / imagen social
├── vercel.json                     ← config estática mínima
├── .github/workflows/keepalive.yml ← ping diario a Supabase (anti-pausa)
├── .gitignore
└── README.md
```

---

## SQL completo (re-ejecutable, por si montas el proyecto de cero)

```sql
-- Tablas
create table if not exists public.demos (
  id text primary key,
  name text,
  phone text,
  done boolean not null default false,
  created_at timestamptz not null default now(),
  done_at timestamptz
);

create table if not exists public.appointments (
  id text primary key,
  title text,
  type text,
  event_date text,
  event_time text,
  phone text,
  created_at timestamptz not null default now()
);
alter table public.appointments add column if not exists phone text;

-- Seguridad por filas
alter table public.demos enable row level security;
alter table public.appointments enable row level security;

-- Políticas de acceso abierto (re-ejecutables)
drop policy if exists "demos_all" on public.demos;
create policy "demos_all" on public.demos for all using (true) with check (true);
drop policy if exists "appts_all" on public.appointments;
create policy "appts_all" on public.appointments for all using (true) with check (true);

-- Realtime (no falla si ya estaban añadidas)
do $$ begin
  alter publication supabase_realtime add table public.demos;
exception when others then null; end $$;
do $$ begin
  alter publication supabase_realtime add table public.appointments;
exception when others then null; end $$;
```

**Nota de seguridad:** la clave `anon` es pública por diseño y, con estas políticas abiertas, cualquiera que tenga la **URL de la web** puede ver y escribir en la cola. Para un equipo pequeño de confianza es lo normal — mantén la URL privada. Si quieres login por usuario (que solo entréis Gerard y tú), se activa **Supabase Auth** y se cambian esas dos políticas.

## Personalizar
- **Nombre:** cambia `Gerard` en `index.html` (busca `<span class="who">Gerard</span>`).
- **Colores / fuentes:** tokens en el bloque `:root { … }` arriba del `<style>`.
