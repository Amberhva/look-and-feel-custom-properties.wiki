## 🌑 Waarom Custom Properties?
Als je een website ontwerpt, heb je vaak te maken met kleuren wat je meerdere keren gaat gebruiken in je CSS. Het steeds herhalen van kleurwaarden in de CSS is niet alleen een gedoe, maar kan ook gevoelig zijn voor fouten. Ook als je een kleur moet gaan wijzigen in de CSS, moet je gebruik maken van de 'find & replace' knop. Met custom properties hoef je dit niet te doen. De code wat onderaan de pagina staat is code wat ik heb gebruikt voor mijn opdrachtgever. Ik zal hier meer uitleg over geven.

In de root heb ik enkele properties gedefinieerd. De oba werkt met drie standaard kleuren wat rood, zwart en grijs is. --red staat dan ook voor de kleur rood, --dark-color staat voor donker grijs, --light-color staat voor een lichte kleur grijs en --black staat natuurlijk voor zwart. Ik heb naast kleuren ook drie andere properties gedefinieerd. Dit is voor de border, de border-hover en de box-shadow. Waarom ik heb gekozen om deze properties te definieren in de root omdat dit het top-level element is. Alle andere elementen moeten afstammelingen zijn van dit element.

```css
:root{
    --red: #FF0000;
    --dark-color: #ce0000;
    --black: #000000;
    --light-color: #666;
    --border: .1rem solid rgba(0,0,0,.1);
    --border-hover: .1rem solid var(--black);
    --box-shadow:0 .5rem 1rem rgba(0,0,0,.1);
}
```

Hieronder zie je een voorbeeld van hoe ik de custom propreties heb gebruikt in mijn css. Door de ``var()`` functie wordt de waarde van de aangepaste eigenschap opgehaald en vervangen.

```css
.heading span{
    font-size: 3rem;
    padding: .5rem 2rem;
    color: var(--black);
    background: #fff;
}

.btn{
    margin-top: 1rem;
    display: inline-block;
    padding: .9rem 3rem;
    border-radius: .5rem;
    color: #fff;
    background: var(--red);
    font-size: 1.7rem;
    cursor: pointer;
    font-weight: 500;
}
```

## 🌞 Media Queries
Ook bij deze sprint heb ik gebruik gemaakt van media queries voor mijn project. Ik heb het voornamelijk gebruikt om de navigatie aan te passen voor de mobiel. Het is natuurlijk vervelend als je voor de mobiel steeds terug naar boven moet scrollen als je wilt navigeren door de website. Door de media query komt er een navigatie wat onderaan het scherm komt te zitten zodat je op elk moment kan scrollen door de pagina. Ik zal hieronder wat code laten zien.

Als het scherm kleiner is dan 991 pixels, dan wordt in het gehele html document de font-size verkleint met 55%. De navigatie wordt dan vergroot met 24 pixels. Alle sections in het html document krijgen dan extra ruimte. De bovenkant krijgt 48 pixels en de rechterkant krijgt 16 pixels.
```css
@media (max-width:991px) {

    html {
        font-size: 55%;
    }

    .header .header-1 {
        padding: 2rem;
    }

    section {
        padding: 3rem 2rem;
    }

}
```