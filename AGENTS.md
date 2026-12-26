# CORPUS_index_files — AGENTS.md

## Scoping

- Ez **nem vault**, hanem PDF-ből származtatott index-korpusz. Ha a kérdés a `TUDASTAR`, `TUDASTAR_ELOADASOK` vagy `STASH` vaultra irányul, innen **ne** válaszolj — a vault saját gyökér-AGENTS.md-je az irányadó.
- Fordítva: ha a kérdés ebben a könyvtárban keres (szerző, cím, kulcsszó, szövegrész, „melyik fájlban van"), a mechanika itt, a lokális szabályzatban van; a `corpus-index-search` skill csak további receptekkel szolgál.

## Korpusz és struktúra

- Gyökér Windows-on: `C:\Users\ODOR\Documents\Obsidian\CORPUS_index_files`, kb. 5000 fájl, neve `<Szerző> – <Cím>-index.md` (pontos en dash, typographic idézőjelek, `-index.md` utótag).
- Minden fájl elején `master_file: "[[@Kulcs]]"` — a master note kulcsa; az `-index.md` a PDF szövegkivonata, tehát **származtatott** adat.
- Az azonos című több kötet (pl. `3. Magyar őstörténeti Találkozó …`, `4. …`, `9. …`) miatt a pontos fájlnév nélkülözhetetlen.

## Keresési mechanika

- UTF-8: a dedikált `glob` / `grep` / `read` eszközök kimenetét használd, ne a PowerShell konzolét (ékezetes nevek mojibake-et mutathatnak). Ha shell kötelező: `[Console]::OutputEncoding = [System.Text.Encoding]::UTF8; $OutputEncoding = [System.Text.Encoding]::UTF8`.
- **Előbb `grep`, aztán `read`**: 1 MB feletti fájlok vannak. A talált `<sor>` körül `offset = sor-5`, `limit = 60` a biztos olvasat; egész könyvet ne tölts be egy szó miatt. A grep gyakran csonkolt sort ad — idézés előtt mindig olvasd be a környezetet.
- **Frontmatter mint oszlop**: először `grep('^master_file:', include="*-index.md")` az index→master térképért, csak utána tartalmi keresés. A determinisztikus kulcs megelőzi a valószínűségi olvasatot.
- Név szerint `glob("**/*<Név>*")`, ékezetes és ASCII alakot egyaránt próbálj (`Pääbo|Paabo`, `Révész|Revesz`, `Vékony|Vekony`). Idegen szavaknál (`san` szanszkrit, `eng`, `deu`) scriptváltó alternációval kezdj: pl. `त्वष्टृ|Tvaṣṭṛ|Tvashtri|tvastr`.
- Több független keresés párhuzamosan; válaszanként legfeljebb 8–10 találat, relevancia szerint rangsorolva (pontos basename > `master_file` > szerző/cím > regex-fuzzy > OCR-heurisztika).

## Kimenet

- Minden találatot `<fájl>:<sor>` alakban adj meg, és a fájlra `[[Fájlnév]]` basename-wikilinkkel hivatkozz (útvonal és kiterjesztés nélkül). Ha a user `[[Fájlnév]] file` alakot ír, belőle `Fájlnév.md` lesz.
- Rövid idézet a környező szövegből; ha a sor OCR-sérült vagy csonka, **jelezd a bizonytalan olvasatot** — csendes javítás nincs.
- A `<sor>` az `-index.md` kivonat sora, **nem az eredeti PDF oldalszáma** — hivatkozáskor ezt mindig jelezd, ne értelmezd oldalszámként.
- Vitás részletnél a `master_file: "[[@Kulcs]]"` által mutatott master note-ot is nyisd meg, mielőtt állítást alapozol rá: az OCR-tördelés miatt a kivonat önmagában nem elég.

## Írás és visszacsatolás

- Az `-index.md` származtatott fájlt **ne írd felül helyben**. Ha javítanivaló van, a korrigált alakot új fájlként írd a brainstorm mappába, és az eltérést a findings-ben jelezd.
- **Ide ne írj findings-fájlt** — a gyökérben kb. 5000 fájl van már így is. A keresési tanulságokat a TUDASTAR `STICKY/AI/_FINDINGS/` mappájába rögzítsd a `SYSTEM/TEMPLATE/FINDINGS/template_findings.md` sablon szerint; a következő keresés előtt onnan **címke/téma alapján** kérd le a releváns bejegyzéseket (automatikusan, de csak mankó — a kánon a vault jegyzetei).
- **Külső session (pl. `openchamber://session/…`) bevonása:** a session maga nem kerül a vaultba — csak a belőle írt fájlok. Ha a session végén brainstorm-ot vagy összefoglalót kérnek, a brainstorm-fájlt a `STICKY/_AI_IDE_BRAINSTORMING/` mappába írd (ez a meglévő, ~54 fájlos kánonhely), és azon felül **külön új findings-fájlt** is a TUDASTAR `STICKY/AI/_FINDINGS/` mappába a sablon szerint, témacímkével (pl. `tema-finnugor`); a `kérés` mezőbe a session azonosítója/URL-je, a `kimeneti útvonal` mezőbe a brainstorm-fájl útja kerüljön. A sessionben talált `<fájl>:<sor>` hivatkozások maradnak a kánon; a findings csak a keresési variánsokat és a döntéseket rögzíti, mankóként.
- **Meglévő fájlba beszúrni csak kifejezett kérésre.**

## Nyelv

- MINDIG magyarul. Nyelvek megjelölése ISO 639-3 kóddal (`hun`, `eng`, `deu`, `san`). Diakritikus jelek és siglák érintetlenül.
