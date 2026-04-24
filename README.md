# clientes_uhuuu
create table clientes_uhuuu (   id uuid primary key default gen_random_uuid(),   nome text,   cpf text,   telefone text,   email text,   plano text,   valor numeric,   fidelidade boolean,   created_at timestamp default now() );
