# Scriptorium privacy notice

Last updated: 25 December 2026. Scriptorium belongs to Emanuele Dodaro.

## In short

- The author of the app runs no server for Scriptorium and receives neither your books nor your data.
- No usage statistics, no advertising, no tracking, no Scriptorium account.
- Apart from the request "is there a new version?", which you can turn off, something leaves your device only when you use a feature that needs it: Google Drive, the AI assistant, dictation, the Android spell checker, pages you open in the browser, files you hand to other programs.

## What stays on your device

- Books, chapters, cards, story architecture, comments, pictures, earlier versions, progress, backups and settings. They are files in the app's folder, not encrypted: whoever can use your device with your user can read them.
- What you write for publishing: for example name, address, phone and e-mail for the legal deposit, the list of publishers you sent a book to, the comments of beta readers.
- The sales reports you import: they stay on that device only.
- The conversations with the AI assistant beside the text: on that device only. They do not go into the books, to Google Drive, into the app's backups or into Android backup. You can delete them one by one.
- The keys of the AI assistant and the Google sign-in: in a protected store, encrypted with the tools of Windows, Android, Linux or Mac. They never go into the books or to Drive.

If Android backup is on, the system may copy the app's data (books, settings, legal deposit data) to your Google account. Keys, the Drive sign-in, sales and the conversations with the assistant are excluded. It is an Android feature, which you can turn off in the phone settings.

## Network connections

This is the full list of the connections the app makes. Except for the check for new versions, which is on by default and can be turned off, if you do not use the feature the connection does not happen.

## New versions (if you downloaded the app from the website)

At most once a day Scriptorium asks GitHub (api.github.com) which is the latest published version. Nothing of yours is sent: no books, no name, no device identifier, not even the version you use. As with any connection, GitHub receives your IP address, date and time, the name «Scriptorium» as the program asking and the technical data of the connection, and handles them under its privacy statement (docs.github.com/site-policy/privacy-policies).

The app never downloads or installs anything by itself: «Download» opens the Scriptorium page in your browser. You can turn the check off in the Settings. The Play Store version has no such check.

## Google Drive (optional)

- Sign-in with your Google account (accounts.google.com, oauth2.googleapis.com; on Android through the Google services of the phone).
- Synchronization of books, backups and the library of the e-books you add (www.googleapis.com). It includes the fonts you add and the notebook of ideas. The files go to your Drive, in the Scriptorium folders.
- The permission requested (drive.file) covers only the files created by the app: Scriptorium cannot see your other files. It reads the e-mail address of the account only to show you which one is connected.
- «Disconnect» removes the sign-in from the device. You can also revoke it at any time at myaccount.google.com/permissions. The files stay in your Drive until you delete them.

Scriptorium's use and transfer to any other app of information received from Google APIs adheres to the Google API Services User Data Policy, including the Limited Use requirements.

## AI assistant (optional)

- It works with your own key. The app sends the request directly to the service you choose: Anthropic (api.anthropic.com), OpenAI (api.openai.com) or Google Gemini (generativelanguage.googleapis.com). The author of the app does not see it.
- Only when you ask, the texts needed for that request are sent: for example the scene or chapter, cards and the memory of the saga, the story architecture (premise, themes, setting, conflict, structure, plots), the book's data, pictures to retouch. In Settings → AI assistant you can stop cards and architecture from being sent from that device; the name of the card you ask about and, in translations, the names whose translation you decided may still be sent. For a translation, the text of the whole book. The signature and contacts of publisher proposals are not sent.
- In the conversation beside the text, each message also sends the last exchanges (your requests and the answers), with the text you are working on, the cards and the story architecture. The comments you write on the text are not sent.
- Each service keeps and uses data under its own terms. As of 22 December 2026, according to their pages: results of Claude batch translations stay available for 29 days; OpenAI does not use API data to train models by default and keeps monitoring logs for up to 30 days; Gemini keeps requests for up to 55 days on a paid plan and 1 day on the free one. For apps offered in Europe, Google requires the paid Gemini service.
- Privacy notices: anthropic.com/legal/privacy, openai.com/policies/privacy-policy, policies.google.com/privacy.

## Dictation (optional)

The microphone turns on only when you press its button, and we ask for your permission the first time. Your voice is processed by the speech recognition of the system: on Android it is the device's service (often Google's), on Mac it is Apple's. Where possible it works on the device; otherwise it may send the audio to its provider's servers, under that provider's privacy notice. On Windows dictation is Windows voice typing, which you start yourself and which sends your voice to Microsoft's services. On Linux there is none.

Scriptorium does not record, keep or receive the audio: it only receives the text, which stays in your book.

## Spell check

The underlines use the spell checker of the system. On Android it is the service chosen in the device settings (for example the keyboard's): the app hands it the text to check, and that service may send it to its servers under its own privacy notice. You can turn the check off in the Settings of Scriptorium, or choose another spell checker in those of Android. On Windows, Mac and Linux the dictionaries of the computer are used. Synonyms are inside the app and do not use the network.

## Pages opened in the browser

Some buttons open the browser: pages to create the AI key, official sources (for example KDP, libraries, audiobook platforms), the «Sostieni Scriptorium» button. From there the rules of those sites apply.

## Donations

«Sostieni Scriptorium» (support Scriptorium) opens the author's PayPal page in the browser. The app handles no payments and no data, and a donation unlocks nothing. If you donate, PayPal tells the author what its terms provide (for example your name and e-mail).

## Files handed to other programs

When you use «Share», «Open with», sending to Kindle or e-mail, the file goes to the program or service you choose. Scriptorium does not read your mail. Direct sending with Gmail is off in this version.

Reading aloud uses the voices of the system; on Android the app picks only voices that do not need the internet. The EPUB check, if installed, runs on your computer.

## Other people's data

If you enter names or contacts of others (publishers, beta readers), they stay in your files and, if you connect Drive, in your Drive. You decide whether and how long to keep them.

## Deleting your data

- In the app you can delete books and cards, remove the AI keys and disconnect Drive: do it before uninstalling.
- On Android, uninstalling deletes the app's data from the device. On Windows, Linux and Mac uninstalling leaves them: to remove them delete the data folder (Windows: %APPDATA%\it.dodaro\scriptorium; Linux: ~/.local/share/it.dodaro.scriptorium; Mac: ~/Library/Application Support/it.dodaro.scriptorium).
- You delete the files on Google Drive from your Drive.

## Contact and changes

The author keeps no data about users, except what PayPal passes on if you donate and what you write to the author. For questions or to exercise your rights (access, correction, erasure, complaint to the data protection authority) write to scriptorium@emanueledodaro.com. If the app changes how it handles data, this notice is updated with a new date.
