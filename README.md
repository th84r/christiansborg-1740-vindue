# Det første Christiansborg i 3D

Jeg er ved at genopbygge Christian 6.s slot på Slotsholmen i København som en kildebaseret 3D-model. Slottet blev bygget 1733 til 1745 og brændte 26. februar 1794. Modellen viser det, som det stod lørdag 6. juni 1761, den morgen Venus gik hen over solen.

Selve modellen ligger i et privat repo. Her ligger et vindue ind til den, med en film, udvalgte billeder, kilderne og tallene for, hvor sikker den er.

## Filmen

[![Slottet ved solopgang 6. juni 1761, set fra sydøst](billeder/oversigt.jpg)](film/christiansborg-1761_2026-12-01.mp4)

[Se filmen](film/christiansborg-1761_2026-12-01.mp4), 31 sekunder i 4:5 med lyd. Slottet rejser sig i hvidt af grundplanen fra kl. 3.12, solen står op, og kameraet går ned mod portalen på Slotspladsen. Derefter ses Slotsholmen fra oven og til sidst slottet i modlys mod solen over Øresund.

Filmen er renderet natten til 1. december 2026 fra modellens version `da5a62d`. Filmen og billederne kan også ses på [fornland.com/tvilling](https://www.fornland.com/tvilling). Hvordan den og billederne er lavet, og hvad der stadig er forkert i dem, står i [film/README.md](film/README.md).

## Billederne

![Slottet set fra sydøst ved solopgang](billeder/oversigt.jpg)

![Ridebanefacaden og tårnet i modlys mod solen over Øresund](billeder/modlys.jpg)

![Portalen mod Slotspladsen](billeder/portal.jpg)

Renderet i Blender 5.3 med Cycles på min egen Mac. Ingen billeder er lavet eller ændret med AI. De viser min bedste vurdering af slottet i dag og skal ikke læses som et facit.

## Øjeblikket

Solens centrum stod i horisonten kl. 3.21 middelsoltid. Klokken 3.39 begyndte Borrebye på observatoriet på Rundetårn sin første måling af Venus på solskiven og skrev, at planeten var farvet, og at dens rand stod uskarpt. Omregningen af hans urtal til klokkeslæt er min egen. Solen stod da halvanden grad over horisonten, og slotspladsfacaden lå i det lave røde lys.

Solens og Venus' stilling er regnet med JPL Horizons, DE441, for Slotsholmen. Vejret bygger på Videnskabernes Societets almanak for 1763 med vejret for hver dag i 1761, Adresse-Contoirs Efterretninger nr. 42 og Luxdorphs dagbog. Disen og farven ved solopgang er mit skøn, for ingen i København skrev dem ned.

## Få adgang

Forskere, museer, studerende og andre, der vil se modellen igennem, får gerne adgang til hele repoet med kildeark, mål, aflæsninger og kode.

**[Skriv til mig for adgang](mailto:thor@thormartinbaerug.com?subject=Adgang%20til%20Fornland%20Tvilling%2C%20Christiansborg&body=Hej%20Thor%0A%0AJeg%20vil%20gerne%20have%20adgang%20til%20Det%20f%C3%B8rste%20Christiansborg%20i%203D.%0A%0ANavn%3A%0AInstitution%3A%0AHvad%20jeg%20vil%20bruge%20adgangen%20til%3A%0ABrugernavn%20p%C3%A5%20GitHub%3A%0A%0AVenlig%20hilsen%0A)**, eller skriv til thor@thormartinbaerug.com med dit navn, din institution, hvad du vil bruge adgangen til, og dit brugernavn på GitHub. Så inviterer jeg dig som samarbejdspartner på repoet. Adgangen gives på licensvilkårene og kan trækkes tilbage.

Har du ikke noget imod, at anmodningen er offentlig, kan du også oprette en [sag her i vinduet](../../issues/new?template=adgang.yml).

## Sådan er modellen bygget

Hvert bygningselement har et kildeark med kilde, side, planche og pixel og to domme. Den ene, `sikkerhed`, siger på en skala fra 1, bevaret og målt, til 7, hypotese, hvor godt formen og målene er kendt. Den anden, `belaeg_1761`, siger fra A til E, hvilket belæg der er for, at elementet så sådan ud i 1761. Hvor kilderne er uenige, er begge skrevet ned med valget og begrundelsen.

Målene er aflæst i dansk fod, 0,31385 m, og Thurahs tekstmål passer på dagens omrids i OpenStreetMap inden for 0,2 til 1,2 m. Ridebaneanlægget og Marmorbroen står endnu og er målt op i skråfoto fra 2023 og 2025, så de er modellens faste målepunkt. Selve modelleringen sker i Blender, styret af Python. Arkitekturen kommer alene af kildearkenes mål, og intet billedværktøj med AI rører den.

Projektet er mit, og jeg styrer det. Aflæsningerne, kildearkene og koden laves for en stor del med Anthropics sprogmodel Opus 5.5, som jeg bruger som værktøj, og hver commit, modellen har været med til, er mærket sådan i repoet.

## Hvor sikker er modellen

Modellen er foreløbig. Facaderne, taget og tårnet er tilsammen 33.587 m², og vejet efter flade har 45 procent af det byggede sikkerhed 4 til 7 for form og mål, altså en tegning uden målestok, et perspektiv, en analogi eller en hypotese. For tilstanden i 1761 har 55 procent kun belæg C til E, det vil sige projekttegningerne fra 1746, et skøn eller en analogi.

Jeg har endnu ikke læst standardværket, Hakon Lunds kapitel i Christiansborg Slot fra 1975, og de fleste dateringer hviler på Carl Bruuns referater uden noter. Slotspladsfløjens gårdfacade har ingen opstalt og er stadig en analogi. Byen omkring slottet står efter Geddes kort med enklere huse end slottet, og husene uden for voldene er foreløbig blokke.

Den første historikergennemgang er lavet af en selvstændig AI-agent, der læste modellen op mod kilderne uden at have bygget den. En gennemgang ved arkitekturhistorikere har ikke fundet sted endnu, og den er det næste, jeg ønsker mig.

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
| Regia Danorum Christiansborg, stik med «Anno 1761» i titlen, Det Kgl. Bibliotek 396405, dateret 1761 til 1769 | Slottet omkring 1761 |
| Carl Bruun, Kjøbenhavn, tredje del, 1901 | Bygningshistorie og ændringer efter 1746 |
| O. v. Munthe af Morgenstierne, Nicolai Eigtved, 1924 | Eigtveds arbejder på slottet og pladserne |
| Observationsprotokollen fra Rundetårn 6. juni 1761, læst i gengivelse hos Carsten Sønderskov Jørgensen, speciale 2017, og Christian Horrebows afhandling 1765 | Øjeblikket og klokkeslættet |
| Videnskabernes Societets almanak for 1763, Adresse-Contoirs Efterretninger 1761 og Luxdorphs dagbog | Vejret |
| Johann Adolph Scheibe, Die Patrioten, 1760, autograf partitur i Staatsbibliothek zu Berlin | Filmens musik |
| Dataforsyningen og OpenStreetMap | Terræn, skråfoto og dagens omrids |

## Kommerciel licens

Indholdet her er frit til ikke-kommerciel brug med kreditering under CC BY-NC 4.0, se [LICENSE.md](LICENSE.md). Al kommerciel brug, herunder film, tv, dokumentar, udstillinger og spil, kræver en skriftlig licens fra mig. Scenefiler, renderinger i 4K og 8K, egne kameraforløb og kildedokumentationen kan licenseres. Skriv til thor@thormartinbaerug.com.

### Kreditering i presse og på LinkedIn

> Rekonstruktion Thor Martin Bærug, Det første Christiansborg i 3D

Har du en kilde, jeg ikke kender, eller ser du en fejl, hører jeg meget gerne fra dig.

Thor Martin Bærug, thormartinbaerug.com
