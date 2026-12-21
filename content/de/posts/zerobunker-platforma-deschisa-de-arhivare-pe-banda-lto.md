---
title: "ZeroBunker: Ich habe eine offene Plattform für die Archivierung auf LTO-Band gebaut"
date: 2026-12-21T13:55:00+02:00
image: '/images/zerobunker-app.png'
tags: ['zerobunker', 'lto', 'backup', 'open-source']
---

Ich habe [ZeroBunker](https://zerobunker.eu) gebaut, eine Open-Source-Plattform, auf der **jeder mit LTO-Technik zum Anbieter für Langzeitarchivierung werden kann**, zu Preisen, die er selbst festlegt.

## Woher die Idee kommt

Sie entstand aus einem eigenen Bedarf. Ich arbeite mit künstlicher Intelligenz und sammle viele Daten: Trainingsdatensätze, Modelle, Archive, die ich monatelang nicht öffne, die ich mir aber nicht leisten kann zu verlieren.

Cloud-Speicher kostet jeden Monat, und zwar endlos, und alle Daten liegen bei einer einzigen Firma. **Ich wollte es umgekehrt: einmal bezahlen und die Daten an mehreren Orten haben, bei verschiedenen Menschen.**

LTO-Band ist dafür gemacht. Die Kassette wird einmal beschrieben und liegt dann im Regal, vom Netz getrennt. Sie verbraucht keinen Strom und kann nicht aus der Ferne angegriffen werden.

## Was ZeroBunker ist

ZeroBunker ist keine Speicherfirma. Es ist Open-Source-Software (Lizenz AGPL-3.0) und ein öffentliches Verzeichnis unabhängiger Anbieter.

Jeder Anbieter hat seine eigene Ausrüstung, sein eigenes Land, seine eigenen Preise und seine eigenen Zahlungskonten. Die Plattform besitzt keine Kassetten, nimmt kein Geld ein und kassiert keine Provision.

Die Dateien werden auf deinem Computer verschlüsselt, in der Desktop-App, bevor sie losgehen. **Weder der Anbieter noch die Plattform können sie lesen.** Das Tresor-Passwort und der Archivcode bleiben nur bei dir. Wenn du sie verlierst, kann sie dir niemand wiederherstellen.

Du zahlst am Anfang direkt an den Anbieter: für den temporären Upload und die Archivierung. Solange die Daten auf dem Band liegen, zahlst du nichts. Du zahlst erst wieder, wenn du eine Wiederherstellung brauchst.

## Jeder mit LTO-Technik kann Anbieter werden

Wenn du ein LTO-Laufwerk hast und einen Ort, an dem du die Kassetten offline lagern kannst, kannst du dich bewerben. Du brauchst außerdem einen S3-kompatiblen Speicher für den temporären Upload und eine Zahlungsmethode: ein Stripe-Konto für Karten oder eine Bitcoin-Wallet.

**Die Preise bestimmst du.** Die Plattform gibt keinen Tarif vor. Das Geld geht direkt auf dein Konto.

Jeder Antrag wird geprüft und genehmigt, bevor er im Verzeichnis erscheint. Nach der Freigabe bestätigt der Anbieter jeden Monat, dass er alle Kassetten hat. Wer nicht bestätigt, fliegt aus der Liste, und Vorfälle bleiben in seiner öffentlichen Historie, die er nicht löschen kann.

Das Verzeichnis ist gerade erst geöffnet und hat noch keine freigegebenen Anbieter. Wenn du die Ausrüstung hast, kannst du zu den Ersten gehören.

## Meine Regel: die Daten an drei Orten

Daten, die wichtig sind, sollten an drei Orten liegen, nicht nur an einem.

1. **Die erste Kopie bei einem ZeroBunker-Anbieter.**
2. **Die zweite Kopie bei einem anderen ZeroBunker-Anbieter**, am besten aus einem anderen Land. Die App lässt dich bis zu drei Anbieter wählen, und jeder bewahrt eine vollständige Kopie auf.
3. **Die dritte Kopie bei dir zu Hause.** Bitte deinen Anbieter, dir eine LTO-Kassette mit deinem Archiv nach Hause zu schicken. Das vereinbarst du direkt mit ihm, nicht über die Plattform.

Wenn ein Anbieter verschwindet, bleibt dir der andere. Wenn beide verschwinden, liegt die Kassette im Schrank. **So bist du sicher, dass du die Daten nicht verlierst.**

## Die Plattform gibt keine Garantie

Ich sage es direkt: **ZeroBunker garantiert nichts.** Es ist eine offene Plattform für alle. Die monatliche Bestätigung ist die Erklärung des Anbieters, niemand geht hin und zählt seine Kassetten.

Was die Plattform bietet, ist Transparenz: Code, den du lesen kannst, Verschlüsselung, die bei dir stattfindet, und die öffentliche Historie jedes Anbieters. Deshalb bestehe ich auf den drei Kopien. Die Sicherheit kommt daher, dass deine Daten an mehreren Orten liegen, nicht aus einem Versprechen.

## Wo du es findest

Die App gibt es auf [zerobunker.eu](https://zerobunker.eu), für macOS, Windows und Linux. Der Code liegt auf GitHub: [die Desktop-App](https://github.com/ZeroBunker/ZeroBunker) und [der Server](https://github.com/ZeroBunker/backend).

Wenn du Daten langfristig aufbewahren willst, schau dir das Projekt an. Wenn du LTO-Ausrüstung hast, bewirb dich und leg deine Preise fest.
