# Locking the toolkit's data to you

The page now asks you to sign in before it loads or saves anything. The data is only
private once the database itself refuses everyone else, which takes the steps below in
your Supabase dashboard. Do them in this order so the live site never stops working.

## 1. Create your login (Supabase dashboard)

1. Authentication → Users → Add user → Create new user.
2. Enter the email and password you want to sign in with, and tick **Auto Confirm User**.
3. Authentication → Sign In / Providers → Email: turn **off** "Allow new users to sign up",
   so nobody else can make an account.

## 2. Merge the pull request and sign in

Open the toolkit, sign in with the login from step 1, and check your agendas and 1:1s load.
Until step 3 the old open access still works, so nothing breaks in between.

## 3. Turn on row-level security (SQL Editor)

Replace `YOUR_LOGIN_EMAIL` with the email from step 1, then run:

```sql
-- Remove any existing policies on the table (they may allow public access)
do $$
declare p record;
begin
  for p in select policyname from pg_policies
           where schemaname = 'public' and tablename = 'toolkit_data'
  loop
    execute format('drop policy %I on public.toolkit_data', p.policyname);
  end loop;
end $$;

alter table public.toolkit_data enable row level security;

-- Only your signed-in account can read or change rows
create policy "owner_select" on public.toolkit_data
  for select to authenticated
  using ((select auth.jwt() ->> 'email') = 'YOUR_LOGIN_EMAIL');

create policy "owner_insert" on public.toolkit_data
  for insert to authenticated
  with check ((select auth.jwt() ->> 'email') = 'YOUR_LOGIN_EMAIL');

create policy "owner_update" on public.toolkit_data
  for update to authenticated
  using ((select auth.jwt() ->> 'email') = 'YOUR_LOGIN_EMAIL')
  with check ((select auth.jwt() ->> 'email') = 'YOUR_LOGIN_EMAIL');

create policy "owner_delete" on public.toolkit_data
  for delete to authenticated
  using ((select auth.jwt() ->> 'email') = 'YOUR_LOGIN_EMAIL');

-- The public (signed-out) role gets nothing
revoke all on public.toolkit_data from anon;
```

## 4. Check it

Open the toolkit in a private window without signing in: the 1:1 Prep tab should stay
empty and the sign-in box should show. Signed in, everything loads and saves as before.

## About the key in index.html

`SB_KEY` is Supabase's *publishable* key. It is meant to sit in a public page; once row-level
security is on it grants nothing by itself, so it doesn't need to be removed or rotated.
Never put a *secret* (`sb_secret_…`) or `service_role` key in this repo.
