# Configuration & Environment Variables

All environment-variable reads belong in **config files** — never in controllers, services, actions, or other application code. Application code reads configuration via the framework's `config(...)` accessor (or its equivalent in your stack).

## Rules

- Env reads happen only inside config files (`config/*.php`, `settings.py`, `config/*.ts`, etc).
- Application code always uses the config accessor to read values.
- Features and integrations are **off by default** — enable via env variable (e.g., `STRIPE_ENABLED=false`).
- Non-secret values get **sensible defaults**: `env('APP_TIMEZONE', 'UTC')`.
- Secrets (API keys, tokens) get **no default**: `env('STRIPE_SECRET')`. If the service is enabled, the secret must exist.
- Tests override config directly, never via `putenv()` or `$_ENV`.

## Prefer

```
// In config/services.php
'stripe' => [
    'secret' => env('STRIPE_SECRET'),         // no default — secret
    'enabled' => env('STRIPE_ENABLED', false), // off by default
],

// In application code
secret = config('services.stripe.secret')
if config('services.stripe.enabled'):
    ...
```

## Avoid

```
// Never in controllers/services/actions
secret = env('STRIPE_SECRET')                    // ← wrong, use config()
Mail::to(env('DEVOPS_EMAIL', 'devops@co.com'))   // ← wrong, wrap in config
```

## Timezone handling (when relevant)

- Database stores UTC.
- Display uses a separate display timezone.
- Models / serializers handle conversion at the boundary.
- Be careful when comparing dates or performing date math.

## Why

- One choke point for environment reads makes secret management auditable.
- Configuration is overridable in tests without process-environment hacks.
- Defaults live next to declarations — no hunting for "what does the missing variable do?"
