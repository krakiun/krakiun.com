---
title: "Politica de confidențialitate Reportofon"
date: 2026-12-24T20:00:00+02:00
url: "/reportofon/confidentialitate/"
build:
  list: never
  render: always
---

Ultima actualizare: 24 decembrie 2026

Reportofon este o aplicație de înregistrări vocale care funcționează pe telefonul
tău. Noi, cei care o facem, nu primim niciun fel de date de la ea.

## Ce date colectăm

Niciunele. Aplicația nu are cont, nu se conectează la niciun server al nostru, nu
conține analiză de utilizare, reclame sau cod al unor terți care urmărește
utilizatorii.

## Ce rămâne pe telefon

- **Înregistrările** și datele lor (titlu, dată, durată, marcaje) sunt păstrate doar
  în spațiul privat al aplicației de pe dispozitiv. Nu sunt incluse în backupul iCloud
  sau în cel de pe calculator.
- **Codul PIN** nu este păstrat ca atare: în Keychain se ține doar o valoare derivată
  din el, care nu părăsește dispozitivul.
- **Cheile publice age** pe care le adaugi sunt păstrate în setările aplicației.
  Cheile private nu sunt acceptate și nu sunt salvate niciodată.
- **Fotografia aleasă pentru ecranul privat** este copiată în spațiul aplicației.
- **Datele serverului S3**, dacă adaugi unul: adresa, bucketul și Access Key ID stau
  în setările aplicației, iar Secret Access Key în Keychain, doar pe acest dispozitiv.

## Permisiuni

- **Microfon:** pentru a înregistra.
- **Cameră:** doar pentru a scana codul QR al unei chei publice.
- **Face ID:** ca alternativă la codul PIN. Aplicația nu are acces la datele tale
  biometrice; primește de la sistem doar răspunsul „reușit” sau „nereușit”.

## Când pleacă date de pe telefon

Doar când alegi tu:

- când trimiți o înregistrare prin meniul de partajare al iOS sau o copiezi pe
  calculator prin cablu;
- când adaugi un server compatibil S3 și pornești copierea automată. Atunci fiecare
  înregistrare terminată este trimisă, prin conexiune HTTPS, direct de pe telefon pe
  serverul ales de tine. Înregistrările criptate cu age pleacă criptate; celelalte
  pleacă necriptate. Noi nu vedem nici fișierele, nici datele serverului.

Din acel moment, fișierul este tratat după regulile aplicației, serviciului sau
serverului către care l-ai trimis.

## Ștergere

Ștergi o înregistrare din aplicație sau ștergi aplicația: toate datele ei dispar de
pe telefon. Nu avem copii, deci nu avem ce șterge sau recupera pentru tine. Ce ai
copiat pe serverul tău S3 rămâne acolo până îl ștergi tu de pe server.

## Copii

Aplicația nu colectează date de la nimeni, indiferent de vârstă.

## Modificări

Dacă această politică se schimbă, versiunea nouă apare la această adresă, cu data
actualizării.

## Contact

reportofon@krakiun.com


# Reportofon Privacy Policy

Last updated: 24 December 2026

Reportofon is a voice recording app that works on your phone. We, the developers,
receive no data of any kind from it.

## What we collect

Nothing. The app has no account, connects to no server of ours, and contains no
analytics, ads or third-party tracking code.

## What stays on the phone

- **Recordings** and their details (title, date, length, bookmarks) are kept only in
  the app's private storage on the device. They are excluded from iCloud and computer
  backups.
- **The PIN** is not stored as such: the Keychain holds only a value derived from it,
  which never leaves the device.
- **age public keys** you add are kept in the app's settings. Private keys are
  refused and never saved.
- **The photo chosen for the private screen** is copied into the app's storage.
- **S3 server details**, if you add a server: the address, bucket and Access Key ID
  are kept in the app's settings and the Secret Access Key in the Keychain, on this
  device only.

## Permissions

- **Microphone:** to record.
- **Camera:** only to scan the QR code of a public key.
- **Face ID:** as an alternative to the PIN. The app has no access to your biometric
  data; the system only tells it whether the check passed.

## When data leaves the phone

Only when you choose:

- when you send a recording through the iOS share sheet or copy it to a computer by
  cable;
- when you add an S3-compatible server and turn on automatic copying. Each finished
  recording is then sent over HTTPS straight from the phone to the server you chose.
  Recordings encrypted with age are sent encrypted; the others are sent unencrypted.
  We see neither the files nor the server details.

From then on, the file is handled under the rules of the app, service or server you
sent it to.

## Deleting

Delete a recording in the app, or delete the app, and its data is gone from the
phone. We hold no copies, so there is nothing for us to delete or recover. What you
copied to your S3 server stays there until you delete it on the server.

## Children

The app collects data from no one, whatever their age.

## Changes

If this policy changes, the new version appears at this address with its date.

## Contact

reportofon@krakiun.com
