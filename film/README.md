# Filmen og billederne, version 1. december 2026

Filmen `christiansborg-1761_2026-12-01.mp4` er 31 sekunder i 4:5, 1080 x 1350 pixel, 25 billeder i sekundet, H.264 med AAC-lyd. Den er renderet natten mellem 30. november og 1. december 2026 og efterbehandlet samme formiddag. Billederne i `billeder/` er renderet fra samme model 1. december.

## Versionen

| | |
|---|---|
| Model | Det private repo th84r/christiansborg-1740, commit `da5a62d` fra 30.11.2026 kl. 23.00, «Glitteret kun på Øresund uden for Holmen, Flådens Leje og havnen står roligt». På main siden fletningen `e369fd0` |
| Efterbehandling | Commit `71a5bba` i samme repo for stillbevægelsen. Farve, støjfjernelse og opskalering er ffmpeg med værdierne nedenfor |
| Program | Blender 5.3.0 med Cycles på Metal, Apple M5 Max med 36 GB, ffmpeg til samling og efterbehandling |
| AI | Intet billede er lavet, opskaleret eller ændret med AI. Aflæsningerne, kildearkene og koden bag modellen og filmen er lavet med Anthropics sprogmodel Opus 5.5, se forsiden |

## Forløbet

| Tid i filmen | Billeder | Hvad der sker | Hvordan det er renderet |
|---|---|---|---|
| 0,0 til 7,5 s | 0 til 187 | Slottet rejser sig i hvidt af grundplanen i tusmørket og solopgangen | Cycles, 540 x 675 pixel, 64 prøver |
| 7,5 til 13,9 s | 188 til 347 | Solen bryder frem, og materialerne breder sig fra øst | Cycles, 540 x 675 pixel, 64 prøver |
| 13,9 til 19,9 s | 348 til 496 | Kameraet går ned mod portalen på Slotspladsen og falder til ro i 2,5 til 5 m højde | Cycles, 540 x 675 pixel, 64 prøver |
| 19,9 til 26,2 s | 497 til 654 | Oversigt over Slotsholmen fra sydøst | Ét stillbillede i 2400 x 1687 pixel med 256 prøver, som kameraet glider 4 procent ind i. Fugle og røg er renderet billede for billede som lag ovenpå |
| 26,2 til 31,0 s | 655 til 774 | Ridebanefacaden og tårnet i modlys mod solen over Øresund, set fra vest | Som oversigten, 3 procent ind, med et blødt skær om det lyseste |

Tiden er presset sammen. Filmen begynder kl. 3.12 i tusmørket, solen står op efter 3 sekunder, kl. 3.21, og kl. 3.39 er nået efter 10 sekunder. Kameraets vej ned mod portalen slutter kl. 3.46, og oversigten og modlyset står begge i det minut. Musikken er de første otte takter af sinfoniaen i Johann Adolph Scheibes Die Patrioten, opført på Christiansborg 11. februar 1760. Noderne er skrevet af efter det autografe partitur i Staatsbibliothek zu Berlin og er ikke korrekturlæst. De er spillet med instrumentprøverne fra Versilian Studios Chamber Orchestra 2 Community Edition, som er CC0.

## Efterbehandlingen

1. De første 497 billeder har fået fjernet støj hen over nabobillederne med ffmpegs `hqdn3d=1.5:1.5:6:6`, er skaleret op til 1080 x 1350 med Lanczos og gjort skarpere med `unsharp=5:5:0.8`. Opskaleringen tilføjer ingen detaljer, så denne del er blødere end resten.
2. Oversigten og modlyset er skåret direkte ud af stillbillederne i 1080 x 1350.
3. Farven er rettet med `colorchannelmixer=rr=0.985:rg=0.015:gr=0.008:gg=1.02:bb=0.975` og `eq=contrast=1.04:saturation=1.03`. Renderingen trak mod magenta, og blandingen trækker den mod varmt gult.
4. Billede 496, det sidste før oversigten, er erstattet af billede 495. Bevægelsessløret havde trukket kameraets position fra oversigten ind i det.
5. Videoen er kodet i BT.709 med begrænset område, så den vises ens på Mac, telefon og LinkedIn.

## Billederne

| Fil | Billede i filmen | Opløsning | Prøver |
|---|---|---|---|
| `billeder/oversigt.jpg` | 557 | 1350 x 1687 | 256 |
| `billeder/modlys.jpg` | 715 | 1350 x 1687 | 256 |
| `billeder/portal.jpg` | 470 | 1350 x 1686 | 256 |

Billederne er 4:5-udsnittet af kameraets fulde billede, med samme farverettelse som filmen. Fugle og røg er lagt på som i filmen.

## Det, der stadig er forkert

Jeg har set filmen igennem billede for billede, og det her ved jeg om.

- Søerne uden for voldene står som blege striber og ligner endnu ikke vand.
- Husene uden for voldene er blokke uden vinduer og tagdetaljer.
- Byens facader er for rene. Smudslaget, som ligger på slottet, virker næsten ikke på byens huse.
- Den grønne patina på kobbertagene og spirene ses kun svagt.
- Portalens joniske kapitæler har den rigtige type og højde, men guirlanderne er glatte, hvor Tab. XVI viser bundet løv, og akantusbladene sidder spredt.
- Portens udskæringer og kartouchen over den blev bygget om efter ornamentrevisionen i november og er ikke sammenholdt med kilderne igen bagefter.
- Brostenene på Slotspladsen er for bløde og runde tæt på.
- Opførelsen og nærbillederne ved portalen er renderet i halv opløsning og er bløde på en stor skærm.

Fejlene står også i det private repo i `blender/MANGLER.md`. Ser du andre, hører jeg gerne fra dig.
