# Zásady ochrany osobních údajů — Sem-Tam

*Poslední aktualizace: 17. prosince 2026*

## Co Sem-Tam je

Sem-Tam je appka na sledování osobních příjmů a výdajů. Je to **čistě
lokální poznámkový blok** — nemá žádný vlastní server a nepracuje s žádným
uživatelským účtem.

## Jaká data appka ukládá a kde

Všechna tvoje finanční data — transakce, kategorie, rozpočty, spořicí cíle,
pravidelné výdaje, dluhy, poznámky a fotky účtenek — se ukládají **výhradně
na tvém zařízení**:

- v appce samotné (databáze SwiftData) a ve sdíleném úložišti appky a jejích
  rozšíření (pro widget a upozornění na uzamčené obrazovce);
- v záložní složce ve tvé appce Soubory, kterou appka vytvoří a do které si
  můžeš sama/sám kdykoliv nahlédnout nebo ji smazat;
- ve fotkách účtenek, pokud nějakou vyfotíš nebo vybereš — appka k fotoaparátu
  přistupuje jen v tu chvíli, kdy o to sám/sama požádáš, a snímek zůstává jen
  v appce.

Tato data **nikdy neopouští tvoje zařízení** — appka je nikam neposílá, nemá
k nim přístup žádný server ani my jako vývojáři appky. Pokud appku smažeš,
zmizí s ní (kromě záložní složky v appce Soubory, kterou spravuješ ty sám/sama
a kterou appka nemaže automaticky).

## Co appka nedělá

- **Nesleduje tě** a nepoužívá žádné analytické ani reklamní nástroje třetích
  stran.
- **Neposílá žádná data** na žádný server — jediné síťové spojení, které appka
  naváže, je nákup v appce přes Apple (viz níže), žádné jiné.
- **Nevytváří uživatelský účet** a nevyžaduje přihlášení.
- **Nesdílí tvoje data** s žádnou třetí stranou, protože je nikomu neposílá.

## Volitelné zamčení appky

Appku si můžeš zamknout pomocí Face ID nebo vlastního kódu. Kód se neukládá
v čitelné podobě — appka ukládá jen jeho zahashovanou podobu (PBKDF2) v
zařízení (Keychain), kterou nelze zpětně převést na původní kód. Face ID
řeší přímo systém iOS — appka samotnou biometrickou šablonu nikdy nevidí.

## Nákup v appce

