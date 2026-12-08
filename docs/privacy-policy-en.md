---
title: Privacy Policy
lang: en
---

# MedVigil Privacy Policy

[Versión en español](privacy-policy.html)

**Effective date:** [PUBLICATION-DATE]

This policy explains what data **MedVigil** (Android app, `com.medvigil.app`) handles, where it is stored, and how you can delete it.

**Responsible party:** Edson Burgos Macedo, independent developer, Mexico.
**Contact:** [edsonburgosmacedo@gmail.com](mailto:edsonburgosmacedo@gmail.com)

## Summary

- MedVigil works **without internet**. The app does not have the internet permission, so it cannot send your data to any server.
- There are **no accounts, ads, analytics, or third-party tools** that collect information.
- Your data is stored **on your phone**. The developer has no access to it.
- Your data only leaves your phone if **you** choose to share a report or add an appointment to your calendar, or if **Android backup** is turned on (see section 3).

## 1. Data the app stores

MedVigil stores the information you enter in the app's private storage on your phone:

| Type | What it includes |
|---|---|
| People | Name and color of each person whose treatments you track |
| Treatments | Medication name, dose, schedule, duration, dose stages, pauses, and optional instructions |
| Dose log | Whether each dose was taken, taken late, or missed; the time; and any corrections you make, with their date |
| Journal | Notes you write about a treatment (for example, symptoms) and their optional intensity |
| Appointments | Date and time, specialty or reason, doctor, place, note, and reminders; and prescription refill reminders |
| Preferences | Theme, language, sound, vibration, and other reminder settings |
| Technical data | The alarms scheduled on the phone, so they go off on time |

Some of this information is **health information**. That is why it is never sent anywhere and is not written to the app's logs.

The app does **not** access your contacts, location, photos, microphone, camera, or calendar. The optional flashlight in alarm mode uses the flash without camera access.

## 2. What MedVigil does not do

- It does not collect, sell, or share your data with the developer or third parties.
- It does not show ads.
- It does not use analytics, third-party crash reporting, or advertising identifiers.
- It does not require you to create an account or sign in.

## 3. When data can leave your phone

Only in these cases, and never to the developer:

**a) Android backup.** If backup is turned on for your phone, Android may include MedVigil's data in your Google Account backup and restore it when you set up a new phone or transfer data between phones. That service is provided by Google and Android under [Google's Privacy Policy](https://policies.google.com/privacy); MedVigil has no access to that backup. According to Android's documentation, since Android 9 the backup is encrypted with your phone's screen lock if you have one set. You can turn backup off in your phone's settings (usually *Settings → Google → Backup*; the path varies by manufacturer).

**b) PDF report.** When you create a report, the PDF is generated on your phone. If you choose *Share*, it is sent to the app you select (email, messaging, etc.). If you choose *Print*, it goes to the print service you use. MedVigil temporarily keeps only the most recent report and replaces it when you create a new one.

**c) Adding an appointment to your calendar.** This option opens your calendar app with the appointment's title, date and time, place, doctor, and note already filled in. The event is saved only if you confirm it in that app. MedVigil does not read your calendar.

Once you share information with another app or service, its use is governed by that third party's privacy policy.

## 4. Permissions and what they are used for

| Permission | Use |
|---|---|
| Notifications (`POST_NOTIFICATIONS`) | Show dose, appointment, and prescription reminders |
| Exact alarms (`SCHEDULE_EXACT_ALARM`) | Make reminders go off at the exact time |
| Run at startup (`RECEIVE_BOOT_COMPLETED`) | Reschedule reminders after the phone restarts |
| Vibration (`VIBRATE`) | Use the vibration pattern you choose for reminders |
| Full screen (`USE_FULL_SCREEN_INTENT`) | Show alarm mode over the lock screen, only if you turn it on |
| Do Not Disturb access (`ACCESS_NOTIFICATION_POLICY`) | Let reminders sound while Do Not Disturb is on, only if you turn it on and grant access |
| `WAKE_LOCK`, `FOREGROUND_SERVICE`, `ACCESS_NETWORK_STATE` | Added by Android's WorkManager library, which the app uses to periodically check that reminders are still scheduled. The app does not connect to the internet |

You can revoke any permission in your phone's settings. If you do, the related reminders may stop working or arrive late.

## 5. Notifications on the lock screen

Reminders show the medication name and, if you track several people, whose dose it is. MedVigil marks its reminders as private content. If you choose to hide sensitive content on the lock screen in your phone's settings, only the reminder title (for example, "Time for your medication") will appear there, without medication names. Alarm mode, if you turn it on, shows the full dose over the lock screen.

## 6. How long data is kept and how to delete it

Your data stays on your phone until you delete it:

- **In the app:** you can delete treatments (their history is deleted too), appointments, and journal notes. When you remove a person, their history is kept; to delete it, use one of the options below.
- **Everything at once:** go to *Phone settings → Apps → MedVigil → Storage → Clear data*, or uninstall the app.
- **Backup:** if Android backed up the data to your Google Account, you can manage or delete that backup from your Google Account (for example, in Google Drive, under *Backups*).

Because the developer does not receive or store your data, there is no data of yours that the developer can look up or delete on request.

## 7. Security

Data is stored in the app's private storage, which Android does not let other apps access. We recommend using a screen lock on your phone.

## 8. Children

MedVigil is not directed at children under 13. An adult may track the treatments of a child in their care; that data is handled like any other: it stays on the phone.

## 9. Changes to this policy

If the app changes how it handles data, we will update this policy **before** releasing that change and update the effective date.

## 10. Contact

For any questions about this policy or your data:
**Edson Burgos Macedo**, [edsonburgosmacedo@gmail.com](mailto:edsonburgosmacedo@gmail.com)
