# Privacy Policy — Swarlay

**Last updated: 30 November 2026**

This Privacy Policy explains how the Swarlay app ("Swarlay", "the app", "we") handles
information. Swarlay is published by Mayur Prajapati ("the developer"). By using the app you
agree to this policy.

In short: **Swarlay has no accounts and never uploads your audio, recordings or projects.** To
find and fix crashes and to learn which features are used, the app sends **crash reports and
usage statistics** to Google Firebase. These do not include your name, email, song titles,
file names, links or any audio.

## 1. Information stored on your device

Everything you create in Swarlay is stored locally on your phone and is never uploaded to the
developer:

- Your projects, including the audio you import, and anything derived from it (markers, loop
  points, presets, separated stems, lyrics).
- Your recordings.
- Your practice journal, lesson progress and voice checks.
- Your settings and preferences.

This data lives in the app's own storage (and, if you turn it on, a `Swarlay` folder you
control). Deleting a project in the app removes its files; uninstalling the app removes all of
it.

## 2. Crash reports and usage statistics

Swarlay uses two Google Firebase services, **Firebase Crashlytics** and **Google Analytics for
Firebase**, to tell the developer when the app crashes and how it is used. This information is
used only to fix problems and decide what to improve. It is not sold, not used for
advertising, and not combined with other data about you.

**What is collected**

- **Crash reports and errors**: when the app crashes or an action fails (for example, a
  download or a stem split), the technical details: the error and where in the code it
  happened, the screen that was open, and the steps leading up to it in the app.
- **Feature use**: which screens are opened and which actions are taken, with their settings.
  For example: that a project was created from a YouTube link; that stems were separated with
  a given engine, and how long it took; that a track was saved as MP3 at a given speed and
  pitch; that a recording was made, and how long it was; how long a practice session lasted,
  and which tool was used; and the score of a singing lesson.
- **App settings** that affect behaviour, such as theme and stem-separation mode.
- **Device and app information**: device model and manufacturer, Android version, processor
  type, screen size, language, app version, country (derived from your IP address, which the
  developer does not receive), and an app-instance identifier that Firebase generates at random
  for this installation. Firebase also records when the app is first opened and updated, and how
  long it is used.

**What is not collected**

- Your name, email, phone number or contacts.
- Any audio, recording, project, stem or lyrics.
- Song titles, artist names, file names, folder names or links you enter.
- Your precise location.
- The advertising ID. Swarlay contains no advertising.

**Who processes it**: Google LLC, as Firebase's provider, on the developer's behalf. Google's
handling is described at https://firebase.google.com/support/privacy and
https://policies.google.com/privacy. Firebase may process data on servers outside your country.

**How long it is kept**: Crashlytics keeps crash reports for 90 days. Analytics event data is
kept for 14 months, after which only aggregated reports remain.

**Your choices**: you can reset the app-instance identifier by clearing the app's data or
reinstalling it. To have data tied to your installation deleted, contact the developer (section
10).

## 3. Network connections to other third parties

Apart from Firebase, Swarlay has no servers of its own. It connects to third-party services only
to carry out an action you ask for, and only sends what that action needs:

| When | Service contacted | What is sent |
|------|-------------------|--------------|
| You create a project from a YouTube or Spotify link | YouTube, and Spotify's public page | The link you provide |
| The app finds a picture for a project | Apple iTunes Search, YouTube, Spotify's public page | The song's title and artist (from the file's tags or the project name) |
| You search for lyrics | LRCLIB (lrclib.net) | Words from the song's title, or what you typed, and the song's length |
| You download a stem-separation model | Hugging Face | A standard request for the model file |
| The app lists online backing tracks | GitHub | A standard request for the track list and the tracks you download |
| The app checks for or downloads an update | GitHub | A standard request for the latest release and its file |
| You use an optional splitter server you configured | The server address you entered | The audio to be separated |

As with any internet request, the service you contact can see your device's IP address and
standard request information. These services are operated by other companies and are governed by
**their own** privacy policies, not this one. Swarlay does not add your name, email, or any
identifier to these requests.

Stem separation and all audio processing run **on your device**. Audio is not uploaded for
processing unless you deliberately configure your own splitter server.

## 4. No advertising or selling of data

Swarlay shows no advertising and does not read the advertising ID. The developer does not sell
your information, and shares it only with the service providers named above.

## 5. Permissions

Swarlay requests Android permissions only for features you use:

- **Microphone**: to record your voice and for voice/practice features. Audio is recorded only
  while you are using those features and is saved on your device.
- **Storage / All files access**: to import audio you choose and to save your work where you
  can find it.
- **Notifications**: to show the progress of a download or an update running in the background.
- **Internet**: for crash reports and usage statistics (section 2) and the connections in
  section 3.
- **Install packages**: so the app can install an update it has downloaded, after you confirm.

## 6. Updates

Swarlay updates itself from its public releases on GitHub. It periodically asks GitHub for the
latest release and, when a newer version exists, downloads it and asks you before installing.

## 7. Children

Swarlay is not directed at children under 13, and the developer does not knowingly collect
personal information from them. The statistics in section 2 do not identify anyone. If you
believe a child's data has been collected, contact the developer and it will be deleted.

## 8. Your rights

Depending on where you live (for example, under the GDPR in the EU/UK or India's Digital
Personal Data Protection Act), you may have the right to access, correct or delete data about
you, or to object to its processing. Because the statistics are tied only to a random
installation identifier, the developer can act on a request only with that identifier or
enough detail to find it; contact the developer for help. The legal basis for crash reports
and usage statistics is the developer's legitimate interest in keeping the app working and
improving it.

## 9. Changes to this policy

This policy may be updated from time to time. The "Last updated" date above will change when it
does, and the current version is always the one published with the app's releases.

## 10. Contact

Questions or requests about this policy can be raised through the issue tracker of the Swarlay
releases repository on GitHub, or via the developer's website at https://mayurprajapati.in.
