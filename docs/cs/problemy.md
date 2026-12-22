# Řešení problémů

[Zpět na přehled](../../README.cs.md) | [English](../en/troubleshooting.md)

## Instalace a spuštění

| Problém | Řešení |
|---|---|
| „Systém Windows ochránil váš počítač“ | Program nemá placený certifikát. Klikni na **Další informace → Přesto spustit**. Stahuj jen z [Releases](https://github.com/Jaczkulinek/isketch3d-download/releases). |
| Antivirus soubor smazal | Nové programy bez certifikátu občas označí omylem. Ověř, že je z Releases, a dej ho mezi výjimky. |
| Program se nespustí | Aktualizuj ovladač grafické karty (NVIDIA, AMD nebo Intel). Je potřeba DirectX 12 nebo Vulkan. |
| Pohled je trhaný | V sekci **Světlo** zapni **Rychlejší zobrazení**. |

## Modelování a materiály

| Problém | Řešení |
|---|---|
| Plocha je modrošedá | Vidíš rub. Pravé tlačítko → Obrátit plochy. |
| Bevel nejde větší | Hrany by se protnuly. Zmenši šířku nebo zaobli méně hran. |
| Booleovská operace nejde | Těleso není uzavřené. Pomůže **Úpravy → Kontrola tělesa…** |
| Materiál má jen jednu barvu | Přepni zobrazení na **Materiály (PBR)**. |
| Textura je natažená | Zapni zobrazení UV šachovnice a rozbal UV znovu. |

## Export

| Problém | Řešení |
|---|---|
| V enginu chybí opotřebení | Zapni v Herním exportu **Zapéct textury**. |
| V Unrealu je povrch moc lesklý | U textury `_ORM` vypni **sRGB**. |
| Předmět je ve hře posunutý | Nastav pivot, většinou **Dole**. |

## AI

| Problém | Řešení |
|---|---|
| Asistent není přihlášený | V chatu klikni na **Přihlásit se** a dokonči to v prohlížeči. |
| Program nejde najít | V chatu klikni na `?` → Ručně / pokročilé. |
| Claude Desktop nevidí Isketch3D | Ukonči ho úplně, i u hodin vpravo dole, a spusť znovu. |
| Vyčerpaný limit | Je to limit tvého předplatného. Počkej, nebo přepni na druhého asistenta. |

## Jak nahlásit chybu

Založ [Issue](https://github.com/Jaczkulinek/isketch3d-download/issues) a napiš:

1. co děláš a co se stane,
2. verzi Isketch3D (menu Nápověda) a grafickou kartu,
3. snímek obrazovky.

Když program spadl, přidej nejnovější soubor z **Nápověda → Otevřít složku s logy**. Issues jsou veřejné, takže se do logu nejdřív podívej, může obsahovat názvy tvých složek.
