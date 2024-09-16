# Markdown-kieli
**Markdown** on sivunkuvauskieli, jolla tuotetaan erilaisia dokumentteja. Useimmat nykyaikaiset Web-palvelimet tukevat **html**:n lisäksi myös `.md`-tiedostoja.

## Koodikatkelmat
koodikatkelmille eli snippeteille on oma merkintä, jota ei löydy painikkeista. Se tehdään kolmella `-merkillä

```python
def on_button_pressed_a():
    for index in range(2):
        basic.show_leds("""
            . . . . .
            . . . . .
            . . . . .
            . . . . .
            . . # . .
            """)
        basic.show_leds("""
            . . . . .
            . . . . .
            . . . . .
            . # . # .
            . . # . .
            """)
        basic.show_leds("""
            . . . . .
            . . . . .
            # . . . #
            . # . # .
            . . # . .
            """)
        basic.show_leds("""
            . . . . .
            # . . . #
            # . . . #
            . # . # .
            . . # . .
            """)
        basic.show_leds("""
            . # . # .
            # . . . #
            # . . . #
            . # . # .
            . . # . .
            """)
        basic.show_leds("""
            . # . # .
            # . # . #
            # . . . #
            . # . # .
            . . # . .
            """)
        basic.show_leds("""
            . # . # .
            # # # # #
            # . . . #
            . # . # .
            . . # . .
            """)
        basic.show_leds("""
            . # . # .
            # # # # #
            # # # # #
            . # . # .
            . . # . .
            """)
        basic.show_leds("""
            . # . # .
            # # # # #
            # # # # #
            . # # # .
            . . # . .
            """)
input.on_button_pressed(Button.A, on_button_pressed_a)

def on_button_pressed_b():
    basic.show_leds("""
        . . . . #
        . . . . #
        . . . . #
        . . . . #
        . . . . #
        """)
    basic.show_leds("""
        . . . # #
        . . . # #
        . . . # #
        . . . # #
        . . . # #
        """)
    basic.show_leds("""
        . . # # #
        . . # # #
        . . # # #
        . . # # #
        . . # # #
        """)
    basic.show_leds("""
        . # # # #
        . # # # #
        . # # # #
        . # # # #
        . # # # #
        """)
    basic.show_leds("""
        # # # # #
        # # # # #
        # # # # #
        # # # # #
        # # # # #
        """)
    basic.show_leds("""
        # # # # .
        # # # # .
        # # # # .
        # # # # .
        # # # # .
        """)
    basic.show_leds("""
        # # # . .
        # # # . .
        # # # . .
        # # # . .
        # # # . .
        """)
    basic.show_leds("""
        # # . . .
        # # . . .
        # # . . .
        # # . . .
        # # . . .
        """)
    basic.show_leds("""
        # . . . .
        # . . . .
        # . . . .
        # . . . .
        # . . . .
        """)
    basic.show_leds("""
        . . . . .
        . . . . .
        . . . . .
        . . . . .
        . . . . .
        """)
    basic.show_leds("""
        . . . . .
        . . . . .
        . . . . .
        . . . . .
        # # # # #
        """)
    basic.show_leds("""
        . . . . .
        . . . . .
        . . . . .
        # # # # #
        # # # # #
        """)
    basic.show_leds("""
        . . . . .
        . . . . .
        # # # # #
        # # # # #
        # # # # #
        """)
    basic.show_leds("""
        . . . . .
        # # # # #
        # # # # #
        # # # # #
        # # # # #
        """)
    basic.show_leds("""
        # # # # #
        # # # # #
        # # # # #
        # # # # #
        # # # # #
        """)
    basic.show_leds("""
        # # # # #
        # # # # #
        # # # # #
        # # # # #
        . . . . .
        """)
    basic.show_leds("""
        # # # # #
        # # # # #
        # # # # #
        . . . . .
        . . . . .
        """)
    basic.show_leds("""
        # # # # #
        # # # # #
        . . . . .
        . . . . .
        . . . . .
        """)
    basic.show_leds("""
        # # # # #
        . . . . .
        . . . . .
        . . . . .
        . . . . .
        """)
    basic.show_leds("""
        . . . . .
        . . . . .
        . . . . .
        . . . . .
        . . . . .
        """)
input.on_button_pressed(Button.B, on_button_pressed_b)

basic.show_icon(IconNames.YES)

```

## Taulukot
Taulukot luodaan pystyviivoilla `|` ja tavuviivojen `-` avulla. Seuraavassa esimerkissä on kolmen sarakkeen taulukko:

| Englanti | Suomi | Käyttötarkoitus |
|---|---|---|
Shift | Vaihto | Iso kirjain tai näppäinhatun ylempi merkki
Backspace | Askelpalautin | Poistaa kirjaimen kursorin vasemmalta puolelta
Delete | Korjausnäppäin | Poistaa kirjaimen kursorin oikealta puolelta
Space(bar) | Välilyönti | Tyhä väli tai pelkkä aksenttimerkki
Tabulator (tab) | Sarkausnäppäin (sarkain) | Tyhjä, esim 4 väliä.
Tilde | Tilde, nasaali, liudentuma | `~`-merkki
Upper mark | Hattu | `^`-merkki
Back tick | Accent grav | `-merkki Markdown: koodin alku ja loppu
Tick | Accent equ |`´`-merkki
Slash | Kauttaviiva | `/`-merkki
Back slash | Kenoviiva | `\`-merkki


## Erilaiset sulkeet:

| Englanti | Suomi | Symboli ja näppäinkomento |
|---|---|---|
Square bracket | Hakasulku | `[]` `ALT GR` + `8` ja `ALT GR` + `9`
Round bracket | Kaarisulku | `()` `VAIHTO` + `8` ja `VAIHTO` + `9`
Curly bracket | Aaltosulku | `{} ` `ALT GR` + `7` ja `ALT GR` + `0`
Angle bracket | Kulmasulku | `<>` `<` ja `SHIFT` + `<`

> ⚠️: Githubin markdown ei tue ylä ja alaindeksejä normaalilla tavalla, vaan joudumme käyttämään **html**-tageja niiden tekemiseen. 

## Ala- ja yläindeksit
Indeksiin tulevat kirjaimet ja numerot vaativat html-tagien käyttämistä. Yläindeksi (superscript) saadaan aikaiseksi `<sup> indeksi </sup>` avulla. Alaindeksi (subscritp) taas tehdään `<sub> indeksi `
`</sub>` merkinnällä. 

Esimerkiksi neliömetri m<sup>2</sup> tai veden kemiallinen kaava H<sub>2</sub>0

