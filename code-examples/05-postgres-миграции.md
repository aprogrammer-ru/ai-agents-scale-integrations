# PostgreSQL: миграции для external_logins и payment_events

```sql
create table if not exists external_logins (
    id uuid primary key,
    user_id uuid not null references users(id),
    provider varchar(32) not null,
    provider_subject varchar(256) not null,
    created_at_utc timestamptz not null default now()
);

create unique index if not exists uq_external_logins_provider_subject
    on external_logins(provider, provider_subject);

create table if not exists payment_events (
    id uuid primary key,
    event_id varchar(128) not null,
    provider varchar(64) not null,
    payment_id uuid not null references payments(id),
    created_at_utc timestamptz not null default now()
);

create unique index if not exists uq_payment_events_event_id
    on payment_events(event_id);
```