Appka nabízí jednorázový nákup plné verze po uplynutí zkušební doby. Nákup
kompletně zpracovává Apple přes App Store/StoreKit — platební údaje (karta
apod.) appka nikdy nevidí ani je nezpracovává. Appka se jen zeptá Applu,
jestli jsi si appku už koupil/a, aby ti otevřela/zůstavila otevřený přístup.
Vztah k platbě se řídí [zásadami ochrany osobních údajů Applu](https://www.apple.com/legal/privacy/).

## Upozornění (notifikace)

Appka může posílat lokální připomínky (např. blížící se termín splátky nebo
konec zkušební doby). Tato upozornění appka plánuje přímo na tvém zařízení —
nejde o žádnou push notifikaci ze serveru, protože appka žádný server nemá.

## Děti

Sem-Tam není určený dětem a vědomě od nikoho neshromažďuje údaje o dětech —
ostatně neshromažďuje žádná data od nikoho, protože nic neposílá nijak dál.

## Tvoje práva

Protože veškerá data zůstávají jen u tebe v zařízení, máš nad nimi vždy plnou
kontrolu — můžeš je kdykoliv prohlížet, upravovat, exportovat (viz Nastavení
→ Export) nebo appku smazat, čímž smažeš i data (mimo ruční zálohy v appce
Soubory, které spravuješ ty sám/sama).

## Změny těchto zásad

Pokud se způsob, jakým appka pracuje s daty, v budoucnu změní (např. přibude
volitelná synchronizace), aktualizujeme tento dokument a datum nahoře.

## Kontakt

Dotazy ohledně ochrany osobních údajů směřuj na: **info-semtam@proton.me**

---

# Zásady ochrany osobných údajov — Sem-Tam (slovensky)

*Posledná aktualizácia: 17. decembra 2026*

## Čo je Sem-Tam

Sem-Tam je appka na sledovanie osobných príjmov a výdavkov. Je to **čisto
lokálny poznámkový blok** — nemá žiadny vlastný server a nepracuje so žiadnym
používateľským účtom.

## Aké dáta appka ukladá a kde

Všetky tvoje finančné dáta — transakcie, kategórie, rozpočty, sporiace ciele,
pravidelné výdavky, dlhy, poznámky a fotky účteniek — sa ukladajú **výhradne
na tvojom zariadení**:

- priamo v appke (databáza SwiftData) a v zdieľanom úložisku appky a jej
  rozšírení (pre widget a upozornenie na uzamknutej obrazovke);
- v zálohovacom priečinku v tvojej appke Súbory, ktorý appka vytvorí a do
  ktorého môžeš kedykoľvek nahliadnuť alebo ho zmazať;
- vo fotkách účteniek, ak nejakú odfotíš alebo vyberieš — appka ku kamere
  pristupuje len vtedy, keď o to sám/sama požiadaš, a snímka zostáva len v
  appke.

Tieto dáta **nikdy neopúšťajú tvoje zariadenie** — appka ich nikam neposiela,
nemá k nim prístup žiadny server ani my ako vývojári appky. Ak appku zmažeš,
zmiznú s ňou (okrem zálohovacieho priečinka v appke Súbory, ktorý spravuješ ty
sám/sama a ktorý appka automaticky nemaže).

## Čo appka nerobí

- **Nesleduje ťa** a nepoužíva žiadne analytické ani reklamné nástroje
  tretích strán.
- **Neposiela žiadne dáta** na žiadny server — jediné sieťové spojenie, ktoré
  appka naviaže, je nákup v appke cez Apple (pozri nižšie), žiadne iné.
- **Nevytvára používateľský účet** a nevyžaduje prihlásenie.
- **Nezdieľa tvoje dáta** so žiadnou treťou stranou, pretože ich nikomu
  neposiela.

## Voliteľné uzamknutie appky

Appku si môžeš uzamknúť pomocou Face ID alebo vlastného kódu. Kód sa neukladá
v čitateľnej podobe — appka ukladá len jeho zahashovanú podobu (PBKDF2) v
zariadení (Keychain), ktorú nemožno spätne previesť na pôvodný kód. Face ID
rieši priamo systém iOS — appka samotnú biometrickú šablónu nikdy nevidí.

## Nákup v appke

Appka ponúka jednorazový nákup plnej verzie po uplynutí skúšobnej doby. Nákup
kompletne spracúva Apple cez App Store/StoreKit — platobné údaje (karta a
pod.) appka nikdy nevidí ani ich nespracúva. Appka sa len opýta Applu, či si
appku už kúpil/a, aby ti otvorila/zachovala prístup. Vzťah k platbe sa riadi
[zásadami ochrany osobných údajov Applu](https://www.apple.com/legal/privacy/).

## Upozornenia (notifikácie)

Appka môže posielať lokálne pripomienky (napr. blížiaci sa termín splátky
alebo koniec skúšobnej doby). Tieto upozornenia appka plánuje priamo na tvojom
zariadení — nejde o žiadnu push notifikáciu zo servera, pretože appka žiadny
server nemá.

## Deti

Sem-Tam nie je určený deťom a vedome od nikoho nezhromažďuje údaje o deťoch —
napokon nezhromažďuje žiadne dáta od nikoho, pretože nič neposiela nikam
ďalej.

## Tvoje práva

Keďže všetky dáta zostávajú len u teba v zariadení, máš nad nimi vždy plnú
kontrolu — môžeš ich kedykoľvek prezerať, upravovať, exportovať (pozri
Nastavenia → Export) alebo appku zmazať, čím zmažeš aj dáta (okrem ručných
záloh v appke Súbory, ktoré spravuješ ty sám/sama).

## Zmeny týchto zásad

Ak sa spôsob, akým appka pracuje s dátami, v budúcnosti zmení (napr. pribudne
voliteľná synchronizácia), aktualizujeme tento dokument a dátum vyššie.

## Kontakt

Otázky ohľadom ochrany osobných údajov smeruj na: **info-semtam@proton.me**

---

# Privacy Policy — Sem-Tam (English)

*Last updated: December 17, 2026*

## What Sem-Tam is

Sem-Tam is a personal income-and-expense tracking app. It is a **purely
local notebook** — it has no server of its own and doesn't use any kind of
user account.

## What data the app stores, and where

All of your financial data — transactions, categories, budgets, savings
goals, recurring expenses, debts, notes, and receipt photos — is stored
**exclusively on your device**:

- inside the app itself (a local SwiftData database) and in storage shared
  between the app and its own extensions (for the widget and the lock-screen
  notification);
- in a backup folder the app creates inside your Files app, which you can
  inspect or delete yourself at any time;
- in receipt photos, if you take or pick one — the app only accesses the
  camera at the moment you ask it to, and the photo stays inside the app.

This data **never leaves your device** — the app doesn't send it anywhere,
and no server (including ours, as the app's developers) ever has access to
it. Deleting the app deletes this data with it (except for the manual backup
folder in your Files app, which you manage yourself and which the app
doesn't delete automatically).

## What the app does not do

- **It does not track you**, and uses no third-party analytics or
  advertising tools.
- **It does not send any data** to any server — the only network connection
  the app ever makes is the in-app purchase through Apple, described below,
  and nothing else.
- **It does not create a user account** and never asks you to sign in.
- **It does not share your data** with any third party, because it never
  sends it anywhere in the first place.

## Optional app lock

You can lock the app with Face ID or your own code. The code is never
stored in readable form — the app only stores a salted hash (PBKDF2) of it
on-device (in the Keychain), which cannot be reversed back into the
original code. Face ID itself is handled directly by iOS — the app never
sees your biometric data.

## In-app purchase

The app offers a one-time purchase to keep using it after the free trial.
The purchase is handled entirely by Apple through the App Store/StoreKit —
the app never sees or processes payment details such as card numbers. The
app only asks Apple whether you've already purchased it, so it can grant (or
keep granting) access. The purchase itself is covered by
[Apple's own Privacy Policy](https://www.apple.com/legal/privacy/).

## Notifications

The app may send local reminders (e.g. an upcoming payment due date, or the
trial ending soon). These are scheduled directly on your own device — they
are not push notifications from a server, since the app has no server.

## Children

Sem-Tam is not directed at children and does not knowingly collect data
about children — it doesn't collect data from anyone at all, since nothing
it stores is ever sent anywhere.

## Your rights

Because all data stays on your own device, you're always in full control of
it — you can view, edit, export (see Settings → Export) or delete it at any
time by deleting the app (aside from manual backups in your Files app, which
you manage yourself).

## Changes to this policy

If how the app handles data ever changes (for example, if an optional sync
feature is added later), this document and the date above will be updated.

## Contact

Privacy questions go to: **info-semtam@proton.me**
