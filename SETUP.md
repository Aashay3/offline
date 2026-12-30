# Paperbase — Personal Offline Document Library

Paperbase is a mobile-friendly, installable web app. It extracts text from PDF, DOCX and plain-text files, stores the original file and extracted text in IndexedDB on the current browser/device, and lets you search and read that content offline after the app has loaded once.

## Run locally

1. Install Node.js 20 or newer.
2. In this folder run:
   ```bash
   npm install
   npm run dev
   ```
3. Open the local URL shown by Vite. For phone testing on the same Wi-Fi, use the network URL Vite prints.
4. For a production build run `npm run build`.

## Important: local storage vs cross-device sync

Without cloud configuration, documents are stored only in the browser on the device where they were uploaded. They remain available offline on that device, but do not automatically appear on another device. Browser storage can be cleared by the user or browser, so keep original backups.

To enable cross-device sync, connect your own Supabase project:

1. Create a project at https://supabase.com.
2. Create a **private** Storage bucket named `documents`.
3. In the SQL editor, run the SQL below.
4. Create `.env` in the project root:
   ```env
   VITE_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
   VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_PUBLISHABLE_OR_ANON_KEY
   ```
5. Restart the dev server or rebuild and deploy. Never put a service-role key in the frontend.
6. Create an account in Paperbase, sign in, and press Sync on each device while online. The app downloads cloud documents into that device's IndexedDB, making them available offline there.

### Supabase SQL

```sql
create table if not exists public.documents (
  id uuid primary key,
  user_id uuid not null default auth.uid() references auth.users(id) on delete cascade,
  name text not null,
  type text,
  size bigint,
  text text,
  pages integer,
  created_at timestamptz not null default now(),
  storage_path text not null
);

alter table public.documents enable row level security;
drop policy if exists "Users can read own documents" on public.documents;
drop policy if exists "Users can insert own documents" on public.documents;
drop policy if exists "Users can update own documents" on public.documents;
drop policy if exists "Users can delete own documents" on public.documents;
create policy "Users can read own documents" on public.documents for select using (auth.uid() = user_id);
create policy "Users can insert own documents" on public.documents for insert with check (auth.uid() = user_id);
create policy "Users can update own documents" on public.documents for update using (auth.uid() = user_id) with check (auth.uid() = user_id);
create policy "Users can delete own documents" on public.documents for delete using (auth.uid() = user_id);

insert into storage.buckets (id, name, public)
values ('documents', 'documents', false)
on conflict (id) do nothing;

create policy "Users can read own document files" on storage.objects for select
using (bucket_id = 'documents' and (storage.foldername(name))[1] = auth.uid()::text);
create policy "Users can upload own document files" on storage.objects for insert
with check (bucket_id = 'documents' and (storage.foldername(name))[1] = auth.uid()::text);
create policy "Users can update own document files" on storage.objects for update
using (bucket_id = 'documents' and (storage.foldername(name))[1] = auth.uid()::text)
with check (bucket_id = 'documents' and (storage.foldername(name))[1] = auth.uid()::text);
create policy "Users can delete own document files" on storage.objects for delete
using (bucket_id = 'documents' and (storage.foldername(name))[1] = auth.uid()::text);
```

## Current version notes

- Supported text extraction: PDF with selectable text, DOCX, TXT, MD, CSV and JSON.
- Scanned/image-only PDFs need OCR; OCR is not included in this first version.
- Offline app shell is cached by the PWA service worker after the first online visit. Browser install prompts and service workers require localhost or HTTPS.
- Sync is manual (press Sync) in this starter version. It syncs local additions to Supabase and downloads cloud-only documents. It does not yet implement conflict resolution for editing the same document on multiple devices.
- A first-time user must open the deployed app online before its offline shell is available. Each device must sync/download files while online before those files can be read offline there.
