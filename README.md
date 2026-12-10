# Quartz

An AI learning tool that turns any topic into an article you can explore, listen to and quiz yourself on.

[Live site](https://www.tryquartz.wiki) · [Demo video](https://www.youtube.com/watch?v=Btb3EwG8fQQ)

![A Quartz article on quantum mechanics with linked concepts](docs/screenshot.png)

## What it does

- Search a topic and get an article streamed in, with every key concept linked. Click a link and the next article opens beside it.
- Simplify an article to a different explanation level, or ask questions about it in a chat.
- Listen instead of read: narration, or a two-host podcast generated from the article.
- Test yourself with a quiz and follow-up questions.
- Talk to it with voice transcription.

## How it works

I built Quartz on Next.js. The API routes call OpenAI for text, text-to-speech and transcription. Everything generated (articles, simplifications, podcasts, quizzes) is cached in Supabase by topic and model version for 30 days, so a topic someone has already opened loads without another model call. Audio files live in Supabase Storage.

Signed-out visitors get three articles per browser, free accounts get ten a day, and subscribers are unlimited through Stripe.

## Stack

Next.js 14, React 18, TypeScript, Tailwind CSS, OpenAI, Supabase (Postgres, Auth, Storage), Stripe.

## Run it locally

```bash
git clone https://github.com/anishkganesh/quartz.git
cd quartz
npm ci
cp .env.example .env.local   # then fill in your keys
npm run dev
```

Open http://localhost:3000. You need an OpenAI key and a Supabase project set up as described in [docs/database.md](docs/database.md).

## Notes

- AI-written articles and quizzes can contain mistakes, so check anything that matters against a real source.
- There are no automated tests yet.

## License

[MIT](LICENSE)
