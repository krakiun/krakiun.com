---
title: Voice Cloner — Privacy Policy
build:
  list: never
  render: always
---

**Effective date: 26 December 2026**

The Voice Cloner app for iPhone is provided by Craciun Florentin Simion, Romania. For questions, write to krakiun@gmail.com.

## In short

We do not receive any data from you. The app has no account, server, ads, usage analytics or tracking. Your recordings and texts stay on your phone until you decide to send them, turn on backup to a server of your own, or generate clips or phrases with a provider you choose.

## What the app keeps on your phone

- recordings of your voice and the text of the phrases you read;
- the projects and phrase lists you create or import;
- your settings, including your age public key if you add one;
- if you use backup: the address of your server, the list of files sent there with their texts, and the password or secret key. The password is kept in the Keychain, on this phone only;
- if you use generated voices or phrases: the provider's API key, also in the Keychain and on this phone only, your account's region, the last voice and model you chose, and which voice made each clip.

The app never asks for or stores your age private key. Recordings kept in the app are left out of iCloud and computer backups.

## What the permissions are for

- **Microphone:** records the phrases you read, and measures room noise and voice level before a session.
- **Speech recognition (optional):** checks whether you said every word. This happens only on the phone. If the phone cannot do it locally for the chosen language, the check does not appear and no audio is sent anywhere.
- **Camera (optional):** scans the QR code of your public key. The image is not saved.
- **Local network (optional):** sends the dataset to your computer over Wi-Fi, or the backup to a server on your own network.

You can withdraw a permission at any time in iOS Settings, under Voice Cloner.

## When data leaves your phone

Only when you start an export, turn on backup, generate with an AI voice or have an AI model write phrases. On export:

- **Over Wi-Fi:** your computer downloads the dataset directly from the phone after you enter the code shown on screen. The data does not pass through servers of ours. The connection inside your local network uses HTTP, which is not encrypted. Use a network you trust, or turn on age encryption.
- **By cable:** the app puts a temporary copy of the dataset in a folder that is visible in Finder and in the Files app. It deletes the copy when you confirm that you have copied the folder or when you leave the export screen. If the app was closed in the meantime, it deletes the copy at the next launch.
- **With AirDrop or Files:** the app makes a ZIP archive and opens the iOS share sheet. The archive goes where you choose: another device, a folder or another app, including an online service if you pick one. From there, the rules of that service apply.

After export, the copies on your computer or wherever you sent them, and the software you train with are under your control and are not covered by this policy.

If you import a phrase list from a link, the app downloads only that file from the address you typed. That server sees the phone's IP address, as any website does. The app sends it nothing about you or your project.

## Backup to your own server

Backup is optional and off until you add a server. You choose and control it: an S3-compatible storage space or an FTP server. We do not receive the files, the address or the password, and we have no access to them.

- **What is sent:** the recordings you keep, their texts, the project's name and language, and the list of files. If you turned on age encryption, recordings and texts are encrypted before they leave.
- **When:** once you turn on automatic backup, the app sends new files by itself shortly after you keep them, sometimes also after you leave the app. You can limit it to Wi-Fi, stop it at any time, or back up only when you tap the button.
- **How:** S3 storage is used over HTTPS. An unencrypted connection is possible only with an S3 server on your local network, or with FTP if you turn TLS off. In that case the app warns you that the password and recordings travel unencrypted.
- **Deleting:** what you delete from the phone stays on the server. You delete files there yourself. If you read a phrase again, the new recording replaces the old one on the server too.

If the server belongs to a company, such as a storage service, that company's rules apply as well.

## Generated voices

This is optional and off until you add an API key. You can generate clips with ElevenLabs, Microsoft Azure, Deepgram, Rime or Sarvam AI, through your own account with the provider. In the same way, you can ask a text model for new phrases: Claude (Anthropic) or OpenAI. We do not receive the key, the texts or the clips.

- **What is sent for a voice:** the texts you generate, the voice and language you chose, and your API key, directly from the phone to the provider you chose, over HTTPS. Your recordings are not sent.
- **What is sent when you ask for new phrases:** the instructions for the model, with the project's language and the number of phrases, the topic you typed, a few phrases from the project and those just written, so that they are not repeated, and your API key, also directly to the provider you chose, over HTTPS. Your recordings are not sent.
- **When:** the app asks for your agreement before the first text is sent to a provider. Checking the key, listing voices or models and playing samples also connect to it. Like any online service, it can see your IP address.
- **Afterwards:** the provider processes the texts under its own privacy policy and bills you for the use. Some may keep the texts or use them for their services, so read their rules first.
- **Deleting:** when you delete the key in the app, it is removed from the phone. You turn it off at the provider yourself, in your account.

## Encryption

Encryption is optional. If you add an age public key and turn encryption on, each new recording is encrypted when you keep it. Earlier recordings stay unencrypted on the phone until you choose to encrypt them, but while encryption is on they are encrypted on export and in backups, together with the table of texts. Files sent to the server before you turned encryption on stay there unencrypted until you delete them.

The phrase texts inside the app, and the files that hold the project's name and language and the list of file names, are not encrypted with your key. The project name also appears in the name of the archive or folder.

Only someone with the private key can open encrypted recordings. If you lose it, we cannot recover them either.

## How long data is kept and how to delete it

We do not hold your data, so we have nothing to keep or delete. On the phone, the recordings you keep stay until you delete them in the app or delete the app.

In Settings, under **Spațiu de stocare** (Storage), you can see how much space the app uses. You can delete temporary files, recordings you have already sent, those of one project, or all of them. Phrase texts stay until you delete the phrase, the list or the project.

The app removes the copies it makes for export from the phone after sending or when you leave the export screen, and at the latest at the next launch. You only need to delete what you copied elsewhere, for example to your computer or your server.

If you remove the server from the app, its password is deleted from the phone. The list of files sent and their texts are deleted together with the project.

## Other people's voices

A voice is personal information. Record only your own voice, or the voice of someone who has clearly agreed both to the recording and to training a model with it.

## Data handled by Apple

If you chose in iOS Settings to share diagnostics with developers, Apple may send us technical crash reports. They do not contain your recordings or texts. Apple also shows us general App Store download statistics. Apple's privacy policy applies.

## Children

The app is not aimed at children and does not collect data from anyone.

## Your rights

If you write to us, we use your address only to reply. You can ask us to show, correct or delete the messages we received from you. You can also contact the data protection authority in your country. In Romania this is ANSPDCP.

## Changes

If the app starts using data in another way, we will update this page before that version is released.
