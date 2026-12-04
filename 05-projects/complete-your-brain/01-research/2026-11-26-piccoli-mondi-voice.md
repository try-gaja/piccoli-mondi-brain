---
status: emergent
scope: company
description: "Piccoli Mondi voice evidence from 19 public sources"
last-reviewed: 2026-11-26
tags: [research, onboarding]
related: []
---

# Piccoli Mondi, voice from public sources

Fetched 2026-11-26, 19 new sources, on top of the five evidence files of the same day (company, competitors, audience, audience-deep, narrative), which are not repeated here. The site holds only a newsletter sign-up and one form, so the voice is read from the founder's LinkedIn posts, the company page, and the site's few lines. The look is read from the compiled stylesheet and the scraper's branding format only as a cross-check. No press kit or brand site exists: none was found by search and none is linked from the site. The visual identity of the YouTube and Instagram channels, TikTok and the ad libraries (no ad of the company found in the narrative file) was not read here.

## 02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md

### Logo
- Logo file, a dark grey bold italic "PM" with a trademark sign, 512 x 114 pixels, PNG with transparency; read by eye after download, the grey is near #2c2c2c · observed · https://cdn.prod.website-files.com/67a38f1dfde90bbc1b559ae9/685981a38bad2e4872e9b4c0_logo-piccoli-mondi.png · file downloaded 2026-11-26
- A smaller copy of the same file: https://cdn.prod.website-files.com/67a38f1dfde90bbc1b559ae9/685981a38bad2e4872e9b4c0_logo-piccoli-mondi-p-500.png · observed · home page HTML
- Favicon: https://cdn.prod.website-files.com/67a38f1dfde90bbc1b559ae9/6859843797da5c529ad22ffd_piccoli-mondi_favicon%20(3).png · observed · home page HTML. Webclip: https://cdn.prod.website-files.com/67a38f1dfde90bbc1b559ae9/68598494124eda6d8794d710_piccoli-mondi_webclip%20(3).png · observed · home page HTML
- Open Graph image of the newsletter page: https://cdn.prod.website-files.com/67a38f1dfde90bbc1b559ae9/685189508fdd228b2cf5edc8_f8a75775d64fa7261d32f92fc1675535_openGraph-image_newsletter.png · observed · home page HTML
- The name is written with the trademark sign on the site, "Newsletter Piccoli Mondi™", and without it on LinkedIn, "Piccoli Mondi" · observed · https://www.piccolimondi.it/ ; https://linkedin.com/company/piccoli-mondi
- Press kit, brand book, brand site: Not found (search "Piccoli Mondi press kit brand guidelines logo download media kit" on 2026-11-26 returned the home page, the LinkedIn page and unrelated companies). Downloads made: 1 (the logo), none of a kit.

### Colours
The stylesheet defines these brand tokens in `:root`, named by the company in Italian and English. Counts are how many times each token is referenced through `var(--_brand---...)` in the 126,864 characters of the compiled stylesheet. · observed · https://cdn.prod.website-files.com/67a38f1dfde90bbc1b559ae9/css/piccoli-mondi.webflow.shared.1130a02b7.min.css · fetched with curl 2026-11-26

