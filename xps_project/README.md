# Xps app page

The public Xps site reads APK releases, download counts, features, and comments from the existing Shoplace API and Supabase project. APK upload and feature editing are available only in the private Shoplace Admin project.

## Configure and deploy

Set the `shoplace-api-url` meta tag in `index.html` to the deployed Shoplace API origin, for example:

```html
<meta name="shoplace-api-url" content="https://api.shoplace.co.ke">
```

In the Shoplace API Vercel project, set `XPS_URL` to the exact public origin for the Xps site and set `XPS_ADMIN_API_KEY` to a long random secret. Keep the existing `SUPABASE_URL` and `SUPABASE_SERVICE_KEY` configured only on the backend; never put the service key in either website. The Admin Vercel project must have Deployment Protection enabled because the dashboard has no in-app login.

Run the SQL below **once** in the Supabase SQL Editor. Then push the updated `shoplace-server` to its connected GitHub repository. Set the same `XPS_ADMIN_API_KEY` in the Admin Vercel project and set `NEXT_PUBLIC_SHOPLACE_API_URL` to the API origin. APK bytes upload directly to Supabase Storage using a short-lived signed URL, avoiding Vercel's request-body limit.

The public Xps page lives in `shoplace-marketplace/xps_project`. Create a separate Vercel project connected to the `shoplace-marketplace` repository and set its Root Directory to `xps_project`.

## Supabase SQL

```sql
create table if not exists public.xps_releases (
  id uuid primary key default gen_random_uuid(),
  version text not null,
  file_path text not null unique,
  original_file_name text not null,
  file_size bigint not null check (file_size > 0),
  release_notes text,
  download_count bigint not null default 0 check (download_count >= 0),
  is_published boolean not null default false,
  created_by uuid references public.users(id) on delete set null,
  created_at timestamptz not null default now()
);

create index if not exists xps_releases_latest_idx
  on public.xps_releases (created_at desc)
  where is_published = true;

create table if not exists public.xps_comments (
  id uuid primary key default gen_random_uuid(),
  commenter_name text not null check (char_length(commenter_name) between 1 and 50),
  comment text not null check (char_length(comment) between 2 and 1000),
  is_visible boolean not null default true,
  created_at timestamptz not null default now()
);

create table if not exists public.xps_features (
  id uuid primary key default gen_random_uuid(),
  title text not null check (char_length(title) between 2 and 80),
  description text not null check (char_length(description) between 2 and 500),
  icon text not null default '✨' check (char_length(icon) between 1 and 16),
  sort_order integer not null default 0 check (sort_order between 0 and 1000),
  is_visible boolean not null default true,
  created_at timestamptz not null default now()
);

create index if not exists xps_comments_visible_created_idx
  on public.xps_comments (created_at desc)
  where is_visible = true;

create index if not exists xps_features_visible_order_idx
  on public.xps_features (sort_order, created_at)
  where is_visible = true;

alter table public.xps_releases enable row level security;
alter table public.xps_comments enable row level security;
alter table public.xps_features enable row level security;

grant select on public.xps_releases to anon, authenticated;
grant select on public.xps_comments to anon, authenticated;
grant select on public.xps_features to anon, authenticated;
grant all on public.xps_releases to service_role;
grant all on public.xps_comments to service_role;
grant all on public.xps_features to service_role;

drop policy if exists "Anyone can read published Xps releases" on public.xps_releases;
create policy "Anyone can read published Xps releases"
  on public.xps_releases for select to anon, authenticated
  using (is_published = true);

drop policy if exists "Anyone can read visible Xps comments" on public.xps_comments;
create policy "Anyone can read visible Xps comments"
  on public.xps_comments for select to anon, authenticated
  using (is_visible = true);

drop policy if exists "Anyone can read visible Xps features" on public.xps_features;
create policy "Anyone can read visible Xps features"
  on public.xps_features for select to anon, authenticated
  using (is_visible = true);

create or replace function public.record_xps_download(p_release_id uuid)
returns table (file_path text, original_file_name text, download_count bigint)
language sql
security definer
set search_path = public
as $$
  update public.xps_releases
  set download_count = xps_releases.download_count + 1
  where id = p_release_id and is_published = true
  returning xps_releases.file_path, xps_releases.original_file_name, xps_releases.download_count;
$$;

revoke all on function public.record_xps_download(uuid) from public, anon, authenticated;
grant execute on function public.record_xps_download(uuid) to service_role;

insert into storage.buckets (id, name, public, file_size_limit, allowed_mime_types)
values (
  'xps-apks',
  'xps-apks',
  true,
  157286400,
  array['application/vnd.android.package-archive']
)
on conflict (id) do update
set public = excluded.public,
    file_size_limit = excluded.file_size_limit,
    allowed_mime_types = excluded.allowed_mime_types;

drop policy if exists "Anyone can download Xps APKs" on storage.objects;
create policy "Anyone can download Xps APKs"
  on storage.objects for select to anon, authenticated
  using (bucket_id = 'xps-apks');

insert into public.xps_features (title, description, icon, sort_order, is_visible)
select seed.title, seed.description, seed.icon, seed.sort_order, true
from (values
  ('Track expenses', 'Record and organise your daily expenses so you can see where your money goes.', '↗', 1),
  ('Understand spending', 'Use clear summaries and visual reports to recognise your spending patterns.', '▥', 2),
  ('Stay up to date', 'Keep your transactions and financial activity organised as you go.', '◷', 3),
  ('Sync when you need it', 'Access the account and sync features supported by your current Xps plan.', '☁', 4),
  ('Designed to be simple', 'A clean experience that helps you focus on the information that matters.', '⌁', 5),
  ('Your financial overview', 'Bring your activity together and get a more useful view of your money.', '◎', 6)
) as seed(title, description, icon, sort_order)
where not exists (
  select 1 from public.xps_features existing where existing.title = seed.title
);
```

After setup, open **Xps app** in the protected Shoplace Admin Vercel project to publish an APK (up to 150 MB) and add, edit, reorder, hide, or delete the feature cards displayed on this page. Comments remain public and rate-limited by the API.
