# Binkygoči: virtuální kuře pro LilyGO T-Display-S3 Touch (demo zdarma)

![Obrazovky Binkygoči](docs/screens/overview.png)

Vychovej kuře od vajíčka na malém dotykovém displeji ESP32-S3. Zahřívej a otáčej vejce a pomoz kuřátku
vylíhnout se. Pak ho krm, hraj si s ním, uklízej kurník a sleduj, jak roste v mladou slepičku. Žije ve skutečném
čase, v noci spí, reaguje na počasí a volá tě, když něco potřebuje.

**Toto je demo zdarma.** Končí, když kuře doroste v mladou slepičku (asi za čtyři týdny skutečného času).
Pak si s ní můžeš dál hrát, ale už neroste.

> **Plná verze:** snáška a další generace se skutečnou genetikou a rodokmenem, kvočna a kuřátka, statek se
> zahrádkou a kompostem, pět dalších her, Wi-Fi s živým počasím a automatickým časem, webová stránka, návštěvy
> mezi dvěma zařízeními a další → **https://michalpour.gumroad.com/l/binkygoci**

## Co demo umí

- Vejce → líhnutí → kuřátko → kuře → mladá slepička ve skutečném čase. Kuře žije dál, i když zařízení spí.
- Devět potřeb (jídlo, voda, spánek, čistota, zábava, společnost, teplo, zdraví, výchova), nálady a nemoci
- Den a noc, počasí a vzácné události: jestřáb nad dvorkem, sousedova kočka, duha po dešti
- Dvě místa (kurník a dvorek), tři minihry a obchod s pamlsky, léky a dekoracemi
- Kreslené pixelové kuře v 8 barvách s různými vzory a hřebínky, každé je jiné
- Syntetizované zvuky a kuřecí hlas, který se mění s věkem
- Angličtina a čeština (Nastavení → Jazyk)
- Úspora energie: displej sám zhasne a na baterii deska hluboce spí a probudí se, když ji kuře volá

## Co potřebuješ

- **LilyGO T-Display-S3 Touch.** Musí to být verze **Touch**.
- USB-C **datový** kabel (pouze nabíjecí kabel nefunguje)
- Volitelně: zesilovač MAX98357A a malý reproduktor (zvuk), Li-Pol článek 3,7 V (baterie)

Zapojení a piny: [docs/HARDWARE.md](docs/HARDWARE.md) (tabulky se dají číst i bez angličtiny)

## Instalace

1. V **Chrome nebo Edge** otevři **https://pouicz.github.io/binkygoci-demo/**.
2. Připoj desku kabelem a klikni na **Install**. Při první instalaci povol smazání zařízení („Erase device“).
3. Když se deska nenajde: drž **BOOT** (spodní tlačítko), stiskni a pusť **RST** (boční tlačítko), pusť BOOT a zkus to znovu.

Nebo z příkazové řádky:

```
pip install esptool
esptool.py --chip esp32s3 --baud 921600 write_flash 0x0 binkygoci-demo-v1.0.0.bin
```

## Ovládání

| Co | Jak |
|---|---|
| Přejít mezi kurníkem a dvorkem | Přejeď prstem doleva / doprava |
| Menu (péče, hry, obchod, nastavení) | Horní tlačítko (**KEY**) |
| Zpět | Horní tlačítko nebo zelená šipka |
| Zavolat kuře k sobě | Spodní tlačítko (**BOOT**) krátce, nebo ťukni na bublinu „Kuře je …“ |
| Zhasnout displej | Spodní tlačítko podržet. Na baterii pak deska hluboce spí. |
| Nastavit hodiny | Ťukni na hodiny v horní liště |
| Karta kuřete (věk, potřeby, rady) | Ťukni na lísteček vpravo nahoře |
| Vejce | Třením ho zahřeješ, kroužením otočíš, podržením prstu prosvítíš |

**Po prvním zapnutí nastav hodiny.** Demo nemá Wi-Fi, a proto čas z internetu nezjistí. Ve spánku a na baterii
deska čas drží. Když ztratí napájení úplně, nastav hodiny znovu.

## Licence

Firmware dema můžeš zdarma stáhnout, nainstalovat a **beze změn** sdílet pro osobní nekomerční použití.
Snímky obrazovky a dokumentace: CC BY-NC 4.0. Viz [LICENSE](LICENSE).
„Tamagotchi“ je ochranná známka firmy Bandai. Tento projekt s ní nemá nic společného.

© 2026 Michal Pour
