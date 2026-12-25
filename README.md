# 16 Drilling: dispozitiv de găurit piese în V

> Model CAD 3D la mărime reală, după un exemplu din cartea Festo *99 examples of pneumatic applications*. Desenele din carte nu sunt incluse; geometria și dimensiunile sunt refăcute de la zero, iar componentele cumpărate sunt simplificate, nu modele Festo oficiale.
>
> Este un concept. Nu a fost construit sau certificat. O persoană calificată trebuie să verifice proiectul înainte de orice utilizare.

![Cadru din simulare](images/overview.png)

O singură unitate de găurit face două găuri în brațele aceleiași piese. Clema strânge piesa, unitatea coboară, găurește, apoi axul liniar o mută la al doilea braț. Un amortizor hidraulic frânează avansul de lucru.

**[Film MP4](https://github.com/sergiudanstan/pneumatic-16-drilling/releases/download/film-1/16-drilling.mp4)**, înregistrat din simularea interactivă.

![Vederi](images/views.png)

## Date principale

| Mărime | Valoare |
|---|---|
| Avansul burghiului | 90 mm |
| Deplasarea între găuri | 220 mm |
| Clema | rotire 0–75° |
| Masa modelului | aprox. 424 kg, 23 de corpuri |

Cartea nu dă dimensiuni. Toate cotele de aici sunt alese.

## Ce s-a verificat

- Poziția de pornire: fără suprapuneri între piese (verificare exactă a nucleului CAD).
- Pozițiile de găurire de la ambele capete, cu clema strânsă, fără suprapuneri (verificare rapidă).
- Ciclul a rulat complet în simularea fizică.

Găurile și așchiile nu se formează în simulare.

Nu s-au verificat rezistența, sudurile, șuruburile, ancorarea, vibrațiile, debitul de aer și toate combinațiile de mișcări.

## Pericole nerezolvate în model

- **Burghiul este neprotejat.** Comanda cu două mâini desenată aici nu este dimensionată ca funcție de siguranță și nu îi protejează pe ceilalți din jur. Este nevoie de apărătoare.
- **Unitatea verticală poate coborî** la pierderea aerului. Este nevoie de blocare pe tijă.
- **Clema** poate prinde degetele.

## Fișiere

- `drilling.step`: ansamblul complet, în mm
- `model/`: sursa parametrică Partdown (`main.asm.txt` este ansamblul)
