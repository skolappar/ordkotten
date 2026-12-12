# Ordkotten – ord och begrepp

Ordkotten – ord och begrepp is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://ordkotten.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/ordkotten

> Bildordbok och ordlekar för förskolan: tryck på saker i sex rum och hör orden med en/ett, hitta rätt bild och lek med motsatser.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Bildordbok och ordlekar för förskolan: tryck på saker i sex rum och hör orden med en/ett, hitta rätt bild och lek med motsatser.

![Ordkotten – ord och begrepp](https://www.skolappar.org/images/715585077c9ba2cd3fad022cb7f52566.png)

**Spela:** https://ordkotten.skolappar.org · **På Skolappar:** [skolappar.org/app/ordkotten](https://www.skolappar.org/app/ordkotten) · öppen källkod (MIT)

## Om appen

Ordkotten är en bildordbok för barn 3–5 år, särskilt värdefull för barn som lär sig svenska som andraspråk. I sex rum (köket, kläder, kroppen, leksaker, ute, mat) trycker barnet på en sak och Kotten säger ordet med en eller ett: "en mössa", "ett äpple". I lekarna Var är …? och Vad är det här? övar barnet att känna igen orden, och i Motsatser övar barnet stor och liten, full och tom, varm och kall. Allt läses upp, så barnet behöver inte kunna läsa. Under För vuxna finns tips för att prata om orden hemma på vilket språk som helst. Gratis, ingen reklam och inga köp.

## Läroplanen

Ordkotten är gjord för förskolan och utgår från förskolans läroplan, Lpfö 18.

- Förskolan ska ge varje barn förutsättningar att utveckla ett nyanserat talspråk, ordförråd och begrepp.
- Barn med ett annat modersmål än svenska ska få möjlighet att utveckla både det svenska språket och sitt
  modersmål (svenska som andraspråk, flerspråkighet). The adult view asks families to say the words in
  their own language too.
- Begrepp: stor–liten, full–tom, varm–kall.

## Om Skolappar

Ordkotten är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lpfö 18 för förskolan, Lgr22 för grundskolan), är gratis att använda och är öppen källkod. Ordkotten körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## For the adult (in the app, "För vuxna")

What is practised, three tips for talking about the words at home in any language, an "I dag" summary
from the device (rounds per game, words heard in the rooms), "Gratis – ingen reklam, inga köp, inget
sparas utanför enheten", and the voice attribution.

## Files

- `tasks.js` – the content (rooms and words with en/ett, the questions, opposites)
- `app.js` – the engine, from Skolappar's "grund" starter, extended with the rooms, picture choices,
  word bubbles, drag, recorded lines in sequence, Kotten's moods and the day's summary
- `ljud/` – 52 recorded lines (Shipholm `speak`, voice `omni`; text in `ljud/lines.json`)
- `bilder/` – pictures (SVG): 23 reused from the other förskola apps, 5 new from Shipholm `draw`
  (kopp, jacka, träd, tomt glas, glass), egg and carrot drawn by hand in the same style
- `kotten/` – the official Kotten pictures from skolappar.org/kotten/

No speechSynthesis; without sound the pictures still glow in order and the words are written for the
adult. Progress (levels, rounds, today) is kept only in `localStorage`. Play data via
`window.skolappar?.event(...)`: `round_start`, `level`, `hint`, `round_done`, `sound_off` (a room counts
as a round, done at 100 % when all four words are heard).

Voice: OmniVoice (k2-fsa, CC BY-NC) – the full attribution is in the app's "För vuxna".

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
