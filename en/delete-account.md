---
layout: default
lang: en
doc: delete-account
title: Delete your Nozik account and data
permalink: /en/delete-account.html
---

# Delete your Nozik account and data

<p class="date">Nozik, developer {{ site.developer_en }}. Updated {{ site.privacy_date_en }}</p>

You can delete your Nozik account and all your data at any time: right in the app, or by sending us an email. Deletion is permanent and can't be undone.

## Delete in the app

1. Open Nozik and go to the **Profile** tab.
2. In the **Account** section, tap **Delete account**. If you use the app without signing in, the item is called **Delete my data**.
3. Read what will be deleted and tap **Delete permanently**.
4. If you signed in a long time ago, the app will ask you to confirm it's you: sign in with Google again or enter your password. The account is deleted right after that.

When deletion is complete, the app starts over from the first screen.

## Request deletion by email

If you no longer have the app or can't open it, write to [{{ site.email }}](mailto:{{ site.email }}?subject=Delete%20my%20Nozik%20account) with the subject "Delete my account".

- Write from the email address linked to your account (for example, your Google account).
- If you used the app without signing in, say so: we will ask for details that help us find your data.

We will delete the data within 30 days and confirm it by email.

## What is deleted

- your account (Google or email sign-in);
- cycle history: period days and settings for period and cycle length;
- the wellbeing diary: flow, symptoms, mood and notes;
- the missed fasting days counter, if you turned it on;
- first-launch answers: language, goal and cycle details;
- app settings and reminders;
- all of the above both on your phone and in the cloud (Google Cloud Firestore).

## What may be kept and for how long

- Crash reports (Firebase Crashlytics) contain no health data and are deleted automatically within 90 days.
- Usage statistics (Firebase Analytics) contain no cycle dates, symptoms, moods or notes and are deleted automatically within 14 months. They may still include your goal and usual period and cycle length from the first-launch answers, without your name or email.
- The push notification record (OneSignal, Android only) contains no cycle data. After you delete your account, your phone is unlinked from it. To have the record itself deleted, write to [{{ site.email }}](mailto:{{ site.email }}).
- PDF reports you have already shared stay with the people you sent them to: we have no access to them.

More details are in the [Privacy Policy]({{ site.baseurl }}/en/privacy.html).