| Token (company's own name) | Hex | var() uses | Where it appears |
|---|---|---|---|
| primary-cyan | #fe6fa4 (a pink, the token name says cyan) | 22 | the primary button background on both pages, per the scraper cross-check |
| white | white | 15 | text on the dark pages |
| text-primary | #0e0e0c | 15 | text on the light page, the primary button text |
| background-color | #141414 | 9 | page background of /founder (dark scheme) |
| giallo-primario | #ffde5d | 6 | yellow, no use confirmed on the two pages read |
| text-secondary | #1e1e1eb3 | 4 | secondary text |
| secondary-cyan | #fe6b39 (an orange red) | 4 | second accent |
| rosa-primario | #ff8bbc | 2 | |
| verde-primario | #7bd4af | 1 | |
| background-color-darker | #f5f3ea | 1 | cream |
| azurro-primario | #98d9f3 | 1 | |
| arancione-primario | #ffad46 | 1 | |

- Tokens defined with no reference counted: darker-cyan #fc4313, rosso-primario #ff6152, and the "lighter" tints giallo #fff8df, verde #e5f6ef, azzurro #eaf7fd, rosa #ffe8f2, arancione #ffefda, rosso #ffdfdc · observed · same stylesheet
- Neutral tokens: border default #d9d9d9, border brand #2c2c2c, text brand #2c2c2c, text secondary #757575, border neutral #303030, disabled text #b3b3b3 · observed · same stylesheet
- Raw hex frequency across the whole stylesheet, for the record: #fff 48, #3898ec 24, #ddd 24, #fafafa 21, #999 20, #e6e6e6 15, #141414 14, #000 12, #222 11, #f5f5f5 8, #fe6fa4 3 · observed · same stylesheet. The #3898ec, #ddd, #fafafa and #999 are the defaults of Webflow's own form and button rules (".w-button{... background-color:#3898ec ...}"), which the page does not use as brand: the site did not retheme those rules. #fe6fa4 is written as a literal three times and referenced 22 times through its token.
- The brand colour by the stylesheet's count is #fe6fa4. Its dark states are not in the file.

### Typefaces
- One family for headings and body: "Neue Haas Display" with the stack `"Neue Haas Display",Arial,sans-serif` set in both `--body--font-family` and `--body--font-family-secondary` · observed · same stylesheet
- Weights loaded by the company's own @font-face rules, self-hosted as .ttf on the Webflow CDN: 300 normal (Light), 400 normal (Medium file), 700 normal (Bold), 700 italic (BoldItalic) · observed · same stylesheet. Tokens declare heading weight 600px, title weight 700px, body 400px and 600px strong (written with a "px" unit, a Webflow slip) · observed · same stylesheet
- Sizes: title 48px, heading 24px, body 16px, small 14px; radius 8px; spacing steps 8, 12, 16px · observed · same stylesheet
- The Google Fonts loader on the home page requests "Open Sans" (300 to 800) and "Montserrat" (100 to 900) with italics: `WebFont.load({ google: { families: ["Open Sans:300,300italic,400,...","Montserrat:100,...,900italic"] }})`. Open Sans is referenced in 5 stylesheet rules and Montserrat in 1, all of them Webflow form defaults; neither is used by the brand tokens · observed · https://www.piccolimondi.it/ HTML, fetched with curl 2026-11-26

### Design system
- No public UI kit: the tokens are the company's own (`--_brand---giallo-primario`, `--_brand---primary-cyan`), built in Webflow, and the framework returned by the scraper is "custom" · observed · stylesheet and scraper. The brand colour lives in tokens, so there is something to hand a designer.

### Scraper cross-check (kept as returned, not the source)
- Home page: colorScheme "light"; primary "#FE6FA4", secondary "#FF996B", accent "#FF996B", background "#F5F5F5", textPrimary "#0E0E0C", link "#FF996B"; font "Neue Haas Display"; h1 and h2 "40px", body "14px"; buttonPrimary background "#FE6FA4" with text "#0E0E0C" and radius 8px; personality "playful", energy "low", confidence overall 0.98 · observed · https://www.piccolimondi.it/ · Firecrawl branding
- /founder: colorScheme "dark"; same primary "#FE6FA4" and "#FF996B"; background "#141414"; textPrimary "#FFFFFF"; body "16px"; personality "playful", energy "high", targetAudience "creative professionals" (the home page read gave "general consumers" with energy "low") · observed · https://www.piccolimondi.it/founder · Firecrawl branding
- Logo, favicon and OG image URLs returned by the scraper are the same as above.

### Voice, the site's own lines
- "Newsletter Piccoli Mondi™" · "Unisciti" · "Studia i brand di domani" · "Storie, strategie e prodotti delle startup più interessanti del mondo." · said · https://www.piccolimondi.it/ · fetched
- Confirmation and error lines: "Grazie! controlla la tua mail per confermare la tua iscrizione." and "Oops! Qualcosa è andato storto, riprova." · said · https://www.piccolimondi.it/
- "Candida il tuo mondo per collaborare con noi 🌍" and "Raccontaci il tuo progetto per entrare a far parte di un ecosistema di giovani talenti dove le idee possono finalmente diventare realtà!" · said · https://www.piccolimondi.it/founder
- Thank-you state: "Grande!" · "Verrai contattato dal team di Piccoli Mondi dopo aver analizzato il tuo progetto." · "Non smettere mai di inseguire i tuoi sogni ✨" · said · https://www.piccolimondi.it/founder
- Error state: "Si è verificato un errore durante l'invio del form. Riprova!" · said · https://www.piccolimondi.it/founder
- The site speaks in the informal second person ("Unisciti", "Candida", "Raccontaci", "Verrai contattato"), with the tu form and the 🌍 and ✨ emoji, and the thank-you line is addressed to a founder applying, never to a paying company · observed · both pages
- Brand mentions: no "about" route; the /founder page carries a photo with an alt text describing "Niccolò, founder di Piccoli Mondi, seduto ad una scrivania circondato da libri e un laptop ... Dietro di lui, una mappa del mondo" · observed · https://www.piccolimondi.it/founder

### Voice principles, as read from the founder's own posts (all said by the company's founder, quoted whole)
- Capital letters mark the word that carries the promise: "Ho lasciato la Bocconi a 18 anni con un sogno FOLLE in testa..." then "Creare l'azienda che avrei voluto trovare, partendo COMPLETAMENTE da ZERO." · said · founder post 2026-10-05 · https://it.linkedin.com/posts/niccol%C3%B2-sebastian-cino-852a001b6_ho-lasciato-la-bocconi-a-18-anni-con-un-sogno-activity-7512838057746911232-P1iC
- A fixed title formula, a number or a leap, a flag emoji, a vertical bar and the guest: "Da ZERO a €100 MILIONI in Italia 🇮🇹 | La VERA STORIA di Paolo De Nadai" · said · founder post 2026-10-25 · https://it.linkedin.com/posts/niccol%C3%B2-sebastian-cino-852a001b6_da-zero-a-100-milioni-in-italia-la-activity-7520093477960044544-C6TJ . Also "Dall'ARRESTO a €240 MILIONI all'ANNO 🏗️ | La VERA STORIA di Federico Nessi" (reshared by Eternoo 2026-07-14) · said · https://it.linkedin.com/posts/eternoo_se-volete-scoprire-qualcosa-di-pi%C3%B9-sulla-activity-7482820701083713536-PX10 ; "Ha Lasciato GOLDMAN SACHS per SCALARE una Start-Up in Italia 🇮🇹" · said · 2026-10-30 · https://it.linkedin.com/posts/niccol%C3%B2-sebastian-cino-852a001b6_ha-lasciato-goldman-sachs-per-scalare-una-activity-7521920099348324352-pBBG
- Gratitude and warmth close almost every post, with 🌍 and a heart: "Grazie Paolo Fois e tutta Lexroom per la fiducia ❤️" · said · 2026-05-19 · https://it.linkedin.com/posts/niccol%C3%B2-sebastian-cino-852a001b6_lexroom-round-da-50-milioni-da-zero-activity-7462495023486459904-GFPQ ; "Grazie Marco Ogliengo e Francesco Scalambrino per aver alzato il livello, ne avevamo incredibilmente bisogno! 🫡🌍" · said · 2026-10-19 · https://it.linkedin.com/posts/niccol%C3%B2-sebastian-cino-852a001b6_founder-ceo-di-jet-hr-marco-ogliengo-activity-7517876964402327553-nQo9
- Sign-offs are slogans and the post is signed with the first name: "AVANTI TUTTA" · said · 2026-11-08 · https://it.linkedin.com/posts/niccol%C3%B2-sebastian-cino-852a001b6_100-milioni-da-investire-in-startup-activity-7525171494218309632-r68x ; "Avanti 2026 🚀 Niccolò" · said · 2026-01-07 · https://it.linkedin.com/posts/niccol%C3%B2-sebastian-cino-852a001b6_lezioni-dal-2025-1-dopo-aver-lasciato-l-activity-7414715459641532416-A3tl ; "We did it again 🔥 LFG" · said · 2026-10-19 · Jet HR URL above
- Candour about imperfection, with a laugh: "Inizia ufficialmente la serie vlog di Piccoli Mondi, è ancora tutto molto cringe, miglioreremo." · said · 2026-09-21 · https://it.linkedin.com/posts/niccol%C3%B2-sebastian-cino-852a001b6_build-in-public-vlog-01-inizia-ufficialmente-activity-7507750226837942272-RXeK ; "( scusate se abbiamo intasato Linkedin 😅 )" · said · 2026-05-19 · Lexroom URL above ; "(Roma sei bellissima, ma non posso salvarti io) 🏙️" · said · 2026-01-07 · Lezioni URL above
- Numbered lists whose items start with an upper-case label and a colon: "1) IDEA: Come nasce l'idea di portare la Pasta nel QSR in Spagna 🇪🇸" and "5) CONSIGLI: Mindset e conoscenze fondamentali per creare il proprio Mondo 🌍" · said · 2026-07-09 · https://it.linkedin.com/posts/niccol%C3%B2-sebastian-cino-852a001b6_relleno-da-zero-a-5000000-milioni-di-activity-7480917035959590912-lQKd
- A story told as a clock and then as a lesson in numbered points, with the author present in it: "Venerdì alle 21:00 ricevo una chiamata da Paolo Fois, che mi chiede di realizzare un video lancio per l'acquisizione di due nuove aziende…" then "1) Quando Lexroom chiama tu rispondi, punto, sei qui per questo." and "2) Se pensi di avere il team migliore d'Italia, una Campagna in meno di 24H si può fare: DIMOSTRALO" · said · 2026-09-09 · https://it.linkedin.com/posts/niccol%C3%B2-sebastian-cino-852a001b6_made-in-24h-venerd%C3%AC-alle-2100-ricevo-activity-7503414473047699457-zWPE
- Short posts that carry only a title and a link are the usual case, the long ones are the exception: "Fuori ora su Youtube 🌍 Paolo De Nadai | Fondatore di WeRoad" · said · 2026-10-24 · https://it.linkedin.com/posts/niccol%C3%B2-sebastian-cino-852a001b6_fuori-ora-su-youtube-paolo-de-nadai-activity-7519809217072140288-eWVB ; "€100 MILIONI DA INVESTIRE IN STARTUP🇮🇹 | Italian Founders Fund Fuori Ora su Youtube 🌍" · said · 2026-11-07 · https://www.linkedin.com/posts/niccol%C3%B2-sebastian-cino-852a001b6_100-milioni-da-investire-in-startup-activity-7524875843861692416-Y8yZ
- Where a third party writes about the company, the register is analytic and long, which is a different voice: "Italian Founders Fund ha chiuso il suo primo fondo a 100 milioni. La storia è raccontata nell'ultima puntata di Piccoli Mondi." · reported · Matteo Fabbrini 2026-11-11 · https://it.linkedin.com/posts/matteofabbrini_italian-founders-fund-ha-chiuso-il-suo-primo-activity-7526185382300774400-ychb ; "Non ho investito in un podcast. Ho investito in una persona che riesce a farsi dire di sì da chiunque." · reported · Simone Rizzo 2026-08-22 · https://it.linkedin.com/posts/simonerizzo98_non-ho-investito-in-un-podcast-ho-investito-activity-7496892971980677120--Qai
- The company page's own register, in the two posts indexed, is short, first person plural and emoji-led: "Vorrei creare l'ecosistema imprenditoriale che non ho trovato a 21 anni. Ho realizzato un video per raccontare la nostra missione! Piccoli Mondi 💫🌍" · said · company post 2025-04-22 · https://it.linkedin.com/posts/piccoli-mondi_ho-lasciato-la-bocconi-per-creare-un-start-up-activity-7320446287525359616-B4Ls (the sentence is the founder's "Vorrei", published by the company page)

## 02-wiki/01-product-marketing/01-context/01-messaging/taglines.md

- Main line of the site and the newsletter: "Studia i brand di domani" with the line under it "Storie, strategie e prodotti delle startup più interessanti del mondo." · said · https://www.piccolimondi.it/
- Home page title and meta description: "Newsletter Piccoli Mondi™" and "Storie, strategie e prodotti delle startup più interessanti al mondo. Iscriviti alla newsletter di Piccoli Mondi™." · said · https://www.piccolimondi.it/ · the meta description says "al mondo" where the visible line says "del mondo"
- Public phrase on LinkedIn: "Piccoli Mondi sta creando un ecosistema imprenditoriale per aiutarti a trasformare le tue idee in realtà. Talenti, informazioni e risorse. Unisciti alla community." · said · https://linkedin.com/company/piccoli-mondi
- Public phrase on YouTube: "Dentro i brand del futuro 📝" · said · https://www.youtube.com/@piccolimondi/about (company file)
- LinkedIn profile "About" of the founder: "La missione di Piccoli Mondi è di creare un ecosistema di talenti, informazioni e risorse per trasformare le idee di imprenditoria in realtà." · said · https://linkedin.com/in/niccol%C3%B2-sebastian-cino-852a001b6
- /founder headline and the line under it: "Candida il tuo mondo per collaborare con noi 🌍" and "Raccontaci il tuo progetto per entrare a far parte di un ecosistema di giovani talenti dove le idee possono finalmente diventare realtà!" · said · https://www.piccolimondi.it/founder (title tag: "Entra in Piccoli Mondi 🌍 Candida il tuo progetto")
- Recurring rallying phrases, the closest thing to a company slogan: "AVANTI TUTTA", "la missione continua 🌍", "Avanti 2026 🚀" · said · founder posts, URLs above
- Pages of the site: two, the home and /founder, plus /privacy-policy (HTTP 200, not read); no pricing, about or careers page · observed · https://www.piccolimondi.it/ links

Not found: a tagline line that speaks to a company that could pay, a pricing, about or careers page, an elevator line for a buyer.

## 02-wiki/02-demand-generation/01-context/04-content/pillars.md

What was published, grouped. Posts read for this file or quoted in the earlier files, 23 in all, from 2025-04-22 to 2026-11-10, the founder's unless stated. The three groups below hold 21 of them. The mapping to the order of the pillars page is the page writer's; the groups are given with counts and the subject that recurs.

**Group 1, the stories of other people's companies (what the pillars page calls the problem, P1, seen from the audience side).** 11 posts: Nude Project (2026-04-08), Serenis (2026-04-27), Lexroom episode (2026-05-19), Relleno (2026-07-09), Eternoo and Federico Nessi (2026-07, reshared 2026-07-14), Talent Garden (2026-09-28), Jet HR (2026-10-17 and 2026-10-19), WeRoad (2026-10-24 and 2026-10-25), Goldman Sachs leaver (2026-10-30), Italian Founders Fund (2026-11-07 and 2026-11-08). The recurring subject is how a founder in Italy built a company from zero, with a number in the title.
- "Per dimostrare ogni giorno cosa si può fare, partendo da questo paese 🌍" · said · 2026-10-25, WeRoad URL above (the sentence reads "Grazie a tutto il team di WeRoad, ScuolaZoo, BRUM Patenti e OneDay Group per dimostrare ogni giorno cosa si può fare, partendo da questo paese 🌍")
- "Il talento non ci manca. Ci manca l'infrastruttura intorno al talento." · reported · Simone Rizzo 2026-08-22, URL above
- The buyer-side problem, a company that has a milestone and no distribution of its own, is not stated by the company on any post read. The nearest line is the founder's thesis, "Media e distribuzione sono il futuro. I prodotti ... stanno diventando una commodity. Generare attenzione e costruire una community è la chiave per mantenere il CAC basso." · said · 2026-01-07, Lezioni URL above

**Group 2, the offer to companies (P2).** 3 posts speak to a company that could pay: the Lexroom Series B announcement ("noi di Piccoli Mondi siamo estremamente fieri di aver creato e prodotto il Video Announcement del Round", 2026-05-19, Lexroom URL above), Made in 24H (2026-09-09, URL above) and the call for partners ("Stiamo cercando aziende che credano in questa missione con cui costruire partnership media di lungo periodo 🌍", 2026-01-07, Lezioni URL above). A fourth, the "ADV" line of the Serenis post (2026-04-27, company file), is a sponsor read. Every other post speaks to the audience.
- "Quando Lexroom chiama tu rispondi, punto, sei qui per questo." · said · 2026-09-09, Made in 24H URL above (a client story told by the producer, as proof of speed)
- The client's own side of it, in public: "Bomba 💣 è stato super!! Grazie a voi per il supporto 🚀 🌍" · said · Paolo Fois, comment on 2026-05-19 (narrative file)

**Group 3, the people building the company (P3).** 7 posts: the mission video (company page 2025-04-22), "Conosci qualcuno? Mandaci un messaggio!" (company page 2025-04-25, 29 reactions), Lezioni dal 2025 (2026-01-07), the hiring post (2026-04-19), the round and the Milan office (2026-07-28), the teaser (2026-09-13) and the Build in Public vlog (2026-09-21), the founder special with Federico Nessi (2026-10-05). The recurring subjects are the decision to leave university, loneliness as a solo founder, the round and the investors, hiring, and building in public.
- "Da solo founder ho sofferto molto la solitudine e la complessità di non avere qualcuno su cui poter contare davvero." · said · 2026-01-07, Lezioni URL above
- "Abbiamo raccolto €400'000 per scalare Piccoli Mondi 🌍" · said · 2026-07-28 · https://it.linkedin.com/posts/niccol%C3%B2-sebastian-cino-852a001b6_abbiamo-raccolto-400000-per-scalare-piccoli-activity-7487927153578184707-_eCy
- "Cerchiamo figure full-time a Milano per scalare Piccoli Mondi in Italia e all'estero (big news coming soon 👀)." · said · 2026-04-19 · https://it.linkedin.com/posts/niccol%C3%B2-sebastian-cino-852a001b6_il-team-di-piccoli-mondi-sta-per-crescere-activity-7451690295714570240-0t0G

### Founder viewpoints, who publishes and as what
- Niccolò Sebastian Cino, Founder: writes in his own name and for the company at once, in the first person singular and plural ("Abbiamo raccolto", "Ho lasciato la Bocconi"), and signs "Niccolò" or "N". Subjects that are his alone: the story of leaving Bocconi at 18, the solo founder's loneliness, the round, the hosting of the guests, the Lexroom client calls. 12 own posts between 2026-09-09 and 2026-11-08 · said/observed · URLs above
- Piccoli Mondi company page: 2 posts indexed, both 2025-04 (2025-04-22, 20 reactions; 2025-04-25, 29 reactions), the first in the founder's voice ("Vorrei creare..."). No later own post was found in the indexed copy of the page (2,758 followers). Whether the page reshares is not shown by that copy; the founder's profile shows that he reshares others (Lexroom "See you next Tuesday", 2026-11-06; IFF, 2026-11-09). The page is a signature of the founder rather than a voice of its own · observed · https://linkedin.com/company/piccoli-mondi (search-indexed copy, last post visible 2025-04-25; the page itself was not opened in a browser)
- Federico Nessi (Founder and CEO of Saikoo, CEO of Eternoo, investor in Piccoli Mondi): posts about the company as an investor and as a guest, "Perché ho investito in Piccoli Mondi? ⚡️🌍" · reported · 2026-07-29 · https://it.linkedin.com/posts/federico-nessi-58202942_perch%C3%A9-ho-investito-in-piccoli-mondi-activity-7488170166397181952-Szgs
- Marco Beghi (Head of Production), Nicolò Barbini (Business Development & Partnerships): no post about the company found in the sources read; the roles are in the company file · not found
- Roles the company's own record names, from the hiring post of 2026-04-19: AI-native CTO, GTM engineer, Head of Sales ("solida esperienza in media/SaaS/servizi B2B"), Creative Director ("media, eventi e creatività a 360°") · said · hiring URL above. Only the founder publishes today, so what each function should publish is a proposal for the page, not an observation.

Not found: a post by the Head of Production or the Business Development lead, a post by the company page after 2025-04-25, a post of any person written for a company that could pay other than the three of Group 2.

## 02-wiki/02-demand-generation/01-context/04-content/subtopics.md

Recurring angles inside each group, counted in the 23 posts. Three per group, each argued in the company's own words. The labels are mine, for the page writer to rename.

**Group 1, stories of other companies**
- 1.1 "Zero to a number, in Italy": the title carries a leap and a figure. 11 posts. "Da ZERO a €100 MILIONI in Italia 🇮🇹" (2026-10-25), "Relleno: Da Zero a €5'000'000 Milioni di Pasta a 25 Anni🍝🇮🇹" (2026-07-09, Relleno URL above), "Da ZERO ad €1 Miliardo in Italia 🇮🇹" (2026-10-19, Jet HR URL above)
- 1.2 "The real story behind the founder": "La VERA STORIA di ..." and the turning point in the founder's life. 4 posts: Paolo De Nadai, Federico Nessi, Goldman Sachs leaver, Talent Garden (2026-09-28). "Ha Lasciato GOLDMAN SACHS per SCALARE una Start-Up in Italia 🇮🇹" (2026-10-30)
- 1.3 "Capital and ecosystem in Italy": funds and angels. 3 posts: Italian Founders Fund ("€100 MILIONI DA INVESTIRE IN STARTUP", 2026-11-07 and 2026-11-08), the reaction of third parties (Matteo Fabbrini 2026-11-11, "La storia è raccontata nell'ultima puntata di Piccoli Mondi."), Federico Nessi on why he invested

**Group 2, the offer to companies**
- 2.1 "A launch built as a video and an episode": 2 posts, the Lexroom Series B (2026-05-19) and the Italian Founders Fund fund close (2026-11-07)
- 2.2 "Speed": 1 post, "Se pensi di avere il team migliore d'Italia, una Campagna in meno di 24H si può fare: DIMOSTRALO" (2026-09-09)
- 2.3 "A long media partnership or a sponsor read": 2 posts, "partnership media di lungo periodo 🌍" (2026-01-07) and "📍ADV: Per prepararci a tutte le puntate usiamo Saikoo" (2026-04-27, company file)

**Group 3, the people**
- 3.1 "The founder's decision and what it costs": 3 posts, Bocconi at 18 (2026-10-05), loneliness and Milan (2026-01-07), the founder special
- 3.2 "Hiring and the team": 3 posts, roles (2026-04-19), the Milan office and applications (2026-07-28), "un team di 15 persone" (2026-10-05)
- 3.3 "Build in public, imperfect on purpose": 2 posts, the vlog (2026-09-21), the new-podcast teaser (2026-09-13, 343 reactions, 26 comments, "NUOVO PODCAST di Piccoli Mondi 🇮🇹"). A viewer wrote "penso di aver guardato questo teaser 50 volte, se questa è la partenza sono curioso di vedere cosa combinerete!" · reported · Marcello Raimondi comment 2026-09-14 · https://it.linkedin.com/posts/niccol%C3%B2-sebastian-cino-852a001b6_nuovo-podcast-di-piccoli-mondi-activity-7504860295195054080-_v5i

A series is visible: "Build in Public" vlogs (Vlog 01 on 2026-09-21; Ep. 02 on Instagram 2026-11-05, company file), the "Da ZERO a ..." titles, "La VERA STORIA di ...", and "Made in 24H" as a one-off label · observed · URLs above.

## 02-wiki/02-demand-generation/01-context/04-content/funnel.md

### What each post asks the reader to do
- Watch: "Fuori ora su Youtube 🌍", "Youtube: https://lnkd.in/dgs5cBc9", "Spotify: https://lnkd.in/dtYXEqe5", "Buona visione:)" · said · 2026-10-24, 2026-10-25, 2026-10-19, 2026-09-21, URLs above. Two verbs are not used for the same action: the post says "Fuori ora" and the title says what is in it; the link is raw in the text, and on the third-party post it goes in the first comment ("Nel primo commento il link al video", Matteo Fabbrini 2026-11-11 · reported)
- Apply or join: "Link per le candidature" (2026-07-28), "Mandaci i tuoi lavori, raccontaci chi sei e come pensi di essere la persona giusta per noi 🌍" (2026-04-19), "Conosci qualcuno? Mandaci un messaggio!" (company page 2025-04-25), the /founder form "Candida il tuo mondo per collaborare con noi 🌍", the newsletter "Unisciti" · said · URLs above. These are asks of the talent and the founder who applies, and the first and last verbs differ ("Candida", "Unisciti")
- Subscribe: "ISCRIVITI AL CANALE PER AIUTARE LA MISSIONE 🌍" · said · https://www.youtube.com/@piccolimondi/about (company file)
- Contact as a company: "Proposte commerciali" with an email on the YouTube description (company file), and "Stiamo cercando aziende che credano in questa missione con cui costruire partnership media di lungo periodo 🌍" with no link or verb for the reader (2026-01-07; a reader asked in the comments how partnerships are structured, no reply visible, company file)
- Buy with a code: "P.S se vuoi provare Saikoo, il mitico Micael Saillen ha creato appositamente il codice PICCOLIMONDI per avere uno sconto del 10%... FATE VOI" · said · reshare of 2026-07-14, Eternoo URL above
- Join a conversation: a question to the reader appears only on third-party posts ("Se doveste mettere soldi vostri domani, guardereste prima il prodotto o la persona? 👇", Simone Rizzo, reported). The founder's own posts end with thanks, a slogan or a link and ask no question · observed · URLs above

### What the company gives away
- The episodes themselves on YouTube and Spotify, free; the newsletter ("Studia i brand di domani", free sign-up); the vlog series; the channel for the second brand "Fondatori" · observed · site, company file
- A 10 percent discount code of a sponsor, PICCOLIMONDI, for Saikoo · said · Eternoo URL above
- No guide, template, audit, webinar, calculator or media kit; no keyword-in-comment mechanic ("scrivi X nei commenti") · observed · all posts read (narrative file found the same)

### The rhythm
- The founder's own posts found between 2026-09-09 and 2026-11-08, 61 days: 2026-09-09, 2026-09-13, 2026-09-21, 2026-09-28, 2026-10-05, 2026-10-17, 2026-10-19, 2026-10-24, 2026-10-25, 2026-10-30, 2026-11-07, 2026-11-08, 12 posts, about 1.4 a week, with one episode post a week as the backbone and a gap of 6 to 8 days in September, then two posts in the same two days around an episode (Jet HR 10-17 and 10-19; WeRoad 10-24 and 10-25; IFF 11-07 and 11-08). The posts of 2026-10-17 and 2026-10-19 are the same episode announced twice · observed · URLs above (search-indexed, possibly not every post)
- Longer gaps earlier in the year: 2026-04-08, 2026-04-19, 2026-04-27, 2026-05-19, 2026-07-09, 2026-07-14, 2026-07-28 are the posts found, so about 3 a month from April to July, with none found in June or in August (the 2026-08-22 post is Simone Rizzo's) · observed · URLs above
- Company page: no post found after 2025-04-25; before that 2 posts in 4 days · observed · https://linkedin.com/company/piccoli-mondi
- Episodes on YouTube: "Podcast Fondatori" 54 to 87 minutes, "Start-Up" 11 to 19 minutes, a documentary 24H format, a vlog series, all from the company file · observed

Not found: a posting calendar, a stated schedule, a company-page cadence after 2025-04, a post time of day, a measured posts-per-week for Instagram and TikTok (TikTok did not render, company file).

## Conflicts
- Brand secondary colour: the scraper returns secondary and accent "#FF996B" and link "#FF996B" on both pages (https://www.piccolimondi.it/ and /founder) against a stylesheet that contains no #ff996b at all and holds "secondary-cyan" at #fe6b39, "arancione-primario" at #ffad46 and "rosa-primario" at #ff8bbc. The files win; the scraper's value is recorded as a derived guess.
- Brand colour name: the token "primary-cyan" holds #fe6fa4, a pink, and "secondary-cyan" holds #fe6b39, an orange red; nothing in the file is cyan. Recorded, not resolved.
- Home page background: the scraper returns "#F5F5F5" for the light home page and "#141414" for /founder; the stylesheet has #141414 as the token "background-color" (9 uses) and #f5f3ea as "background-color-darker" (1 use), and #f5f5f5 appears 8 times as a literal.
- Body size: "14px" on the home page and "16px" on /founder (scraper) against a stylesheet token `--body--size-medium:16px` and `--body--size-small:14px`.
- Headline size: "40px" for h1 and h2 (scraper) against a stylesheet token `--title-page--size-base:48px`.
- Personality: "playful", energy "low", targetAudience "general consumers" (home page) against "playful", energy "high", "creative professionals" (/founder), both from the same scraper.
- Tagline wording: "Storie, strategie e prodotti delle startup più interessanti del mondo." (visible line) against "...più interessanti al mondo." (meta description), same page.
- Company page and the founder: the company page's 2025-04-22 post is signed in the first person singular ("Vorrei creare l'ecosistema... che non ho trovato a 21 anni") by the company account and is the same sentence as the founder's later posts ("Vorrei creare l'ecosistema imprenditoriale che non ho trovato a 21 anni." in the company file), a block of copy on two surfaces.
- Name and label: "Piccoli Mondi" and "Piccoli Mondi™" (site); "Fondatori" and "Podcast Fondatori" for the show, which the founder says is moving to the Fondatori channel in the special episode (company file), while the 2026-09-13 teaser says "NUOVO PODCAST di Piccoli Mondi".
- Posting count: the founder's profile lists reshares and own posts together; the post counts above are of own posts found by search and are a floor.

## Outside the checklist
- Meta and LinkedIn ad copy: none of the company's own found (narrative file); the ad copy that exists is Lexroom's ("On the record", the German webinar "Mehr Mandate in der gleichen Arbeitszeit"), which is the client's voice and not the company's · observed · narrative file · none
- The 2026-04-19 job post says "big news coming soon 👀" about scaling in Italy and abroad, and a startup and VC database ("il database di startup e VC più grande d'Europa") · said · hiring URL above · offer, later questions
- Matteo Fabbrini's summary of the IFF episode gives a concrete timeline ("Il progetto parte a gennaio 2023. A novembre 2023 il primo closing, a 30 milioni. A maggio 2026 la chiusura finale, a 100.") · reported · https://it.linkedin.com/posts/matteofabbrini_italian-founders-fund-ha-chiuso-il-suo-primo-activity-7526185382300774400-ychb · audience (a guest's buyers writing the post for the company)
- Italian Founders Fund wrote its own English post about the Piccoli Mondi episode, with the phrases "Acting as an Outsourced BD & Talent Team" and "Building an Italian Startup Mafia" ("A big thank you to Piccoli Mondi and Niccolò Sebastian Cino for the great work, it was a real pleasure!") · reported · https://www.linkedin.com/posts/italianfoundersfund_what-does-it-truly-take-to-build-a-thriving-activity-7525521196894052352-FaMA · audience, narrative (a client voice for the proof)
- Third-party praise for the Lexroom video: "The videos are beautifully crafted. The music, the editing, the pacing, everything feels intentional and professional." · reported · Umberto Azadi 2026-02-03 · https://www.linkedin.com/posts/umberto-azadi_the-human-i-am-proud-to-know-this-week-is-activity-7424374805824532480-PFjH · narrative (a reader's view of the production quality, said of the channel)
- Juan Ramos on the Lexroom video: "I just watched the Piccoli Mondi video where Paolo Fois announces the $50M Series B led by Left Lane Capital." · reported · 2026-05-19 · https://www.linkedin.com/posts/juan-ramos-b2036a308_ok-i-know-youve-opened-linkedin-this-morning-activity-7462566035410522112-pxln · narrative
- Company record: registered office in Roma, Via Ludovico di Monreale 7, share capital 1,295.00 euro, ATECO 62.1 (computer programming) · observed · https://aziende.money.it/aziende/piccoli-mondi-srls-17205961000 · company (a business record, not a voice fact)
- Footer links of the site: YouTube, TikTok, Instagram; on /founder the "YouTube" link points to the Instagram address (https://www.instagram.com/piccolimondi/) · observed · https://www.piccolimondi.it/founder · none (a site defect)
- The home page and /founder both carry robots "noindex, nofollow" · observed · https://www.piccolimondi.it/ and /founder · company

## Sources
| URL | Tool | Characters | Rendered |
|---|---|---|---|
| https://cdn.prod.website-files.com/67a38f1dfde90bbc1b559ae9/css/piccoli-mondi.webflow.shared.1130a02b7.min.css | curl | 126,864 | yes |
| https://www.piccolimondi.it/ (HTML, for fonts and logo files) | curl | 27,852 | yes |
| https://www.piccolimondi.it/ (branding) | Firecrawl scrape | branding block | yes |
| https://www.piccolimondi.it/founder (branding and markdown) | Firecrawl scrape | ~1,500 plus branding | yes |
| https://cdn.prod.website-files.com/67a38f1dfde90bbc1b559ae9/685981a38bad2e4872e9b4c0_logo-piccoli-mondi.png | curl (download) | PNG 512 x 114 | yes |
| https://www.piccolimondi.it/privacy-policy | curl (status only) | HTTP 200 | not read |
| https://linkedin.com/company/piccoli-mondi | Exa search | excerpt | yes, last post 2025-04-25 |
| https://it.linkedin.com/posts/piccoli-mondi_ho-lasciato-la-bocconi-per-creare-un-start-up-activity-7320446287525359616-B4Ls | Exa search | ~400 | yes |
| 19 founder post URLs on it.linkedin.com and www.linkedin.com (2026-01-07, 04-19, 05-19, 07-09, 07-28, 09-09, 09-13, 09-21, 10-05, 10-19, 10-24, 10-25, 10-30, 11-07, 11-08 and others in the text) | Exa search | ~500 to 3,000 each | yes |
| https://linkedin.com/in/niccol%C3%B2-sebastian-cino-852a001b6 (activity list, 2026-11-06 to 2026-11-09) | Exa search | excerpt | yes |
| https://www.linkedin.com/posts/italianfoundersfund_what-does-it-truly-take-to-build-a-thriving-activity-7525521196894052352-FaMA | Exa search | ~2,500 | yes |
| https://it.linkedin.com/posts/matteofabbrini_italian-founders-fund-ha-chiuso-il-suo-primo-activity-7526185382300774400-ychb | Exa search | ~1,000 | yes |
| https://it.linkedin.com/posts/simonerizzo98_non-ho-investito-in-un-podcast-ho-investito-activity-7496892971980677120--Qai | Exa search | ~3,000 | yes |
| https://it.linkedin.com/posts/federico-nessi-58202942_perch%C3%A9-ho-investito-in-piccoli-mondi-activity-7488170166397181952-Szgs | Exa search | ~1,000 | yes |
| https://it.linkedin.com/posts/eternoo_se-volete-scoprire-qualcosa-di-pi%C3%B9-sulla-activity-7482820701083713536-PX10 | Exa search | ~2,000 | yes |
| https://www.linkedin.com/posts/umberto-azadi_the-human-i-am-proud-to-know-this-week-is-activity-7424374805824532480-PFjH | Exa search | ~800 | yes |
| https://www.linkedin.com/posts/juan-ramos-b2036a308_ok-i-know-youve-opened-linkedin-this-morning-activity-7462566035410522112-pxln | Exa search | ~1,500 | yes |
| https://aziende.money.it/aziende/piccoli-mondi-srls-17205961000 | Exa search | excerpt | yes |
| Search "press kit brand guidelines logo download media kit" | Exa search | 6 results, none a kit | no kit |
