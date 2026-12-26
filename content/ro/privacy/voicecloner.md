---
title: Voice Cloner — Politica de confidențialitate
build:
  list: never
  render: always
---

**Data intrării în vigoare: 26 decembrie 2026**

Aplicația Voice Cloner pentru iPhone este oferită de Craciun Florentin Simion, România. Pentru întrebări scrie la krakiun@gmail.com.

## Pe scurt

Nu primim niciun fel de date de la tine. Aplicația nu are cont, server, reclame, statistici de utilizare sau urmărire. Înregistrările și textele rămân pe telefonul tău până când hotărăști tu să le trimiți, să pornești copia de rezervă pe un server al tău sau să generezi clipuri ori fraze cu un furnizor ales de tine.

## Ce păstrează aplicația pe telefon

- înregistrările vocii tale și textul frazelor citite;
- proiectele și listele de fraze pe care le creezi sau le imporți;
- setările, inclusiv cheia ta publică age, dacă adaugi una;
- dacă folosești copia de rezervă: adresa serverului tău, lista fișierelor trimise acolo cu textele lor și parola sau cheia secretă. Parola stă în Keychain, doar pe acest telefon;
- dacă folosești voci sau fraze generate: cheia API de la furnizor, tot în Keychain, doar pe acest telefon, regiunea contului, ultima voce și ultimul model alese și ce voce a făcut fiecare clip.

Aplicația nu cere și nu păstrează cheia privată age. Înregistrările din aplicație nu intră în copiile de siguranță iCloud sau de pe calculator.

## La ce folosește permisiunile

- **Microfon:** înregistrează frazele pe care le citești și măsoară zgomotul și nivelul vocii înainte de sesiune.
- **Recunoaștere vocală (opțional):** verifică dacă ai rostit toate cuvintele. Verificarea se face numai pe telefon. Dacă telefonul nu o poate face local pentru limba aleasă, verificarea nu apare, iar sunetul nu este trimis nicăieri.
- **Cameră (opțional):** scanează codul QR al cheii tale publice. Imaginea nu se salvează.
- **Rețea locală (opțional):** trimite setul pe calculatorul tău prin Wi-Fi sau copia de rezervă pe un server din rețeaua ta.

Poți retrage oricând o permisiune din Configurări iOS, la Voice Cloner.

## Când pleacă datele de pe telefon

Numai când pornești tu exportul, copia de rezervă, generarea cu o voce AI sau scrierea de fraze cu un model AI. La export:

- **Prin Wi-Fi:** calculatorul tău descarcă setul direct de pe telefon, după ce introduci codul de pe ecran. Datele nu trec prin serverele noastre. Legătura din rețeaua ta locală folosește HTTP, care nu este criptat. Folosește o rețea în care ai încredere sau pornește criptarea age.
- **Prin cablu:** aplicația pune o copie temporară a setului într-un dosar vizibil în Finder și în aplicația Fișiere. O șterge când confirmi că ai copiat dosarul sau când ieși din ecranul de export. Dacă aplicația a fost închisă între timp, o șterge la următoarea pornire.
- **Prin AirDrop sau Fișiere:** aplicația face o arhivă ZIP și deschide meniul de partajare iOS. Arhiva ajunge unde alegi tu: alt dispozitiv, un dosar sau altă aplicație, inclusiv un serviciu online dacă îl alegi. De acolo se aplică regulile serviciului ales.

După export, copiile de pe calculator sau din locul ales de tine și programele cu care antrenezi modelul sunt sub controlul tău și nu intră sub această politică.

Dacă imporți o listă de fraze dintr-un link, aplicația descarcă doar acel fișier de la adresa pe care ai scris-o. Serverul respectiv vede, ca orice site, adresa IP a telefonului. Aplicația nu îi trimite nimic despre tine sau despre proiect.

## Copia de rezervă pe serverul tău

Este opțională și oprită până când adaugi un server. Îl alegi și îl controlezi tu: un spațiu compatibil S3 sau un server FTP. Noi nu primim fișierele, adresa sau parola și nu avem acces la ele.

- **Ce se trimite:** înregistrările păstrate, textele lor, numele și limba proiectului și lista fișierelor. Dacă ai pornit criptarea age, înregistrările și textele sunt criptate înainte să plece.
- **Când:** după ce pornești copierea automată, aplicația trimite singură fișierele noi, la scurt timp după ce le păstrezi, uneori și după ce ieși din ea. O poți limita la Wi-Fi, o poți opri oricând sau poți copia doar când apeși butonul.
- **Cum:** spațiile S3 se folosesc prin HTTPS. Fără criptarea conexiunii se poate lucra doar cu un server S3 din rețeaua ta locală sau cu FTP, dacă oprești tu TLS. În acest caz, aplicația te avertizează că parola și înregistrările circulă necriptate.
- **Ștergere:** ce ștergi de pe telefon rămâne pe server. De acolo ștergi tu fișierele. Dacă citești din nou o frază, înregistrarea nouă o înlocuiește pe cea veche și pe server.

