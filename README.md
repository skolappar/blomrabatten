# Blomrabatten

Blomrabatten is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://blomrabatten.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/blomrabatten

> Ställ in längd och bredd så att Kottens blomrabatt får rätt omkrets och rätt area. Måtten svarar direkt när barnet trycker på pila.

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

Ställ in längd och bredd så att Kottens blomrabatt får rätt omkrets och rätt area. Måtten svarar direkt när barnet trycker på pila.

![Blomrabatten](public/kort.png)

**Spela:** https://blomrabatten.skolappar.org · **På Skolappar:** [skolappar.org/app/blomrabatten](https://www.skolappar.org/app/blomrabatten) · öppen källkod (MIT)

## Om appen

Blomrabatten är en övningsapp för matematik åk 4–6 där barnet hjälper Kotten att planera en blomrabatt genom att ställa in längd och bredd. Varje tryck på pila uppdaterar omkretsen och ytan i samma ögonblick, så barnet ser sambandet mellan måtten och talen innan det står skrivet.

Appen har tre nivåer med fem rabatter vardera, alltid med samma regel och bara svårigheten som ändras: nivå 1 tränar omkretsen (kanten runt: 2 × (längd + bredd)), nivå 2 tränar ytan (rutorna inuti: längd × bredd) och nivå 3 kräver båda samtidigt – den variant som brukar vara den svårögda delen av provuppgifterna. När talen stämmer fylls rabatten av blommor, en blomma per ruta, och Kotten firar med en stjärna. Ett felaktigt svar kostar inget: tallen svarar direkt och barnet får prova igen, och efter tio tryck utan mål läser appen upp en ledtråd av målets egna tal.

Lgr22, matematik åk 4–6 (MA.4-6.3.3, Geometri): ”Metoder för hur omkrets och area hos olika tvådimensionella geometriska figurer kan bestämmas och uppskattas.” Appen tränar de två måtten var för sig och sedan tillsammans med stigande svårighet över 15 uppgifter, och träna måtten både skrivna, lästa upp med förinspelad röst och ritade i rabattens rutnät. Citatet ur Lgr22 är ordagrant från Skolverket.

Inga konton, ingen reklam, inga länkar ut, inga uppgifter om barn. Allt är inkluderat: spelbar offline när sidan är laddad.

## Läroplanen

Blomrabatten följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 4–6 – Geometri:** Metoder för hur omkrets och area hos olika tvådimensionella geometriska figurer kan bestämmas och uppskattas. (MA.4-6.3.3)

## Om Skolappar

Blomrabatten är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Blomrabatten körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.cjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
