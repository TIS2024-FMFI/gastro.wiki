# Zápisnica zo stretnutia 19.11.

**Prítomní:** všetci

**Agenda:**
1. Zhrnutie splnených cieľov od posledného stretnutia
1. Dodatočná práca na návrhu perzistentnej vrstvy
1. Ciele do ďalšieho stretnutia

_1. Zhrnutie splnených cieľov od posledného stretnutia_

Juraj skontroloval testovacie scenáre a navrhol úpravy, ktoré po konzultácii s Majkou boli zahrnuté do scenárov. Majka doplnila políčka na zadávanie sumy, ktorá má byť vyplatená z ŠPP prvkov a tlačidlá na pridávanie a odoberanie prvku. Takisto urobila návrh, ako upraviť formulár na pridávanie a editovanie ŠPP prvkov v systéme cesty. Tento návrh bol ešte upravený po dnešnom stretnutí s cvičiteľom Leou a Majkou. Nikolas vytvoril stavový diagram, z ktorého vyplýva, že sa zruší stav "Doplnená" tým, že sa zlúči so stavom "Potvrdená". Lea sa pozrela na triedny diagram, ale na jeho dokončenie je potrebné sa najprv zamerať na návrh implementácie a zistiť aké metódy budeme dopĺňať. Okrem toho sme úspešne rozobrali kód systému Prítomnosť na pracovisku a identifikovali súbory, do ktorých budeme zasahovať. Takisto sa nám podarilo stretnúť s tímom pracujúcim na systéme ŠPP prvkov a dohodli s nimi, ako riešiť komunikáciu medzi ich systémom a cestami.

_2. Dodatočná práca na návrhu perzistentnej vrstvy_

Po konzultácii s cvičiteľom sme odhalili nedostatky v našom návrhu perzistentnej vrstvy. V tabuľke _SPP_symbol_ sa zrušilo pole _fund_. Do _users_ sme pridali varchar políčko na IBAN. Treba nejako pridať 3 ŠPP prvky a ich príslušné sumy do tabuľky _bussiness_trips_. Po debate sme sa rozhodli, že najjednoduchšie riešenie ako pridať ďaľšie symboly, je pridať priamo do tabuľky políčka _SPP_symbol_id 1, 2, 3_ a _amount_eur 1, 2, 3_.

V systéme Prítomnosť budeme generovať excel dokument. Tento dokument sa má 12 mesiacov archivovať. Musíme vymyslieť ako.

_2. Ciele do ďalšieho stretnutia_
* Juraj bude pokračovať v tvorbe implementačných Issues
* Majka doplní Testovacie scenáre o nové požiadavky 3.3.22 - 24
* Juraj, Nikolas, Majka, Lea si rozoberú kód systému Pracovné Cesty
* Ak stihneme, začneme lepiť dokopy návrh do dokumentu