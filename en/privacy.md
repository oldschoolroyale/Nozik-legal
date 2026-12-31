---
layout: default
lang: en
doc: privacy
title: Privacy Policy
permalink: /en/privacy.html
---

# Privacy Policy

<p class="date">Effective {{ site.privacy_date_en }}</p>

Nozik is a menstrual cycle calendar. You trust us with information about your health, so we collect only what the app needs to work, and we never sell your data.

This policy explains what data the Nozik app for Android and iOS (the "app") processes, why, where it is stored, and how to delete it.

## 1. Who is responsible for your data

Data controller: {{ site.developer_en }}, Republic of Uzbekistan.
For any question about your data, write to [{{ site.email }}](mailto:{{ site.email }}).

## 2. What data we process

**Data you enter:**

- answers on first launch: language, goal (track the cycle or get pregnant), usual period and cycle length, start date of the last period;
- calendar marks: period days;
- diary: flow, symptoms, mood and short notes;
- app settings (for example, whether to show cycle days and fertile days).

Cycle, symptom and mood data are health data. We treat them as especially sensitive.

**Account data:**

- on first launch the app creates an anonymous Firebase account: a random identifier that cannot identify you;
- if you sign in with Google, we receive your name, email address and Google account identifier. We never see your Google password.

**Technical data:**

- crash reports (Firebase Crashlytics): device model, system and app version, technical description of the error;
- usage statistics (Google Analytics for Firebase): which screens are opened and which actions are taken, such as "diary entry saved", plus language, approximate country and an app installation identifier;
- push notifications on Android (OneSignal): the device address used to deliver notifications (push token), device model, system and app version, language, time zone, country, IP address, whether notifications are allowed, and when and how long you use the app. If you are signed in, also the random identifier of your account, without your name or email.

Your goal, cycle dates and length, period marks, symptoms, moods and note texts are **never** included in statistics or crash reports. For a diary entry we send only the fact that it was saved, the number of symptoms and moods marked, and whether there is a note.

Your goal, cycle dates and length, symptoms, moods and notes are **never** sent to OneSignal. Period and fertile-day reminders are created by your phone itself, without OneSignal.

**App versions before 1.1** also sent your goal to OneSignal, and sent to statistics the number of days since your last period at the time of first launch. From version 1.1 we no longer do this, and the goal already sent to OneSignal is deleted when you open the updated app.

**App versions before 1.2** sent to statistics your goal, your usual period and cycle length, and the fact that a period was marked, without dates. From version 1.2 we no longer do this. Data sent earlier is kept in statistics for up to 14 months.

**Advertising.** The Android and iPhone apps may show ads from Google AdMob. When an ad is shown, Google receives your IP address (which can indicate your approximate location), your phone's model and technical data, the advertising identifier (Android only), the app installation identifier (the same one used in statistics), and information about ad views and taps. Google can see that the ad was opened in the Nozik app. We have turned off personalized ads for everyone. We do not share your goal, cycle dates and length, period marks, symptoms, moods or notes with ad networks.

**Installs from Meta ads.** If you installed the Android app from an ad on Facebook or Instagram, we tell Meta about the install once, during the first launches, to learn which ads work. Meta receives the advertising identifier, a random install identifier, your IP address, your phone's model and settings (system version, language, time zone, screen size), your carrier's name, the app version and the ad's label. Meta learns that you installed Nozik. We do not allow this data to be used to show you ads. We do not share your goal, cycle dates and length, period marks, symptoms, moods or notes with Meta. If you did not install the app from a Meta ad, Meta receives nothing from us.

## 3. Why we use data

- to show the calendar, the forecast of periods, ovulation and fertile days, statistics and the report for your doctor;
- to back up your history in the cloud and restore it on a new phone if you are signed in;
- to find and fix bugs;
- to understand which features are useful and improve the app;
- to send push notifications about the app in your language, if you allow them;
- to show ads in the free version;
- to learn which ads lead to installs.

We process health data based on your consent, which you give when you start using the app. You can withdraw consent at any time by deleting your data (section 7).

## 4. Where data is stored

All data is stored on your phone first. The app works without the internet.

So that your history is not lost, cycle marks, diary entries and first-launch answers are copied to Google Cloud Firestore. The servers are in Frankfurt (Germany, European Union). Crash reports and statistics are processed on Google servers that may be located in other countries. OneSignal stores push notification data in Europe and also processes it in the United States and other countries. By using the app, you agree to this cross-border transfer.

Data is sent over an encrypted connection. Only your account can access your records in the cloud: the database security rules enforce this.

On Android, app data is not included in Google backups and is not copied when you transfer data from an old phone (from version 1.1). To see your history on a new phone, sign in to your account. On iPhone, app data may be included in your iCloud or computer backup if you have turned it on.

## 5. Who we share data with

We do not sell or rent your data. We share it only with:

- Google LLC and its affiliates, which run Firebase (authentication, database, Crashlytics, Analytics) and AdMob. Google processes data on our behalf and under its own rules: [policies.google.com/privacy](https://policies.google.com/privacy);
- OneSignal, Inc. (USA), which delivers push notifications on Android. Section 2 lists what it receives. OneSignal's rules: [onesignal.com/privacy_policy](https://onesignal.com/privacy_policy);
- Meta Platforms, Inc. (USA), if you installed the app from an ad on Facebook or Instagram. Section 2 lists what it receives. Meta's rules: [facebook.com/privacy/policy](https://www.facebook.com/privacy/policy);
- public authorities, when the law expressly requires it.

The PDF report for your doctor is created on your phone. Only the people you send it to will receive it.

## 6. How long we keep data

- cycle and diary data are kept until you delete them or your account;
- crash reports are kept for up to 90 days;
- usage statistics are kept for up to 14 months;
- push notification data is kept in OneSignal while it is needed to deliver notifications. When you sign out or delete your account, your phone is unlinked from the account identifier, and we delete the remaining record on request;
- if you delete the app without signing in with Google, the data on your phone is deleted with it. We delete the cloud copy linked to the anonymous account on request.

## 7. Your rights and data deletion

You can:

- view and correct your data in the app;
- export your history as a PDF report;
- reset or delete the advertising identifier in your phone settings;
- turn off Nozik notifications in your phone settings;
- delete your account and all cloud data.

To delete your account, choose account deletion in the app's "Profile" section or write to [{{ site.email }}](mailto:{{ site.email }}). Write from the address linked to your account, or say that you used the app without signing in. We will delete the data within 30 days and confirm it.

How to delete your account in the app or by email: [Delete your account]({{ site.baseurl }}/en/delete-account.html).

## 8. Children

The app is intended for users aged 16 and over. If you are under 16, use the app only with your parents' consent. If you learn that a child has given us data without such consent, write to us and we will delete it.

## 9. Medical disclaimer

Nozik is not a medical device and does not diagnose. Forecasts are approximate and are not suitable for contraception. See the [Terms of Use]({{ site.baseurl }}/en/terms.html).

## 10. Changes to this policy

We may update this policy. The new version is published on this page with a new date. We will tell you about significant changes in the app.

## 11. Contact

{{ site.developer_en }}<br>
Email: [{{ site.email }}](mailto:{{ site.email }})
