# Lašu medības: noslēpumainā loma

## Spēles mērķis
Atrodi noslēpumaino lašu vietu, pirms beidzas gājieni. Jo ātrāk to atrodi, jo vairāk punktu iegūsti.

## Noteikumi
- Izvēlei ir piecas vietas: Lašu upe, Priedes krasts, Vecais tilts, Meža piestātne un Miglainais līcis.
- Noslēpumainā lašu vieta ir Miglainais līcis.
- Spēlētājam ir 3 gājieni. Katra vietas izvēle patērē vienu gājienu un tiek pievienota maršrutam.
- Ja mērķa vieta atrasta, punkti ir `atlikusie gājieni * 10 + 15`.
- Ja mērķa vieta nav atrasta trīs gājienos, spēle beidzas ar 0 punktiem.
- Pēc uzvaras vai zaudējuma vietu pogas vairs nemaina spēles stāvokli. **Sākt no jauna** atiestata gājienus, punktus un maršrutu.

## Pārbaudes scenāriji
1. **Uzvara pirmajā gājienā:** izvēlēts Miglainais līcis; rezultāts ir 35 punkti. Pēc tam izvēlēta cita vieta, un gājieni, punkti un maršruts nemainās.
2. **Zaudējums pie limita:** izvēlēta Lašu upe, Priedes krasts un Vecais tilts; pēc trešā gājiena parādās zaudējuma ziņa, punkti ir 0, un turpmākie klikšķi neko nemaina.
3. **Uzvara pēdējā gājienā:** pēc Lašu upes un Oļu krasta izvēles trešajā gājienā izvēlēts Miglainais līcis; rezultāts ir 15 punkti.
- Visos trīs scenārijos pārlūka konsolē nebija sarkanu kļūdu.

## Atsauksme un uzlabojums
- **Klasesbiedra atsauksme:** vēl nav saņemta. Pēc tam, kad klasesbiedrs patstāvīgi izspēlēs spēli, šeit ieraksti viņa faktisko atsauksmi.
- **Ieviestais uzlabojums:** noteikumos tagad skaidri redzams 3 gājienu limits un punktu formula. Pēc katras izvēles spēlētājs redz pārmeklēto maršrutu un atlikušo gājienu skaitu.

## Projekta faili
- `index.html` — noslēguma lašu meklēšanas spēle.
- `README.md` — spēles mērķis, noteikumi un pārbaudes rezultāti.
- `31.html`–`35.html` — iepriekšējo tēmas stundu darbi.

## Atvēršana
Atver projekta mapē `index.html` ar pārlūku, piemēram, Microsoft Edge.
