# PoE2 Ai asistent

Český průvodce pro Path of Exile 2 ve Windows. Porovnává vybavení a pasivní strom podle vybraného buildu a počítá změny pomocí Path of Building 2. Doporučení jsou orientační. Aplikace sama neutrácí měnu ani body.

**[Stáhnout pro Windows](https://poe.davidpolesny.cz/releases/latest/PoE2Helper.exe)** · **[Záložní stažení](https://github.com/PodWooD/PoE2-Ai-asistent-releases/releases/latest/download/PoE2Helper.exe)**

## První spuštění

1. Ulož `PoE2Helper.exe` do vlastní zapisovatelné složky. Ponech název souboru. Potřebuješ 64bitová Windows s .NET Framework 4.8 a anglickou verzi hry.
2. Při prvním spuštění tě průvodce provede propojením. Zvol **Stáhnout a připravit PoB 2**. Aplikace stáhne přibližně 496 MB a připraví zvláštní kopii plánovače. Existující složku PoB2 ponech vedle aplikace. Průvodce znovu otevřeš přes **Moje postava → Připojení postavy → Průvodce propojením s PoB 2**.
3. V asistentovi klikni na **Přihlásit přes Path of Exile ↗** a v prohlížeči do 60 sekund potvrď přístup pro Path of Building. Vrať se do asistenta, vlevo vyber ligu, vpravo jméno a klikni na **Načíst postavu**. Pokud svou postavu nevidíš, zkontroluj ostatní ligy. Výběr můžeš změnit přes **Moje postava → Připojení postavy → Změnit postavu**. V průvodci ověř jméno, úroveň, počet kusů výbavy a body ve stromu. ChatGPT je volitelný.
4. V **Přehled → Vybrat sestavu** načti návod. V **Moje postava → Kontrola** ověř fázi, v **Strom a dovednosti → Strom pasivek** najdeš dalších až pět bodů. Překryvy otevřeš přes Ctrl+F9 a Ctrl+F10.
5. Na **Tržišti** nastav rozpočet a měnu. **Celá výbava** projde dostupné sloty aktivní sady, až deset nabídek pro každý z nich. PoB přepočítá až 24 vybraných kombinací v rámci společného limitu. Kliknutím na položku otevřeš nabídky. Ověř cenu a vlastnosti. Pro výměnu jediného kusu vyber slot a zvol **Najít jeden kus**.
6. V **Podpory a runy** zadávej anglické názvy oddělené čárkou. Podpory se testují pro hlavní schopnost nastavenou v PoB, runy pro vybraný kus. U modelové zásuvky ověř, zda ji lze ve hře vytvořit. Změny se počítají jednotlivě.

## AI poradce

V **AI poradci** nastav celkový rozpočet, zvol **Navrhnout společný nákup** a klikni na **Odeslat k analýze**. ChatGPT může navrhnout 2 až 4 kusy s různými požadavky. Zkontroluj návrh a vyber **Najít na trhu a porovnat**.

Asistent prověří až 10 nabídek pro každý kus. PoB přepočítá až 24 vybraných kombinací v jednom rozpočtu. Uvidíš doporučené kusy, odkazy na nabídky, zbývající částku i to, co si zatím ponechat. Změnu rozpočtu můžeš přepočítat přes **Porovnat nákupy** bez dalšího dotazu na ChatGPT. Nákup potvrzuješ ve hře.

Zeptej se, který kus výbavy vyměnit. U doporučení zkontroluj požadované vlastnosti, měnu a cenu. Kliknutím na **Najít na trhu a porovnat** spustíš hledání a přepočet v PoB. U jednoho předmětu lze vyžadovat současně až tři minima pro život, manu, atributy, odolnosti, rychlost pohybu na botách nebo fyzické DPS zbraně. S minimy AI se vynechávají unikáty. **Zrušit filtry AI** obnoví běžné hledání.

## Hlášení problémů

V **Nastavení a pomoc → Nahlásit problém** popiš chybu a zkontroluj náhled. Přes **Odeslat bez účtu** odešleš jen zobrazený text správci na poe.davidpolesny.cz. Přiložení diagnostiky je volitelné. Hlášení se v aplikaci na serveru uchovává 30 dní. Poznamenej si vrácené číslo. Neuváděj osobní údaje ani hesla. Veřejný GitHub Issue je samostatná možnost s přihlášením.

## Aktualizace

Stažení ani aktualizace nevyžadují GitHub účet. Od verze 1.8.0 aplikace při startu a každých šest hodin kontroluje poe.davidpolesny.cz. GitHub zůstává záložním zdrojem. Verze 1.5.0 až 1.7.2 získají novou adresu s aktualizací přes GitHub. Nový soubor ověří proti údajům vydání a nainstaluje po zavření. Nastavení najdeš v **Nastavení a pomoc → Jak začít**. Starší verzi bez přístupu k aktualizacím jednou zavři a nahraď soubor stažený z této stránky.

Aplikace není digitálně podepsaná. Kontrolní součet ze serveru nenahrazuje podpis vydavatele. Jde o nezávislý projekt bez oficiálního spojení s Grinding Gear Games.
