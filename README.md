# -
create table recipes (   id text primary key,   name text, category text, difficulty text,   time integer, image text, description text,   ingredients jsonb default '[]',   steps jsonb default '[]',   family_code text,   updated_at timestamptz default now() ); alter table recipes disable row level security;
