---
title: "ZeroBunker: am făcut o platformă deschisă de arhivare pe bandă LTO"
date: 2026-12-21T13:55:00+02:00
image: '/images/zerobunker-app.png'
tags: ['zerobunker', 'lto', 'backup', 'open-source']
---

Am făcut [ZeroBunker](https://zerobunker.eu), o platformă open source în care **oricine are echipament LTO poate deveni furnizor de arhivare pe termen lung**, la prețurile pe care le stabilește singur.

## De unde a pornit

A pornit de la o nevoie a mea. Lucrez cu inteligență artificială și strâng multe date: seturi de antrenare, modele, arhive pe care nu le deschid cu lunile, dar pe care nu-mi permit să le pierd.

Stocarea în cloud se plătește lunar, la nesfârșit, și toate datele stau la o singură firmă. **Eu voiam invers: să plătesc o dată și să am datele în mai multe locuri, la oameni diferiți.**

Banda LTO e făcută pentru asta. Caseta se scrie o dată și stă pe raft, deconectată de orice rețea. Nu consumă curent și nu poate fi atacată de la distanță.

## Ce este ZeroBunker

ZeroBunker nu este o firmă de stocare. Este software open source (licență AGPL-3.0) și un director public de furnizori independenți.

Fiecare furnizor are echipamentul lui, țara lui, prețurile lui și conturile lui de plată. Platforma nu deține casete, nu primește bani și nu ia comision.

Fișierele se criptează pe calculatorul tău, în aplicația desktop, înainte să plece. **Nici furnizorul, nici platforma nu le pot citi.** Parola seifului și codul de arhivare rămân doar la tine. Dacă le pierzi, nu ți le poate reface nimeni.

Plătești la intrare, direct furnizorului: spațiul temporar de încărcare și arhivarea. Cât stau datele pe bandă nu plătești nimic. Mai plătești doar dacă ai nevoie de recuperare.

## Oricine are echipament LTO poate deveni furnizor

Dacă ai o unitate LTO și un loc în care să ții casetele offline, poți aplica. Îți mai trebuie un spațiu de stocare compatibil S3 pentru încărcarea temporară și o metodă de plată: un cont Stripe pentru card sau un portofel Bitcoin.

**Prețurile le decizi tu.** Nu există un tarif impus de platformă. Banii ajung direct în contul tău.

Fiecare cerere este verificată și aprobată înainte să apară în director. După aprobare, furnizorul confirmă lunar că are toate casetele. Cine nu confirmă iese din listă, iar incidentele rămân în istoricul lui public, pe care nu-l poate șterge.

Directorul abia se deschide și încă nu are furnizori aprobați. Dacă ai echipamentul, poți fi printre primii.

## Regula mea: datele în trei locuri

Datele care contează trebuie să stea în trei locuri, nu într-unul singur.

1. **Prima copie la un furnizor ZeroBunker.**
2. **A doua copie la alt furnizor ZeroBunker**, de preferat din altă țară. Aplicația te lasă să alegi până la trei furnizori și fiecare păstrează o copie completă.
3. **A treia copie la tine acasă.** Cere-i furnizorului să-ți trimită la domiciliu o casetă LTO cu arhiva ta. Asta se stabilește direct cu el, nu prin platformă.

Dacă un furnizor dispare, îți rămâne celălalt. Dacă dispar amândoi, ai caseta în dulap. **Așa ești sigur că nu pierzi datele.**

## Platforma nu oferă nicio garanție

O spun direct: **ZeroBunker nu garantează nimic.** Este o platformă deschisă pentru toată lumea. Confirmarea lunară este declarația furnizorului, nimeni nu merge să-i numere casetele.

Ce oferă platforma este transparență: cod pe care îl poți citi, criptare făcută la tine și istoricul public al fiecărui furnizor. De aceea insist pe cele trei copii. Siguranța vine din faptul că datele tale sunt în mai multe locuri, nu dintr-o promisiune.

## Unde o găsești

Aplicația este pe [zerobunker.eu](https://zerobunker.eu), pentru macOS, Windows și Linux. Codul este pe GitHub: [aplicația desktop](https://github.com/ZeroBunker/ZeroBunker) și [serverul](https://github.com/ZeroBunker/backend).

Dacă ai date de păstrat pe termen lung, uită-te peste proiect. Dacă ai echipament LTO, aplică și stabilește-ți prețurile.
