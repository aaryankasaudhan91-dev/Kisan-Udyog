<p align="center">
  <img src=".github/repo-card.png" alt="Krishi Udyog: WhatsApp crop helper that spots disease and warns before rain." width="100%" />
</p>

# Krishi Udyog

A WhatsApp assistant, in development, that aims to help smallholder farmers in India identify crop diseases and avoid spraying before rain.

## Status

This is an early prototype. The parts below exist as separate modules, but the WhatsApp message queue isn't connected to the AI steps yet, so incoming messages don't get a reply.

| Module | What it does |
| :-- | :-- |
| `src/index.ts` | Receives WhatsApp messages from Twilio and queues them |
| `src/gemini.ts` | Diagnoses a crop photo with Gemini and suggests treatments |
| `src/rag.ts` | Finds matching crop guidance to ground the diagnosis (three sample entries for now) |
| `src/safety.ts` | Removes chemical treatments from the advice when rain is likely within 48 hours |
| `src/cron.ts` | Checks the forecast at 6 AM daily and prepares Hindi or Marathi rain alerts |
| `src/bhashini.ts` | Connects to Bhashini for Indian-language speech |

## Built with

TypeScript, Express, LangChain, Gemini, Twilio, Bhashini, OpenWeather and SQLite.

## Run it locally

You need Node.js and ffmpeg.

```bash
git clone https://github.com/aaryankasaudhan91-dev/Kisan-Udyog.git
cd Kisan-Udyog
npm install
```

Create a `.env` file:

```env
GEMINI_API_KEY=
OPENWEATHER_API_KEY=
BHASHINI_API_KEY=
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_WHATSAPP_NUMBER=
```

Start the server, which listens on port 3000 unless you set `PORT`:

```bash
npx ts-node src/index.ts
```

Run the tests:

```bash
npx vitest run
```