Dacă serverul aparține unei firme, de exemplu un serviciu de stocare, se aplică și regulile ei.

## Voci generate

Este opțional și oprit până când adaugi o cheie API. Poți genera clipuri cu ElevenLabs, Microsoft Azure, Deepgram, Rime sau Sarvam AI, prin contul tău de la furnizor. La fel, poți cere fraze noi de la un model de text: Claude (Anthropic) sau OpenAI. Noi nu primim cheia, textele sau clipurile.

- **Ce se trimite pentru voce:** textele pe care le generezi, vocea și limba alese și cheia ta API, direct de pe telefon la furnizorul ales, prin HTTPS. Înregistrările tale nu se trimit.
- **Ce se trimite când ceri fraze noi:** instrucțiunile pentru model, cu limba proiectului și numărul de fraze, tema scrisă de tine, câteva fraze din proiect și cele tocmai scrise, ca să nu se repete, și cheia ta API, tot direct la furnizorul ales, prin HTTPS. Înregistrările tale nu se trimit.
- **Când:** aplicația îți cere acordul înainte de primul text trimis la un furnizor. Verificarea cheii, listele de voci și de modele și mostrele înseamnă tot o legătură cu el. Ca orice serviciu online, vede și adresa ta IP.
- **Mai departe:** furnizorul prelucrează textele după politica lui de confidențialitate și îți facturează folosirea. Unii pot păstra textele sau le pot folosi pentru serviciile lor, așa că citește-le regulile înainte.
- **Ștergere:** când ștergi cheia din aplicație, ea dispare de pe telefon. La furnizor o oprești tu, în contul tău.

## Criptare

Criptarea este opțională. Dacă adaugi o cheie publică age și pornești criptarea, fiecare înregistrare nouă este criptată când o păstrezi. Cele făcute înainte rămân necriptate pe telefon până când alegi să le criptezi, dar, cât timp criptarea este pornită, sunt criptate la export și în copia de rezervă, împreună cu tabelul cu texte. Fișierele trimise pe server înainte să pornești criptarea rămân acolo necriptate până când le ștergi tu.

Nu sunt criptate cu cheia ta textele frazelor din aplicație și fișierele care conțin numele și limba proiectului și lista numelor de fișiere. Numele proiectului apare și în numele arhivei sau al dosarului.

Înregistrările criptate le poate deschide doar cine are cheia privată. Dacă o pierzi, nici noi nu le putem recupera.

## Cât timp păstrăm datele și cum le ștergi

Noi nu avem datele tale, deci nu avem ce păstra sau șterge. Pe telefon, înregistrările păstrate rămân până când le ștergi din aplicație sau ștergi aplicația.

În Setări, la **Spațiu de stocare**, vezi cât ocupă aplicația. Poți șterge fișierele temporare, înregistrările trimise deja, pe cele ale unui proiect sau pe toate. Textele frazelor rămân până când ștergi fraza, lista sau proiectul.

Copiile făcute pentru export sunt șterse de pe telefon de aplicație, după trimitere sau când ieși din ecranul de export, cel târziu la următoarea pornire. Tu ștergi doar ce ai copiat în altă parte, de exemplu pe calculator sau pe serverul tău.

Dacă elimini serverul din aplicație, parola lui se șterge de pe telefon. Lista fișierelor trimise și textele lor se șterg odată cu proiectul.

## Vocea altor persoane

Vocea este o informație personală. Înregistrează doar vocea ta sau a cuiva care ți-a dat acordul clar pentru înregistrare și pentru antrenarea unui model.

## Date gestionate de Apple

Dacă ai ales în Configurări iOS să împarți date de diagnostic cu dezvoltatorii, Apple ne poate trimite rapoarte tehnice despre blocarea aplicației. Ele nu conțin înregistrările sau textele tale. Apple ne arată și statistici generale despre descărcări din App Store. Se aplică politica de confidențialitate Apple.

## Copii

Aplicația nu se adresează copiilor și nu colectează date de la nimeni.

## Drepturile tale

Dacă ne scrii, folosim adresa ta doar ca să îți răspundem. Poți cere să îți arătăm, să corectăm sau să ștergem mesajele primite de la tine. Te poți adresa și autorității de protecție a datelor din țara ta. În România, aceasta este ANSPDCP.

## Modificări

Dacă aplicația începe să folosească date în alt fel, actualizăm această pagină înainte de lansarea versiunii respective.
