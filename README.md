# Det første Christiansborg i 3D

Jeg er ved at genopbygge Christian 6.s slot på Slotsholmen i København som en kildebaseret 3D-model. Slottet blev bygget 1733 til 1745 og brændte 26. februar 1794, og modellen viser det, som det stod lørdag 6. juni 1761 kl. 9.07, den morgen Venus gik hen over solen.

Selve modellen ligger i et privat repo. Her ligger et vindue ind til den, med udvalgte billeder, kilderne og tallene for, hvor sikker den er.

## Få adgang

Forskere, museer, studerende og andre, der vil se modellen igennem, får gerne adgang til hele repoet med kildeark, mål, aflæsninger og kode.

**[Skriv til mig for adgang](mailto:thor@thormartinbaerug.com?subject=Adgang%20til%20Christiansborg%201740&body=Hej%20Thor%0A%0AJeg%20vil%20gerne%20have%20adgang%20til%20Det%20f%C3%B8rste%20Christiansborg%20i%203D.%0A%0ANavn%3A%0AInstitution%3A%0AHvad%20jeg%20vil%20bruge%20adgangen%20til%3A%0ABrugernavn%20p%C3%A5%20GitHub%3A%0A%0AVenlig%20hilsen%0A)**, eller skriv til thor@thormartinbaerug.com med dit navn, din institution, hvad du vil bruge adgangen til, og dit brugernavn på GitHub. Så inviterer jeg dig som samarbejdspartner på repoet. Adgangen gives på licensvilkårene og kan trækkes tilbage.

Har du ikke noget imod, at anmodningen er offentlig, kan du også oprette en [sag her i vinduet](../../issues/new?template=adgang.yml).

## Billederne

![Slottet og ridebaneanlægget set fra luften mod øst](billeder/luft.jpg)

![Slotspladsfacaden](billeder/slotspladsen.jpg)

![Slotsgården mod tårnet](billeder/slotsgaarden.jpg)

Testrenderinger fra 29.11.2026, renderet i Blender uden AI-lag. De viser en tidlig udgave af modellen, før sidefacaderne blev bygget efter Nationalmuseets blade, og de skal ikke læses som et facit. Den endelige film og de endelige stillbilleder kommer her, når modellen er færdig og efterprøvet.

## Sådan er modellen bygget

Hvert bygningselement har et kildeark med kilde, side, planche og pixel og to domme. Den ene, `sikkerhed`, siger på en skala fra 1, bevaret og målt, til 7, hypotese, hvor godt formen og målene er kendt. Den anden, `belaeg_1761`, siger fra A til E, hvilket belæg der er for, at elementet så sådan ud i 1761. Hvor kilderne er uenige, er begge skrevet ned med valget og begrundelsen.

Målene er aflæst i dansk fod, 0,31385 m, og Thurahs tekstmål passer på dagens omrids i OpenStreetMap inden for 0,2 til 1,2 m. Ridebaneanlægget og Marmorbroen står endnu og er målt op i skråfoto fra 2023 og 2025, så de er modellens faste målepunkt. Selve modelleringen sker i Blender, styret af Python, og AI må aldrig ændre arkitekturen.

Projektet er mit, og jeg styrer det. Aflæsningerne, kildearkene og koden laves for en stor del af Claude Code-agenter, som jeg bruger som værktøj, og hver commit, en agent har været med til, er mærket sådan i repoet.

## Hvor sikker er modellen

Modellen er foreløbig. Facaderne, taget og tårnet er tilsammen 33.587 m², og vejet efter flade har 45 procent af det byggede sikkerhed 4 til 7 for form og mål, altså en tegning uden målestok, et perspektiv, en analogi eller en hypotese. For tilstanden i 1761 har 55 procent kun belæg C til E, det vil sige projekttegningerne fra 1746, en slutning eller en analogi.

Standardværket, Hakon Lunds kapitel i Christiansborg Slot fra 1975, har jeg ikke læst endnu, og de fleste dateringer hviler på Carl Bruuns referater uden noter. Slotspladsfløjens gårdfacade har ingen opstalt og er stadig en analogi.

## Kilderne

Kildefilerne ligger hos institutionerne og hentes derfra. Hver kilde har sine egne vilkår.

| Kilde | Hvad den giver |
|---|---|
| Lauritz de Thurah, Den Danske Vitruvius bd. 1, 1746, Tab. VIII til XXIII, Det Kgl. Biblioteks scanninger | Planer, opstalter, snit og prospekter med målestok |
| Lauritz de Thurah, Hafnia Hodierna, 1748 | Slottets mål i fod og tommer i tekst |
| Christian Gedde, kvarterkort Strand Kvarter 1757 og det eleverede kort over København 1761 | Kanaler, kajer, broer og bygningerne omkring slottet |
| Nationalmuseet, inv. 1233-115 til 1233-127 | Opstalter af sidefacaderne og gårdfacaderne med målestok i alen |
| Louis-Augustin Le Clerc, snit gennem hovedfacaden, ca. 1747, SMK KKSgb9095 | Kontrol af profiler og højder |
| Jacopo Fabris, tilskrevet, Parti fra København med Børsen og Christiansborg, olie, ca. 1760 | Den eneste farvekilde i olie |
| Regia Danorum Christiansborg, stik 1761, Det Kgl. Bibliotek 396405 | Slottet i 1761 |
| Carl Bruun, Kjøbenhavn, tredje del, 1901 | Bygningshistorie og ændringer efter 1746 |
| O. v. Munthe af Morgenstierne, Nicolai Eigtved, 1924 | Eigtveds arbejder på slottet og pladserne |
| Christian Horrebow og observationerne på Rundetårn 6. juni 1761 | Øjeblikket, klokkeslættet og vejret |
| Dataforsyningen og OpenStreetMap | Terræn, skråfoto og dagens omrids |

## Kommerciel licens

Indholdet her er frit til ikke-kommerciel brug med kreditering under CC BY-NC 4.0, se [LICENSE.md](LICENSE.md). Al kommerciel brug, herunder film, tv, dokumentar, udstillinger og spil, kræver en skriftlig licens fra mig. Scenefiler, renderinger i 4K og 8K, egne kameraforløb og kildedokumentationen kan licenseres. Skriv til thor@thormartinbaerug.com.

### Kreditering i presse og på LinkedIn

> Rekonstruktion Thor Martin Bærug, Det første Christiansborg i 3D

Har du en kilde, jeg ikke kender, eller ser du en fejl, hører jeg meget gerne fra dig.

Thor Martin Bærug, thormartinbaerug.com
