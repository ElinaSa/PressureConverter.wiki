# Sovelluksen toimintalogiikan suunnittelu
Sovelluksen käyttöliittymä näyttää seuraavalta:

![image](https://github.com/ElinaSa/PressureConverter/assets/156064412/bdc5d8c7-4807-4350-af74-b17e467aea5a)

Kuvassa on aikaisemman version käyttöliittymä. Tarkoituksena on muuttaa käyttöliittymää niin, että paine voidaan syöttää mihin tahansa tekstikenttään. Kun tekstikenttää lähdetään muokkaamaan, muut tekstikentät asetetaan disabled-tilaan. Kun kenttään on syötetty kelvollinen arvo, aktivoidaan Laske-painike. Laskennan jälkeen Tyhjennä-painike aktivoituu ja Laske-painike asetetaan disabled-tilaan. Tyhjennä-painikkeen painaminen asettaa kaikki tekstikentät enabled-tilaan ja painikkeet disabled-tilaan.

## Käyttöliittymän toimintalogiikka
Seuraavassa kuvassa on suunnitelma siitä, miten käyttöliittymän eri komponentit aktivoituvat:

![AktivointiVuokaavio-Syöttölogiikka drawio](https://github.com/ElinaSa/PressureConverter/assets/156064412/c47d6f0b-d959-4467-b102-7a6311cfe7a3)

### Syötteen järkevyystarkistus
![AktivointiVuokaavio-Järkevyystarkistus drawio](https://github.com/ElinaSa/PressureConverter/assets/156064412/7123af05-b625-4348-ad07-e4df65ae8218)

### Virheilmoituksen luontilogiikka
![AktivointiVuokaavio-LuoVirheIlmoitus drawio](https://github.com/ElinaSa/PressureConverter/assets/156064412/03dfacd7-848b-41f2-858e-8b24d569181c)

### Arvojen laskentalogiikka
![AktivointiVuokaavio-LaskeArvot drawio](https://github.com/ElinaSa/PressureConverter/assets/156064412/1c4261a1-8386-4422-8a3c-8873e5f9c152)

### Lomakkeen tyhjentämisen logiikka
![AktivointiVuokaavio-TyhjennäToiminto drawio](https://github.com/ElinaSa/PressureConverter/assets/156064412/f5754f62-06d8-4448-8ea3-8c821c5099d6)
