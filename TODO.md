# Hiányzó / pontosítandó tartalmak – Missing or unclear content

Az oldal ezek nélkül is működik; a helyükön ideiglenes tartalom vagy „Hamarosan” állapot látható.

## Képek és logók
- [ ] **Vezetők fotói**: Bartalus Károly, Csatai Bálint, Dr. Németh Zoltán, Zöld András, Szárics Diána, Sales Manager. Most monogram látszik.
  → Fájl: `src/assets/team/<nev>.jpg` (négyzetes, min. 400×400), majd a `photo` mező a `src/data/about.ts`-ben.
- [ ] **HR csapat fotói**: Szárics Diána, Gottschling Petra (`hrTeam`, `src/data/about.ts`).
- [ ] **Kollégák profilképei a véleményekhez**: Tamás, Gergő, Petra, Csaba, Diána, Josh, Bálint, Ádám, András (`src/data/careers.ts`).
- [ ] **Tanúsítvány logók**: a régi gammaorg.hu-ról átvettük ezeket: OSCP, OSCE, OSWP, CEH, CISM, ISTQB. Hiányzik: **OSEE, OSWE, HTB Dante, ARTE, CISA**.
  → PNG/SVG a `src/assets/certs/` mappába, és bejegyzés a `certBadges` listába (`src/data/about.ts`).
- [ ] **Céglogó**: a triangle jel és a GAMMAORG felirat a régi gammaorg.hu oldalról származik (`src/assets/brand/`). Ha van hivatalos vektoros logó (Gammaorg_logo_fooldal.pdf), érdemes lecserélni.
- [ ] **Partnerlogók**: a specifikáció szerint fehér, csak körvonalas (outline) logók kellenének. Most **fehér, kitöltött (sziluett)** verzió látszik, mert a vonalas átalakítás torzítaná pl. a Cisco és KPMG logót, és a moodboard is így mutatja. Kérjük, erősítsétek meg, hogy ez így jó-e.

## Szövegek
- [ ] **Research, Software, Recruitment** üzletágak tartalma: üres volt a dokumentumban, most „Hamarosan” oldal látszik. Az ajánlatkérő listába is be kell még írni ezek szolgáltatásait (`businessLines`, `src/data/services.ts`).
- [ ] **Vezetők pozíciója**: Csatai Bálint, Dr. Németh Zoltán, Zöld András (most „Pozíció hamarosan”).
- [ ] **Sales Manager** neve, e-mail címe és LinkedIn profilja. (A moodboardon egy név szerepel, de nem egyértelműen olvasható.) Addig az e-mail ikon az info@ címre mutat.
- [ ] **Bálint és Ádám** pozíciója a véleményeknél.
- [ ] **Impresszum**: székhely, cégjegyzékszám, adószám, tárhelyszolgáltató (`src/views/LegalView.astro`).
- [ ] **Adatvédelmi tájékoztató**: a régi oldal PDF-jét linkeljük (`public/docs/adatvedelmi-tajekoztato.pdf`). Ellenőrizni kell, hogy aktuális-e, és lefedi-e a CV-k tárolását.
- [ ] **Lábléc rövid bemutatkozás**: a Rólunk szövegből állítottuk össze, jóváhagyás kell.
- [ ] **Blogcikk**: a cikk címe és dátuma (2026-11-20) tőlünk származik, a magyar szöveg pedig fordítás. Kérjük, nézzétek át.
- [ ] **Angol fordítások**: minden angol szöveg a magyarból készült. Anyanyelvi vagy szakmai átnézés javasolt.
- [ ] **Megszólítás**: a specifikáció tegező hangnemet kér, ezért néhány szolgáltatásleírásban a „Növelje”, „Ön … kap” stb. tegező alakra változott.

## Adatok, amelyek ellentmondanak egymásnak
- [ ] **Telefonszám**: a dokumentum mindenhol **+36 70 638 0467**-et ad meg, kivéve az 5. pontot, ahol **+36 70 638 1395** szerepel. Az oldalon a 0467 szerepel (`src/data/contact.ts`).
- [ ] **Kapcsolat oldal H1**: a dokumentumban „Blog” szerepel, ez valószínűleg elírás. Az oldalon „Kapcsolat” van.

## Beállítások
- [ ] **Ajánlatkérések fogadó e-mail címe** (a dokumentumban: „[IDE KERÜL]”). Most `QUOTE_TO=info@gammaorg.hu` (`.env`).
- [ ] **SMTP fiók** az éles küldéshez (`.env`: `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM`). A feladó domainhez kell SPF/DKIM beállítás.
- [ ] **Google Maps linkek**: most a cím alapján generált térkép és útvonaltervező link van. Ha van saját Google Business link, cseréljük (`src/data/contact.ts`).
