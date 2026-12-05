# $GRILLED translations: audit

**Status:** live, back-translation test done (Spanish, Portuguese), native-speaker review in progress · **Last updated:** Dec 4, 2026

$GRILLED is getting four new languages: **Español, Português (Brasil), Tiếng Việt and Bahasa Indonesia**. Every translation so far was written and reviewed by AI. We'd rather say so than pretend otherwise, so this page shows what each model did, what we found, what we fixed and what still needs a native speaker.

English stays the default. Nobody sees a translation unless they pick it under **More → Language** or open a language's landing page.

**Spotted something wrong?** [Suggest a fix](https://github.com/PlayGrilled/kitchen/issues/new?template=translation.yml), or tell us in [Telegram](https://t.me/PlayGrilled). In the game, pick a language: under **Connect wallet · How to play** it says **"Translated with AI · native review pending"**, with links to **Translation error?** and to this page.

---

## What's translated

| | Strings | Covers |
| --- | --- | --- |
| Each language | 612 | The game, scores, orders, My kitchen, claims, menus, safety warnings, error messages, the FAQ and the language landing pages |

**Also built for each language:**
- **A landing page:** [grilledcheese.fun/es](https://www.grilledcheese.fun/es), [/pt](https://www.grilledcheese.fun/pt), [/vi](https://www.grilledcheese.fun/vi) and [/id](https://www.grilledcheese.fun/id) arrive already translated, with their own share card and a video of a full shift above the Play button, so search engines and link previews see each language and not only English.
- **An honest label in the game:** "Translated with AI · native review pending". It turns into a ✓ once a native speaker has checked that language.

**Kept in English on purpose:**
- **Feature and prize names everywhere:** Cheese Pull, Bacon Sizzle, Sourdough Starter, Aged Cheddar, Golden Spatula, Founding Chef, Kitchen Raffle, High Score Cup, Grinder's Cup, The Big Wheel, Mission 001, and the tiers Dish Pit, Prep Cook, Sous Chef, Head Chef.
- **The long reading pages** (Docs, Audits, Terms, About, Token, How it works), about 7,500 words. These cover contracts and money, where a translation mistake could mislead someone. *How it works* and *Token* are next once native reviewers are lined up.
- **The wallet sign-in message.** The server checks its exact English text.

## How it was reviewed

Every language went through the same three passes, plus extra checks:

| Language | Pass 1 | Pass 2 | Pass 3 | Extra |
| --- | --- | --- | --- | --- |
| Spanish | Grok draft (in Cursor) | Gemini review | Claude: full line-by-line pass and research | A fourth AI review; a Gemini audit report |
| Portuguese | Grok draft (in Cursor) | Gemini review | Claude: full line-by-line pass and research | Gemini audit report |
| Vietnamese | Grok draft (in Cursor) | Gemini review | Claude: full line-by-line pass and research | Gemini audit report |
| Indonesian | Grok draft | Gemini review | Claude: wrote the last 180 lines, then a line-by-line pick | Gemini audit report; Grok re-check planned |

An automatic check confirms every language has every line, with the same `{placeholders}`, links and markup as English.

## What we found and fixed

The serious ones first:

- **Two messages said the opposite of the English.** "Off · back in {time}" (out of shifts for today) came out as *Listo* ("ready") in Spanish and as *còn* ("remaining") in Vietnamese. Both fixed.
- **The translated FAQ was out of date.** It still said claiming always costs a fee and only wallets can sign in, after free claims and email/Google sign-in went live. All four now match the English FAQ.
- **Words weren't consistent.** Spanish used two different words for "ranked", and Portuguese two for "claim". The same was true of sign-in and fee in places. Each language now uses one word per idea.
- **Some words were cut short or too slangy.** Vietnamese "fire extinguisher" was cut to half a word. Vietnamese used slang for token release, and Spanish used "let go". Both now use the standard word (*mở khóa*, *liberar*).
- **Some lines were never translated.** Free-claim messages, the Farcaster prompt and the sign-in help hint were still English. All translated.
- **Dates inside answers were left in English** ("Sun Dec 27"). Now written in each language's format.
- **Vietnamese letters came out in two fonts.** Our main font has no stacked Vietnamese accents (*ậ*, *ở*), so phones patched those letters in from another font mid-word. Vietnamese now uses Be Vietnam Pro, a font made for Vietnamese.
- **Switching languages could get stuck.** Going Back, a second tab, or a language landing page could leave the menu in one language and the page in another. Fixed, and tested in eleven switching cases.

**Settled by research:**

| Question | What we found | Decision |
| --- | --- | --- |
| Portuguese for "ranked" | Riot ([League of Legends](https://support.riotgames.com/pt-br/league-of-legends/gameplay/ranked-faq-league-of-legends)) and EA ([Apex Legends](https://help.ea.com/pt-BR/articles/apex-legends/ranked/)) say *ranqueada/ranqueado* in pt-BR | Use *ranqueado* |
| Vietnamese for token release | Exchange guides say *mở khóa token* ([CoinEx](https://www.coinex.com/vi/academy/wiki/5924-what-is-a-token-unlock-and-price-impact)) | Use *mở khóa* |
| Spanish for "claim" | *Reclamar* is standard in Spanish crypto writing ([CriptoNoticias](https://www.criptonoticias.com/tecnologia/metamask-dominios-reclamar-tokens/)) | Keep |
| Portuguese for "holding" | Ledger's pt-BR site uses *segurar* ([Ledger](https://www.ledger.com/pt-br/academy/basta-segurar-e-crescer)) | Keep |

## Back-translation test

A native speaker asked whether we had translated each language back into English, so we did. Each model got only the translated text, in a fresh chat, with no English to look at, and turned it back into English. Lines that came back meaning something different got a second look. The models were told to mark anything odd with `[?]`.

| Language | Models | Lines | Low match | Marked `[?]` | Meaning flipped |
| --- | --- | --- | --- | --- | --- |
| Spanish | Claude, Grok | 610 | 41 | 3 (all Claude) | 0 |
| Portuguese | Claude, Grok | 612 | 52 | 3 (all Claude) | 0 |

**What it caught:**
- **"Couldn't reach the leaderboard, so this shift wasn't saved"** came back as *"we didn't make it to the board"*, which sounds like not ranking. It means the server couldn't be reached. Fixed in Spanish, Portuguese and Vietnamese (Indonesian already said "couldn't connect").
- **"Off till reset"** (out of ranked shifts until the daily reset) came back as *"paused until the reset"*. Fixed in all four.
- **A mistake in our English:** the FAQ answer on holding said "Earning never requires holding" twice. Removed in all five languages.
- Most low matches were fine synonyms: Scores → *Points*, Leaderboard → *Scoreboard*, Dismiss → *Close*.

**What we learned:**
- **Two models agreeing doesn't make a line right.** Claude and Grok matched almost word for word, including on the lines that were wrong. The best catch came from one model saying "this is odd".
- **A weak English line goes wrong the same way in every language.** Both real problems came from the English, so we fixed them in every language at once.
- We stopped after two languages: Vietnamese and Indonesian already had the same two fixes, and each run costs real credits.

## What we didn't change, and why

AI reviewers are confident even when they're wrong. These notes were checked and turned down:

| Note from a reviewer | Why we didn't apply it |
| --- | --- |
| A Spanish line "is cut off" | It's complete; a spreadsheet preview had cut it. |
| Double quotes (`""`) everywhere | That's how spreadsheets store one quotation mark. |
| Spanish *bácon* | Not a Spanish word, and Bacon Sizzle is a name that stays English. |
| An audit table listed the ranks as *Rửa chén*, *Bếp phó* (Vietnamese) and *Tukang Cuci Piring* (Indonesian) | Those words aren't in the files. The tier names are English in every language, as intended. |
| "Tips… looked automated" | It's the shift that looked automated, not the tips. |
| About 25 notes on launch-day and testnet text | Those lines only show before launch or on the test network, never on the live site. |

## What's left

- [ ] **Native-speaker review** of each language, starting with the scam warnings (every line beginning `safety.`)
- [ ] Spanish: a native speaker is reviewing it now, with both back-translations next to every line
- [ ] Portuguese, Vietnamese, Indonesian: **looking for native speakers**
- [ ] Phone check of every language on small screens (most of this is done)
- [ ] Open word questions:
  - Vietnamese *Ca ngon nhất* ("tastiest shift" for best shift): a fun pun, or odd?
  - Vietnamese *Bếp* is used for both kitchen and griddle
  - Spanish *holdear*: too slangy?
  - Spanish *✓ dentro* and Portuguese *✓ dentro* for "signed in" (comes back as "✓ in")
  - Portuguese *Sacar* for Claim (comes back as "Withdraw") and *Posição* for Holding
  - Portuguese *suprimento* for token supply
  - Whether to translate the page name *About*
  - Ten Indonesian lines are long for a phone button
  - The Indonesian share card says *Dapatkan* ("get") where English says "Mine"

## How to help

1. **Open a [translation fix](https://github.com/PlayGrilled/kitchen/issues/new?template=translation.yml).** Pick the language, then say where you saw the line, what it says now and what it should say.
2. **No GitHub account?** Reply in [Telegram](https://t.me/PlayGrilled).
3. **Want to check a whole language?** Ask in an issue or in Telegram and we'll send you the spreadsheet: English, the current translation, and a column for your version.

Fixes that make it in are credited in the release notes. We don't pay for translations, and we never will in tokens. The team will never DM you first about any of this.
