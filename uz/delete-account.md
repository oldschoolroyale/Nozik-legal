---
layout: default
lang: uz
doc: delete-account
title: Nozik akkaunti va maʼlumotlarini oʻchirish
permalink: /uz/delete-account.html
---

# Nozik akkaunti va maʼlumotlarini oʻchirish

<p class="date">Nozik, dasturchi {{ site.developer_uz }}. Yangilangan sana: {{ site.privacy_date_uz }}</p>

Nozik akkauntingizni va barcha maʼlumotlaringizni istalgan vaqtda oʻchirishingiz mumkin: ilovaning oʻzida yoki bizga xat yozib. Oʻchirish butunlay amalga oshiriladi, maʼlumotlarni qayta tiklab boʻlmaydi.

## Ilovada oʻchirish

1. Nozik ilovasini oching va **Profil** boʻlimiga oʻting.
2. **Hisob** boʻlimida **Hisobni oʻchirish** tugmasini bosing. Agar ilovadan akkauntga kirmasdan foydalansangiz, bu band **Maʼlumotlarimni oʻchirish** deb ataladi.
3. Nimalar oʻchirilishini oʻqing va **Butunlay oʻchirish** tugmasini bosing.
4. Agar akkauntga ancha oldin kirgan boʻlsangiz, ilova bu siz ekanligingizni tasdiqlashni soʻraydi: Google orqali yana bir bor kiring yoki parolni kiriting. Shundan soʻng akkaunt darhol oʻchiriladi.

Oʻchirish tugagach, ilova birinchi ekrandan boshlanadi.

## Elektron pochta orqali soʻrov

Agar ilova endi telefoningizda boʻlmasa yoki ochilmasa, [{{ site.email }}](mailto:{{ site.email }}?subject=Nozik%20akkauntini%20o%CA%BBchirish) manziliga «Akkauntni oʻchirish» mavzusi bilan yozing.

- Akkaunt bogʻlangan manzildan yozing (masalan, Google akkauntingiz manzilidan).
- Agar ilovadan akkauntsiz foydalangan boʻlsangiz, buni koʻrsating: maʼlumotlaringizni topishga yordam beradigan maʼlumotlarni soʻraymiz.

Maʼlumotlarni 30 kun ichida oʻchiramiz va bu haqda xat orqali xabar beramiz.

## Nimalar oʻchiriladi

- akkaunt (Google yoki elektron pochta orqali kirish);
- sikl tarixi: hayz kunlari, hayz va sikl davomiyligi sozlamalari;
- kayfiyat kundaligi: ajralmalar, alomatlar, kayfiyat va qaydlar;
- qoldirilgan roʻza kunlari hisobi, agar uni yoqqan boʻlsangiz;
- birinchi ishga tushirishdagi javoblar: til, maqsad va sikl haqidagi maʼlumotlar;
- ilova sozlamalari va eslatmalar;
- yuqoridagilarning barchasi telefonda ham, bulutda ham (Google Cloud Firestore).

## Nimalar va qancha muddat saqlanishi mumkin

- Nosozlik hisobotlari (Firebase Crashlytics) salomatlik maʼlumotlarini oʻz ichiga olmaydi va 90 kun ichida avtomatik oʻchiriladi.
- Foydalanish statistikasi (Firebase Analytics) sikl sanalari, simptomlar, kayfiyat va qaydlarni oʻz ichiga olmaydi va 14 oy ichida avtomatik oʻchiriladi. Unda birinchi ishga tushirishdagi javoblardan maqsad hamda odatiy hayz va sikl davomiyligi qolishi mumkin, ism va pochtasiz.
- Push-bildirishnomalar uchun yozuv (OneSignal, faqat Android) sikl haqidagi maʼlumotlarni oʻz ichiga olmaydi. Akkaunt oʻchirilgach, telefon undan uziladi. Yozuvning oʻzini ham oʻchirishimiz uchun [{{ site.email }}](mailto:{{ site.email }}) manziliga yozing.
- Siz allaqachon yuborgan PDF hisobotlar ularni olgan odamlarda qoladi: bizda ularga kirish imkoni yoʻq.

Batafsil maʼlumot [Maxfiylik siyosatida]({{ site.baseurl }}/uz/privacy.html).
