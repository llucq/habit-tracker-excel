# Habit Tracker (Excel)

Un habit tracker făcut în Excel, pe 4 luni (septembrie – decembrie). Urmărește zilnic 12 obiceiuri și, separat, starea mentală: dispoziție, motivație și energie, notate de la 1 la 10.

L-am făcut inițial ca sa imi organizez zilele mai bine și să țin undeva evidența a ce fac. Pe parcurs l-am extins cu un dashboard, grafice și monitorizarea stării mentale. Versiunea de aici e cea pregătită pentru GitHub, cu date de exemplu.

> **Datele din fișierul de aici sunt fictive**, simulate doar ca să se vadă cum funcționează tracker-ul.

## Dashboard

![](dashboard.jpg)

## Foaia lunii septembrie

![](septembrie.jpg)

## Cum e organizat

- **O foaie pentru fiecare luna**, cu bife zilnice pentru fiecare obicei/activitate, impartite pe saptamani
- **Sub bife:** progresul zilnic (cat la suta din obiceiuri au fost facute), plus facut / nefacut
- **Coloana de analiza:** pentru fiecare obicei, obiectivul lunar, de cate ori a fost făcut si procentul atins
- **Starea mentala:** note zilnice pentru dispozitie, motivatie si energie, cu medii pe saptamana
- **Dashboard:** comparatia dintre luni, progresul fata de obiectiv pentru fiecare obicei și evoluția stării mentale

## Ce am folosit

- Formule: `COUNTIF`, `COUNTA`, `AVERAGE`, `IFERROR`, `DATE`, referinte intre foi
- Formatare conditionată pentru zilele bifate si pentru procente
- Grafice pentru progresul zilnic si pentru starea mentala
- Casete de bifat (checkbox) pentru fiecare zi

## Cum îl folosești

1. Descarca `habit_tracker.xlsx` și deschide-l în Excel.
2. Schimbă obiceiurile din coloana B cu ale tale.
3. Seteaza obiectivul lunar pentru fiecare obicei in coloana de analiza.
4. Bifează zilnic și notează starea de la 1 la 10. Restul se calculează singur.

**tip:** 
**Ca să ștergi toate bifele**, selectează toate chenarele și apasă **Delete** o singură dată. Dacă apeși a doua oară, dispar și casetele de bifat. Dacă se întâmplă, apasă `Ctrl+Z`.
