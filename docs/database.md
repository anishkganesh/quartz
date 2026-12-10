# Database setup

Quartz doesn't ship a migration yet, so create these in your Supabase project before running it.

| Resource | Purpose |
| --- | --- |
| `quartz_articles` | Topic, article content, model version, creation time |
| `quartz_simplifications` | Topic and explanation level, content, model version |
| `quartz_audio` | Topic and simplification level, audio URL, model version |
| `quartz_podcasts` | Topic, script, audio URL, model version |
| `quartz_quiz_questions` | Topic and generated quiz questions |
| `quartz_related_questions` | Topic and follow-up questions |
| `quartz_usage` | Signed-in usage by user and date |
| `subscriptions` | Subscription state used by usage and Stripe handlers |
| `quartz-audio` storage bucket | Generated MP3 files exposed through public URLs |

The cache tables need a unique constraint on `(topic, model_version)`. Simplifications also include `level`, and audio also includes `simplification_level`. The column definitions are in the queries in `src/lib/` and the API routes.

Google sign-in needs a Supabase OAuth provider with redirect URLs for your local and deployed addresses. Billing needs a Stripe webhook pointing at `/api/stripe/webhook`.
