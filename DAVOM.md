# Mebeluz 3D - ish holati

- Manba: claude.ai artifact 'Mebeluz 3D konstruktor' (2026-12-13 versiyasi). 2026-12-17 dan beri asosiy nusxa shu papkada.
- Butun ilova bitta faylda: index.html (three.js ichida).
- Repo: yodgorovazamat24-stack/mebeluz-3d, GitHub Pages, main branch.
- Yangilash: index.html ni o'zgartirib, commit va push qilinsa, sayt o'zi yangilanadi.

## Qilindi (2026-12-17)
- "Tayyor to'plamlar" bo'limi: @qoqon_mebellari dagi 11 ta yotoqxona to'plami, penal komod, ugolok.
- Narxlar Instagram postlaridan olingan va postlarning o'zida tekshirilgan. Narxi yozilmaganlari "Narxini so'rang".
- To'plam o'zgartirilsa, narx homashyo hisobiga nisbatan mutanosib o'zgaradi va "taxminiy" deb yoziladi. Rang narxga ta'sir qilmaydi.
- Mobil ko'rinishda "Ustidan" tugmasi va kattalashtirilgan 3D tuzatildi.

## Mijoz ko'rinishi (2026-12-17, foydalanuvchi so'rovi)
- Mijozga NARX KO'RSATILMAYDI. Bo'limlar: Mebel, Xonam, Narxini so'rash. O'lchamlar sm da.
- "Rasm": 3D rasm + o'lchamlar + aloqa (narxsiz) JPG. Mijoz uni Direktga yuborib narx so'raydi.
- "Xonam": xona eni/uzunligi/balandligi (localStorage mebeluz.xona), sig'ish tekshiruvi: xonaChiz, sigim, joylashuv, toplamSig.
- Narx, detallar, raskroy, hisob, sozlamalar faqat ?usta bilan ochiladi.

- Xonam bo'limida mebel o'lchamlari ham yoziladi (olchovlar) va eng katta sig'adigan o'lcham hisoblanadi (engKatta).

## Narxni yangilash
- To'plam narxi: index.html ichida SETS, narx: qiymati (sana: ni ham yangilang).
- Homashyo: DEF_SET ichida pr. O'zgartirilsa, localStorage kaliti mebeluz.v2.set ni v3 qiling.
- To'plamning homashyo hisobini ko'rish: sayt manzili oxiriga ?usta qo'shiladi. Bu parol emas, faqat yashirish.

## Homashyo narxlari manbasi (2026-12-17)
- LDSP 350 000: OLX e'lonlari 330-350 ming (1830x2750). kslux.uz da 2070x2800 list 564-846 ming.
- LMDF fasad 520 000: kslux.uz da 16 mm 2070x2800 list 594 610, maydon bo'yicha qayta hisoblangan.
- HDF 141 000: kslux.uz 140 990. Petlya, napravlyayushchiy, ruchka, matras, pufik: OLX e'lonlari.
- TASDIQLANMAGAN: kromka 0,4 va 2 mm, stoleshnitsa, kesish, kromkalash, kupe, oyna, LED, oyoqcha, ish haqi. Ustadan so'rab kiritish kerak.
- Aniq o'lcham faqat 9 mln va 9,5 mln to'plamlarda bor, qolganlarida taxminiy.