# Hadith

* [Create a hadith](#create-a-hadith)
* [Update a hadith](#update-a-hadith)
* [Get all hadiths](#get-all-hadiths)
* [Get a hadith](#get-a-hadith)
* [Delete a hadith](#Delete-a-hadith)

# Create a Hadith
[HTTP REQUEST](#http-request) | [REQUIRED ARGUMENTS](#required-arguments) | [RESPONSE PARAMETERS](#response-parameter-json) 
## HTTP REQUEST
`POST api/v1/hadith`

## REQUIRED ARGUMENTS

| Parameters                       | Rules      | Description            
| -------------------------------- |------------|-------------
| title `string`  | 120 strings   | The title of the hadith and the slug will be created by this title 
| narrators `array of narrators id`  |  |       
| text_arab `text` | | The hadith in arab            
| text_malay `text` | | The translation of the hadith in malay            
| description `text` | | Explanation of the hadiths            
| references `array of references id` |  | The resources of the huffaz referred            
| hadith_progress_statuses_id `number` | number | Progress of the hadith insertion into the db by huffaz (draft/diterbitkan/disemakan/dibuang)      
| users_id `number` | number | The huffaz ID _Currently the authorization is still in development, use id 1 as default_       
| hadith_statuses_id `number` | number | The hadith status id (draft/sahih/palsu/hasan/dhaif/maudhu/tidak sahih)      
| tags `array of tags id`| array of number | THe tags id       

## EXAMPLE OF POST REQUEST
`POST /api/v1/hadith HTTP/1.1` 
`Host: semakhadis-api.test` 
`Content-Type: application/json`

```json
{
	"title":"Hadith bekenaan percubaan",
	"narrators":[10],
	"text_arab":"عن أمِيْرِ المُؤْمِنِيْنَ أبِيْ حَفْصٍ عُمَرَ بْنِ الخَطَّاب رَضِيَ االلهُ عَنْهُ قَالَ: سَمِعْتُ رَسُولَ االلهِ\nصلى االله عليه وسلم یَقُولُ: (( إِنَّمَا الأَعْمَالُ بِالنِّيَّاتِ وَإِنَّمَا لِكُلِّ امْرِئٍ مَا نَوَى فَمَنْ آَانَتْ\nهـِجْرَتُهُ إِلىَ االلهِ وَرَسُولِهِ فَهِجْرَتُهُ إلى االلهِ ورَسُولِهِ وَمَنْ آَانَتْ هِجْرَتُهُ لِدُنْيَا یُصِيْبُهَا أَوِ امْرَأَةٍ\nیَنْكِحُهَا فَهِجْرَتُهُ إِلَى مَا هَاجَرَ إِلَيْهِ)) . رواه إماما الحدثين أبو عبد االله محمد بن إسماعيل بن\nإبراهيم بن المغيرة بن بردزیة البخاري، وأبو الحسين مسلم بن الحجاج بن مسلم القشيري\nالنيسابوري في صحيحيهما اللذین من أصح الكتب المصنفة.&nbsp;",
	"text_malay":"Daripada Amirul Mukminin Abu Hafsin 'Umar ibn al-Katthab r.a. beliau berkata: Aku mendengar Rasulullah SAW bersabda:&nbsp;<div><br></div><blockquote>Bahawa sesungguhnya setiap amalan itu bergantung kepada niat, dan bahawa sesungguhnya bagi setiap orang apa yang dia niatkan. Barangsiapa yang hijrahnya menuju kepada Allah dan RasulNya, maka hijrahnya kepada Allah dan RasulNya. Barangsiapa yang hijrahnya kerana dunia yang dia mahu mencari habuannya, atau kerana seorang perempuan yang dia mahu kahwininya, maka hijrahnya ke arah perkara yang ditujuinya itu.&nbsp;</blockquote><div><br></div><div>Hadis ini diriwayat oleh dua orang Imam Ahli Hadis; Abu Abdullah Muhammad ibn Ismail ibn Ibrahim ibn al-Mughirah ibn Barzirbah al-Bukhari dan Abu al-Husain Muslim ibn al-Hajjaj ibn Muslim al-Qusyairie al-Naisaburi dalam kitab sahih mereka berdua yang merupakan antara kitab yang paling sahih&nbsp;<span style=\"font-size: 10.5px; line-height: 0; position: relative; vertical-align: baseline; bottom: -0.25em;\">(Al-Imam al-Bukhari meriwayatkannya pada bahagian awal kitab sahihnya, juga dalam Kitab Iman dan beberapa tempat lain dalam kitab sahihnya. Al-Imam Muslim meriwayatkannya dalam Kitab al-Imarah Bab : الأعمال إنما (بالنيةLقوله باب (hadis nombor 1908)</span>.&nbsp;</div><div><br></div><div>Hadis ini adalah salah satu hadis utama dalam lslam.&nbsp;</div><div><br></div><div><b>Pokok perbincangan hadis&nbsp;</b>:&nbsp;</div><div><ol><li>Sebab keluar Hadis ini - kisah Hijrah Ummu Qais&nbsp;<br></li><li>Kenapa niat penting :&nbsp;</li><ul><li>untuk bezakan ibadat dengan adat.&nbsp;</li><li>untuk tentukan qasad amal - adakah untuk Allah atau lainnya.&nbsp;</li></ul><li>Hukum melafazkan niat(jahr) - bid’ah mungkarah :&nbsp;</li><ul><li>tidak thabit dalam quran dan sunnah - (asal ibadah haram kecuali berdalil) - fuqaha’ Syafie : sunnat. haram sekiranya dengan jahr niat boleh mengganggu orang lain (solat).&nbsp;<br></li></ul><li>Kesan niat baik pada perkara yang harus :&nbsp;</li><ul><li>dikira sebagai qurbah (hampir dengan Allah), dan diberi pahala baginya. makan minum - niat nak buat ketaatan/ memberi nafkah - (hak anak/isteri) jima’@ bergaul dgn isteri - dikira ibadah (memberi hak).&nbsp;<br></li></ul><li>Beberapa Langkah Perkara Harus bertukar menjadi Qurbah:&nbsp;</li><ul><li>Tidak boleh jadikan gambaran luaran perkara harus sebagai qurbah. Cth- berdiri di bawah panas matahari …..(hadis nazar seorang lelaki) Perkara yang mubah sebagai wasilah kepada ibadah. Mengambil ia sebagai tasyri’ ilahi - yakin bahawa ianya harus/ tidak melampau/ menepati syariat. Menganggap ianya sebagai juz’ie - tak boleh berpanjangan sehingga membinasakan diri - sprt - tak makan - berdosa.&nbsp;</li></ul></ol><span style=\"background-color: transparent;\"><b>Antara pengajaran hadis:</b>&nbsp;</span></div><div><span style=\"background-color: transparent;\">Niat adalah teras segala amalan. Amalan baik mesti disertakan niat yang baik. Amalan yang buruk atau amalan yang baik tetapi dijalankan tidak mengikut aturan syara', tidak membawa apa-apa faedah walaupun dilakukan dengan niat yang baik. Demikian juga amalan baik jika diniatkan bukan kerana Allah, seumpama kerana riya', menunjuk-nunjuk atau kerana suatu tujuan duniawi, maka ia tidak memberikan apa-apa faedah.&nbsp;</span></div><div><span style=\"background-color: transparent;\">Ulama ada berkata: Boleh jadi suatu amalan kecil menjadi besar kerana niat dan suatu amalan yang besar menjadi kecil kerana niat. Sesuatu amalan dibalas berdasarkan niat pelakunya.&nbsp;</span></div><div><span style=\"background-color: transparent;\">Hijrah adalah suatu peristiwa besar dalam lslam di mana umat lslam diperintahkan berhijrah. Sesiapa yang berhijrah kerana Allah dan RasulNya, dia akan dikurniakan pahala besar, sebaliknya jika kerana dunia atau perempuan, maka dia hanya mendapat apa yang diniatkannya.&nbsp;</span></div><div><span style=\"background-color: transparent;\">Walaupun hijrah sudah tiada lagi, namun hijrah dengan makna meninggalkan maksiat kepada melakukan taat, ia juga dianggap hijrah yang akan dikurniakan pahala.</span></div>",
	"description":"komen sini bhai",
	"references":[1,2,3],
	"hadith_progress_statuses_id":2,
	"users_id":3,
	"hadith_statuses_id":3, 
	"tags":[1,5]
}
```
## RESPONSE PARAMETER `json`

| Parameters            |  Description            
| --------------------- |---------------------
| title |  The title of the hadith and the slug will be created by this title
| slug | The slug created by referred to the hadith title
| text_arab | The hadith in arab            
| text_malay | The translation of the hadith in malay            
| description | Explanation of the hadiths            
| hadith_statuses_id | The hadith status id           
| hadith_status | The relation table of hadith status with `id`, `status`, `slug`
| hadith_progress_statuses_id | The hadith progress status id           
| hadith_progress_status | The relation table of hadith status with `id`, `status`, `slug`       
| narrators  | array of narrators `[]` with `id`, `name`, `slug`, `full_name`, `info`
| references | Array of references `[]` with `id`, `title`, `slug`, `description`, `author`
| created_by | The huffaz (user) ID _Currently the authorization is still in development, the output will the user with id 1_       
| tags | The array of tags with `id`, `tag`, `slug`       

## EXAMPLE OF RESPONSE PARAMTER
``` json
{
    "data": {
        "title": "Hadith bekenaan percubaan",
        "text_malay": "Daripada Amirul Mukminin Abu Hafsin 'Umar ibn al-Katthab r.a. beliau berkata: Aku mendengar Rasulullah SAW bersabda:&nbsp;<div><br></div><blockquote>Bahawa sesungguhnya setiap amalan itu bergantung kepada niat, dan bahawa sesungguhnya bagi setiap orang apa yang dia niatkan. Barangsiapa yang hijrahnya menuju kepada Allah dan RasulNya, maka hijrahnya kepada Allah dan RasulNya. Barangsiapa yang hijrahnya kerana dunia yang dia mahu mencari habuannya, atau kerana seorang perempuan yang dia mahu kahwininya, maka hijrahnya ke arah perkara yang ditujuinya itu.&nbsp;</blockquote><div><br></div><div>Hadis ini diriwayat oleh dua orang Imam Ahli Hadis; Abu Abdullah Muhammad ibn Ismail ibn Ibrahim ibn al-Mughirah ibn Barzirbah al-Bukhari dan Abu al-Husain Muslim ibn al-Hajjaj ibn Muslim al-Qusyairie al-Naisaburi dalam kitab sahih mereka berdua yang merupakan antara kitab yang paling sahih&nbsp;<span style=\"font-size: 10.5px; line-height: 0; position: relative; vertical-align: baseline; bottom: -0.25em;\">(Al-Imam al-Bukhari meriwayatkannya pada bahagian awal kitab sahihnya, juga dalam Kitab Iman dan beberapa tempat lain dalam kitab sahihnya. Al-Imam Muslim meriwayatkannya dalam Kitab al-Imarah Bab : الأعمال إنما (بالنيةLقوله باب (hadis nombor 1908)</span>.&nbsp;</div><div><br></div><div>Hadis ini adalah salah satu hadis utama dalam lslam.&nbsp;</div><div><br></div><div><b>Pokok perbincangan hadis&nbsp;</b>:&nbsp;</div><div><ol><li>Sebab keluar Hadis ini - kisah Hijrah Ummu Qais&nbsp;<br></li><li>Kenapa niat penting :&nbsp;</li><ul><li>untuk bezakan ibadat dengan adat.&nbsp;</li><li>untuk tentukan qasad amal - adakah untuk Allah atau lainnya.&nbsp;</li></ul><li>Hukum melafazkan niat(jahr) - bid’ah mungkarah :&nbsp;</li><ul><li>tidak thabit dalam quran dan sunnah - (asal ibadah haram kecuali berdalil) - fuqaha’ Syafie : sunnat. haram sekiranya dengan jahr niat boleh mengganggu orang lain (solat).&nbsp;<br></li></ul><li>Kesan niat baik pada perkara yang harus :&nbsp;</li><ul><li>dikira sebagai qurbah (hampir dengan Allah), dan diberi pahala baginya. makan minum - niat nak buat ketaatan/ memberi nafkah - (hak anak/isteri) jima’@ bergaul dgn isteri - dikira ibadah (memberi hak).&nbsp;<br></li></ul><li>Beberapa Langkah Perkara Harus bertukar menjadi Qurbah:&nbsp;</li><ul><li>Tidak boleh jadikan gambaran luaran perkara harus sebagai qurbah. Cth- berdiri di bawah panas matahari …..(hadis nazar seorang lelaki) Perkara yang mubah sebagai wasilah kepada ibadah. Mengambil ia sebagai tasyri’ ilahi - yakin bahawa ianya harus/ tidak melampau/ menepati syariat. Menganggap ianya sebagai juz’ie - tak boleh berpanjangan sehingga membinasakan diri - sprt - tak makan - berdosa.&nbsp;</li></ul></ol><span style=\"background-color: transparent;\"><b>Antara pengajaran hadis:</b>&nbsp;</span></div><div><span style=\"background-color: transparent;\">Niat adalah teras segala amalan. Amalan baik mesti disertakan niat yang baik. Amalan yang buruk atau amalan yang baik tetapi dijalankan tidak mengikut aturan syara', tidak membawa apa-apa faedah walaupun dilakukan dengan niat yang baik. Demikian juga amalan baik jika diniatkan bukan kerana Allah, seumpama kerana riya', menunjuk-nunjuk atau kerana suatu tujuan duniawi, maka ia tidak memberikan apa-apa faedah.&nbsp;</span></div><div><span style=\"background-color: transparent;\">Ulama ada berkata: Boleh jadi suatu amalan kecil menjadi besar kerana niat dan suatu amalan yang besar menjadi kecil kerana niat. Sesuatu amalan dibalas berdasarkan niat pelakunya.&nbsp;</span></div><div><span style=\"background-color: transparent;\">Hijrah adalah suatu peristiwa besar dalam lslam di mana umat lslam diperintahkan berhijrah. Sesiapa yang berhijrah kerana Allah dan RasulNya, dia akan dikurniakan pahala besar, sebaliknya jika kerana dunia atau perempuan, maka dia hanya mendapat apa yang diniatkannya.&nbsp;</span></div><div><span style=\"background-color: transparent;\">Walaupun hijrah sudah tiada lagi, namun hijrah dengan makna meninggalkan maksiat kepada melakukan taat, ia juga dianggap hijrah yang akan dikurniakan pahala.</span></div>",
        "text_arab": "عن أمِيْرِ المُؤْمِنِيْنَ أبِيْ حَفْصٍ عُمَرَ بْنِ الخَطَّاب رَضِيَ االلهُ عَنْهُ قَالَ: سَمِعْتُ رَسُولَ االلهِ\nصلى االله عليه وسلم یَقُولُ: (( إِنَّمَا الأَعْمَالُ بِالنِّيَّاتِ وَإِنَّمَا لِكُلِّ امْرِئٍ مَا نَوَى فَمَنْ آَانَتْ\nهـِجْرَتُهُ إِلىَ االلهِ وَرَسُولِهِ فَهِجْرَتُهُ إلى االلهِ ورَسُولِهِ وَمَنْ آَانَتْ هِجْرَتُهُ لِدُنْيَا یُصِيْبُهَا أَوِ امْرَأَةٍ\nیَنْكِحُهَا فَهِجْرَتُهُ إِلَى مَا هَاجَرَ إِلَيْهِ)) . رواه إماما الحدثين أبو عبد االله محمد بن إسماعيل بن\nإبراهيم بن المغيرة بن بردزیة البخاري، وأبو الحسين مسلم بن الحجاج بن مسلم القشيري\nالنيسابوري في صحيحيهما اللذین من أصح الكتب المصنفة.&nbsp;",
        "description": "komen sini bhai",
        "hadith_statuses_id": 3,
        "hadith_progress_statuses_id": 2,
        "created_by": {
            "id": 3,
            "name": "kamarol",
            "email": "kamarol@gmail.com",
            "fullname": "muhammad kamarol",
            "roles_id": 1002,
            "created_at": "2018-04-25 17:15:46",
            "updated_at": "2018-04-25 19:06:37"
        },
        "slug": "hadith-bekenaan-percubaan",
        "updated_at": "2018-06-13 04:49:38",
        "created_at": "2018-06-13 04:49:38",
        "id": 5,
        "tags": [
            {
                "id": 1,
                "tag": "kahwin",
                "slug": "kahwin",
                "pivot": {
                    "hadiths_id": 5,
                    "tags_id": 1,
                    "created_at": "2018-06-13 04:49:38",
                    "updated_at": "2018-06-13 04:49:38"
                }
            }
        ],
        "narrators": [
            {
                "id": 10,
                "name": "Abu Hurairah 1",
                "slug": "abu-hurairah-1",
                "full_name": "Abdulrahman bin Shakhr ad-Dausi",
                "info": "Nama lengkapnya lengkap Abdulrahman bin Shakhr ad-Dausi. Rasullulah saw memberikan gelaran \"Abu Hurairah\" sebab Abdurrahman seringkali membawa kucing kesana kemari. Ia juga meriwayatkan hadis tentang seorang wanita yang masuk neraka gara-gara kucing. Abu Hurairah hidup bersama-sama Rasullulah saw di Madinah. Meskipun demikian, Abu Hurairah menimba ilmu sebanyak-banyaknya dari Nabi. Suatu hari, Nabi mendoakan agar Abu Hurairah memiliki hafalan yang kuat. Menurut Abu Hurairah, semenjak itu dia tidak pernah lupa sesuatupun apa yang didengarkan daripada Nabi Saw. Layaknya Ahlu as-Shuffah (para sahabat mimbar masjid) sehari-harinya Abu Hurairah terkenal dengan sifat zuhud dan ahli ibadah. Abu Hurairah lebih untuk memilih menuntut ilmu dan mengikat perut. Abu Hurairah wafat di Kota Madinah pada akhir pemerintahan Muawiyah.",
                "pivot": {
                    "hadiths_id": 5,
                    "narrators_id": 10,
                    "created_at": "2018-06-13 04:49:38",
                    "updated_at": "2018-06-13 04:49:38"
                }
            }
        ],
        "hadith_status": {
            "id": 3,
            "status": "palsu",
            "slug": "palsu"
        },
        "hadith_progress_status": {
            "id": 2,
            "status": "diterbitkan",
            "slug": "diterbitkan"
        }
    }
}
```

Back to top  [⬆](#hadith)

---

# Update a Hadith
[HTTP REQUEST](#http-request-1) | [REQUIRED ARGUMENTS](#required-arguments-1) | [RESPONSE PARAMETERS](#response-parameter-json-1) 


## HTTP REQUEST
`PUT api/v1/hadith/{hadith_id}`

## REQUIRED ARGUMENTS

| Parameters                       | Rules      | Description            
| -------------------------------- |------------|-------------
| title `string`  | 120 strings   | The title of the hadith and the slug will be created by this title 
| narrators `array of narrators id`  |  |       
| text_arab `text` | | The hadith in arab            
| text_malay `text` | | The translation of the hadith in malay            
| description `text` | | Explanation of the hadiths            
| references `array of references id` |  | The resources of the huffaz referred            
| hadith_progress_statuses_id `number` | number | Progress of the hadith insertion into the db by huffaz (draft/diterbitkan/disemakan/dibuang)      
| users_id `number` | number | The huffaz ID _Currently the authorization is still in development, use id 1 as default_       
| hadith_statuses_id `number` | number | The hadith status id (draft/sahih/palsu/hasan/dhaif/maudhu/tidak sahih)      
| tags `array of tags id`| array of number | THe tags id       

## EXAMPLE OF POST REQUEST
`POST /api/v1/hadith HTTP/1.1` 
`Host: semakhadis-api.test` 
`Content-Type: application/json`

```json
{
	"title":"Hadith bekenaan percubaan",
	"narrators":[10],
	"text_arab":"عن أمِيْرِ المُؤْمِنِيْنَ أبِيْ حَفْصٍ عُمَرَ بْنِ الخَطَّاب رَضِيَ االلهُ عَنْهُ قَالَ: سَمِعْتُ رَسُولَ االلهِ\nصلى االله عليه وسلم یَقُولُ: (( إِنَّمَا الأَعْمَالُ بِالنِّيَّاتِ وَإِنَّمَا لِكُلِّ امْرِئٍ مَا نَوَى فَمَنْ آَانَتْ\nهـِجْرَتُهُ إِلىَ االلهِ وَرَسُولِهِ فَهِجْرَتُهُ إلى االلهِ ورَسُولِهِ وَمَنْ آَانَتْ هِجْرَتُهُ لِدُنْيَا یُصِيْبُهَا أَوِ امْرَأَةٍ\nیَنْكِحُهَا فَهِجْرَتُهُ إِلَى مَا هَاجَرَ إِلَيْهِ)) . رواه إماما الحدثين أبو عبد االله محمد بن إسماعيل بن\nإبراهيم بن المغيرة بن بردزیة البخاري، وأبو الحسين مسلم بن الحجاج بن مسلم القشيري\nالنيسابوري في صحيحيهما اللذین من أصح الكتب المصنفة.&nbsp;",
	"text_malay":"Daripada Amirul Mukminin Abu Hafsin 'Umar ibn al-Katthab r.a. beliau berkata: Aku mendengar Rasulullah SAW bersabda:&nbsp;<div><br></div><blockquote>Bahawa sesungguhnya setiap amalan itu bergantung kepada niat, dan bahawa sesungguhnya bagi setiap orang apa yang dia niatkan. Barangsiapa yang hijrahnya menuju kepada Allah dan RasulNya, maka hijrahnya kepada Allah dan RasulNya. Barangsiapa yang hijrahnya kerana dunia yang dia mahu mencari habuannya, atau kerana seorang perempuan yang dia mahu kahwininya, maka hijrahnya ke arah perkara yang ditujuinya itu.&nbsp;</blockquote><div><br></div><div>Hadis ini diriwayat oleh dua orang Imam Ahli Hadis; Abu Abdullah Muhammad ibn Ismail ibn Ibrahim ibn al-Mughirah ibn Barzirbah al-Bukhari dan Abu al-Husain Muslim ibn al-Hajjaj ibn Muslim al-Qusyairie al-Naisaburi dalam kitab sahih mereka berdua yang merupakan antara kitab yang paling sahih&nbsp;<span style=\"font-size: 10.5px; line-height: 0; position: relative; vertical-align: baseline; bottom: -0.25em;\">(Al-Imam al-Bukhari meriwayatkannya pada bahagian awal kitab sahihnya, juga dalam Kitab Iman dan beberapa tempat lain dalam kitab sahihnya. Al-Imam Muslim meriwayatkannya dalam Kitab al-Imarah Bab : الأعمال إنما (بالنيةLقوله باب (hadis nombor 1908)</span>.&nbsp;</div><div><br></div><div>Hadis ini adalah salah satu hadis utama dalam lslam.&nbsp;</div><div><br></div><div><b>Pokok perbincangan hadis&nbsp;</b>:&nbsp;</div><div><ol><li>Sebab keluar Hadis ini - kisah Hijrah Ummu Qais&nbsp;<br></li><li>Kenapa niat penting :&nbsp;</li><ul><li>untuk bezakan ibadat dengan adat.&nbsp;</li><li>untuk tentukan qasad amal - adakah untuk Allah atau lainnya.&nbsp;</li></ul><li>Hukum melafazkan niat(jahr) - bid’ah mungkarah :&nbsp;</li><ul><li>tidak thabit dalam quran dan sunnah - (asal ibadah haram kecuali berdalil) - fuqaha’ Syafie : sunnat. haram sekiranya dengan jahr niat boleh mengganggu orang lain (solat).&nbsp;<br></li></ul><li>Kesan niat baik pada perkara yang harus :&nbsp;</li><ul><li>dikira sebagai qurbah (hampir dengan Allah), dan diberi pahala baginya. makan minum - niat nak buat ketaatan/ memberi nafkah - (hak anak/isteri) jima’@ bergaul dgn isteri - dikira ibadah (memberi hak).&nbsp;<br></li></ul><li>Beberapa Langkah Perkara Harus bertukar menjadi Qurbah:&nbsp;</li><ul><li>Tidak boleh jadikan gambaran luaran perkara harus sebagai qurbah. Cth- berdiri di bawah panas matahari …..(hadis nazar seorang lelaki) Perkara yang mubah sebagai wasilah kepada ibadah. Mengambil ia sebagai tasyri’ ilahi - yakin bahawa ianya harus/ tidak melampau/ menepati syariat. Menganggap ianya sebagai juz’ie - tak boleh berpanjangan sehingga membinasakan diri - sprt - tak makan - berdosa.&nbsp;</li></ul></ol><span style=\"background-color: transparent;\"><b>Antara pengajaran hadis:</b>&nbsp;</span></div><div><span style=\"background-color: transparent;\">Niat adalah teras segala amalan. Amalan baik mesti disertakan niat yang baik. Amalan yang buruk atau amalan yang baik tetapi dijalankan tidak mengikut aturan syara', tidak membawa apa-apa faedah walaupun dilakukan dengan niat yang baik. Demikian juga amalan baik jika diniatkan bukan kerana Allah, seumpama kerana riya', menunjuk-nunjuk atau kerana suatu tujuan duniawi, maka ia tidak memberikan apa-apa faedah.&nbsp;</span></div><div><span style=\"background-color: transparent;\">Ulama ada berkata: Boleh jadi suatu amalan kecil menjadi besar kerana niat dan suatu amalan yang besar menjadi kecil kerana niat. Sesuatu amalan dibalas berdasarkan niat pelakunya.&nbsp;</span></div><div><span style=\"background-color: transparent;\">Hijrah adalah suatu peristiwa besar dalam lslam di mana umat lslam diperintahkan berhijrah. Sesiapa yang berhijrah kerana Allah dan RasulNya, dia akan dikurniakan pahala besar, sebaliknya jika kerana dunia atau perempuan, maka dia hanya mendapat apa yang diniatkannya.&nbsp;</span></div><div><span style=\"background-color: transparent;\">Walaupun hijrah sudah tiada lagi, namun hijrah dengan makna meninggalkan maksiat kepada melakukan taat, ia juga dianggap hijrah yang akan dikurniakan pahala.</span></div>",
	"description":"komen sini bhai",
	"references":[1,2,3],
	"hadith_progress_statuses_id":2,
	"users_id":3,
	"hadith_statuses_id":3, 
	"tags":[1,5]
}
```
## RESPONSE PARAMETER `json`

| Parameters            |  Description            
| --------------------- |---------------------
| title |  The title of the hadith and the slug will be created by this title
| slug | The slug created by referred to the hadith title
| text_arab | The hadith in arab            
| text_malay | The translation of the hadith in malay            
| description | Explanation of the hadiths            
| hadith_statuses_id | The hadith status id           
| hadith_status | The relation table of hadith status with `id`, `status`, `slug`
| hadith_progress_statuses_id | The hadith progress status id           
| hadith_progress_status | The relation table of hadith status with `id`, `status`, `slug`       
| narrators  | array of narrators `[]` with `id`, `name`, `slug`, `full_name`, `info`
| references | Array of references `[]` with `id`, `title`, `slug`, `description`, `author`
| created_by | The huffaz (user) ID _Currently the authorization is still in development, the output will the user with id 1_       
| tags | The array of tags with `id`, `tag`, `slug`       

## EXAMPLE OF RESPONSE PARAMTER
``` json
{
    "data": {
        "title": "Hadith bekenaan percubaan",
        "text_malay": "Daripada Amirul Mukminin Abu Hafsin 'Umar ibn al-Katthab r.a. beliau berkata: Aku mendengar Rasulullah SAW bersabda:&nbsp;<div><br></div><blockquote>Bahawa sesungguhnya setiap amalan itu bergantung kepada niat, dan bahawa sesungguhnya bagi setiap orang apa yang dia niatkan. Barangsiapa yang hijrahnya menuju kepada Allah dan RasulNya, maka hijrahnya kepada Allah dan RasulNya. Barangsiapa yang hijrahnya kerana dunia yang dia mahu mencari habuannya, atau kerana seorang perempuan yang dia mahu kahwininya, maka hijrahnya ke arah perkara yang ditujuinya itu.&nbsp;</blockquote><div><br></div><div>Hadis ini diriwayat oleh dua orang Imam Ahli Hadis; Abu Abdullah Muhammad ibn Ismail ibn Ibrahim ibn al-Mughirah ibn Barzirbah al-Bukhari dan Abu al-Husain Muslim ibn al-Hajjaj ibn Muslim al-Qusyairie al-Naisaburi dalam kitab sahih mereka berdua yang merupakan antara kitab yang paling sahih&nbsp;<span style=\"font-size: 10.5px; line-height: 0; position: relative; vertical-align: baseline; bottom: -0.25em;\">(Al-Imam al-Bukhari meriwayatkannya pada bahagian awal kitab sahihnya, juga dalam Kitab Iman dan beberapa tempat lain dalam kitab sahihnya. Al-Imam Muslim meriwayatkannya dalam Kitab al-Imarah Bab : الأعمال إنما (بالنيةLقوله باب (hadis nombor 1908)</span>.&nbsp;</div><div><br></div><div>Hadis ini adalah salah satu hadis utama dalam lslam.&nbsp;</div><div><br></div><div><b>Pokok perbincangan hadis&nbsp;</b>:&nbsp;</div><div><ol><li>Sebab keluar Hadis ini - kisah Hijrah Ummu Qais&nbsp;<br></li><li>Kenapa niat penting :&nbsp;</li><ul><li>untuk bezakan ibadat dengan adat.&nbsp;</li><li>untuk tentukan qasad amal - adakah untuk Allah atau lainnya.&nbsp;</li></ul><li>Hukum melafazkan niat(jahr) - bid’ah mungkarah :&nbsp;</li><ul><li>tidak thabit dalam quran dan sunnah - (asal ibadah haram kecuali berdalil) - fuqaha’ Syafie : sunnat. haram sekiranya dengan jahr niat boleh mengganggu orang lain (solat).&nbsp;<br></li></ul><li>Kesan niat baik pada perkara yang harus :&nbsp;</li><ul><li>dikira sebagai qurbah (hampir dengan Allah), dan diberi pahala baginya. makan minum - niat nak buat ketaatan/ memberi nafkah - (hak anak/isteri) jima’@ bergaul dgn isteri - dikira ibadah (memberi hak).&nbsp;<br></li></ul><li>Beberapa Langkah Perkara Harus bertukar menjadi Qurbah:&nbsp;</li><ul><li>Tidak boleh jadikan gambaran luaran perkara harus sebagai qurbah. Cth- berdiri di bawah panas matahari …..(hadis nazar seorang lelaki) Perkara yang mubah sebagai wasilah kepada ibadah. Mengambil ia sebagai tasyri’ ilahi - yakin bahawa ianya harus/ tidak melampau/ menepati syariat. Menganggap ianya sebagai juz’ie - tak boleh berpanjangan sehingga membinasakan diri - sprt - tak makan - berdosa.&nbsp;</li></ul></ol><span style=\"background-color: transparent;\"><b>Antara pengajaran hadis:</b>&nbsp;</span></div><div><span style=\"background-color: transparent;\">Niat adalah teras segala amalan. Amalan baik mesti disertakan niat yang baik. Amalan yang buruk atau amalan yang baik tetapi dijalankan tidak mengikut aturan syara', tidak membawa apa-apa faedah walaupun dilakukan dengan niat yang baik. Demikian juga amalan baik jika diniatkan bukan kerana Allah, seumpama kerana riya', menunjuk-nunjuk atau kerana suatu tujuan duniawi, maka ia tidak memberikan apa-apa faedah.&nbsp;</span></div><div><span style=\"background-color: transparent;\">Ulama ada berkata: Boleh jadi suatu amalan kecil menjadi besar kerana niat dan suatu amalan yang besar menjadi kecil kerana niat. Sesuatu amalan dibalas berdasarkan niat pelakunya.&nbsp;</span></div><div><span style=\"background-color: transparent;\">Hijrah adalah suatu peristiwa besar dalam lslam di mana umat lslam diperintahkan berhijrah. Sesiapa yang berhijrah kerana Allah dan RasulNya, dia akan dikurniakan pahala besar, sebaliknya jika kerana dunia atau perempuan, maka dia hanya mendapat apa yang diniatkannya.&nbsp;</span></div><div><span style=\"background-color: transparent;\">Walaupun hijrah sudah tiada lagi, namun hijrah dengan makna meninggalkan maksiat kepada melakukan taat, ia juga dianggap hijrah yang akan dikurniakan pahala.</span></div>",
        "text_arab": "عن أمِيْرِ المُؤْمِنِيْنَ أبِيْ حَفْصٍ عُمَرَ بْنِ الخَطَّاب رَضِيَ االلهُ عَنْهُ قَالَ: سَمِعْتُ رَسُولَ االلهِ\nصلى االله عليه وسلم یَقُولُ: (( إِنَّمَا الأَعْمَالُ بِالنِّيَّاتِ وَإِنَّمَا لِكُلِّ امْرِئٍ مَا نَوَى فَمَنْ آَانَتْ\nهـِجْرَتُهُ إِلىَ االلهِ وَرَسُولِهِ فَهِجْرَتُهُ إلى االلهِ ورَسُولِهِ وَمَنْ آَانَتْ هِجْرَتُهُ لِدُنْيَا یُصِيْبُهَا أَوِ امْرَأَةٍ\nیَنْكِحُهَا فَهِجْرَتُهُ إِلَى مَا هَاجَرَ إِلَيْهِ)) . رواه إماما الحدثين أبو عبد االله محمد بن إسماعيل بن\nإبراهيم بن المغيرة بن بردزیة البخاري، وأبو الحسين مسلم بن الحجاج بن مسلم القشيري\nالنيسابوري في صحيحيهما اللذین من أصح الكتب المصنفة.&nbsp;",
        "description": "komen sini bhai",
        "hadith_statuses_id": 3,
        "hadith_progress_statuses_id": 2,
        "created_by": {
            "id": 3,
            "name": "kamarol",
            "email": "kamarol@gmail.com",
            "fullname": "muhammad kamarol",
            "roles_id": 1002,
            "created_at": "2018-04-25 17:15:46",
            "updated_at": "2018-04-25 19:06:37"
        },
        "slug": "hadith-bekenaan-percubaan",
        "updated_at": "2018-06-13 04:49:38",
        "created_at": "2018-06-13 04:49:38",
        "id": 5,
        "tags": [
            {
                "id": 1,
                "tag": "kahwin",
                "slug": "kahwin",
                "pivot": {
                    "hadiths_id": 5,
                    "tags_id": 1,
                    "created_at": "2018-06-13 04:49:38",
                    "updated_at": "2018-06-13 04:49:38"
                }
            }
        ],
        "narrators": [
            {
                "id": 10,
                "name": "Abu Hurairah 1",
                "slug": "abu-hurairah-1",
                "full_name": "Abdulrahman bin Shakhr ad-Dausi",
                "info": "Nama lengkapnya lengkap Abdulrahman bin Shakhr ad-Dausi. Rasullulah saw memberikan gelaran \"Abu Hurairah\" sebab Abdurrahman seringkali membawa kucing kesana kemari. Ia juga meriwayatkan hadis tentang seorang wanita yang masuk neraka gara-gara kucing. Abu Hurairah hidup bersama-sama Rasullulah saw di Madinah. Meskipun demikian, Abu Hurairah menimba ilmu sebanyak-banyaknya dari Nabi. Suatu hari, Nabi mendoakan agar Abu Hurairah memiliki hafalan yang kuat. Menurut Abu Hurairah, semenjak itu dia tidak pernah lupa sesuatupun apa yang didengarkan daripada Nabi Saw. Layaknya Ahlu as-Shuffah (para sahabat mimbar masjid) sehari-harinya Abu Hurairah terkenal dengan sifat zuhud dan ahli ibadah. Abu Hurairah lebih untuk memilih menuntut ilmu dan mengikat perut. Abu Hurairah wafat di Kota Madinah pada akhir pemerintahan Muawiyah.",
                "pivot": {
                    "hadiths_id": 5,
                    "narrators_id": 10,
                    "created_at": "2018-06-13 04:49:38",
                    "updated_at": "2018-06-13 04:49:38"
                }
            }
        ],
        "hadith_status": {
            "id": 3,
            "status": "palsu",
            "slug": "palsu"
        },
        "hadith_progress_status": {
            "id": 2,
            "status": "diterbitkan",
            "slug": "diterbitkan"
        }
    }
}
```

Back to top  [⬆](#hadith)

---

# Get all hadiths
[HTTP REQUEST](#http-request-2) | [REQUIRED ARGUMENTS](#required-arguments-2) | [RESPONSE PARAMETERS](#response-parameter-json-2) 

## HTTP REQUEST
`GET api/v1/hadith`

## REQUIRE ARGUMENT
`No need argument`

## EXAMPLE OF GET REQUEST
`GET /api/v1/hadith HTTP/1.1` 
`Host: semakhadis-api.test` 
`Content-Type: application/json`

## RESPONSE PARAMETER `json`

| Parameters            |  Description            
| --------------------- |---------------------
| title |  The title of the hadith and the slug will be created by this title
| slug | The slug created by referred to the hadith title
| text_arab | The hadith in arab            
| text_malay | The translation of the hadith in malay            
| description | Explanation of the hadiths            
| hadith_statuses_id | The hadith status id           
| hadith_status | The relation table of hadith status with `id`, `status`, `slug`
| hadith_progress_statuses_id | The hadith progress status id           
| hadith_progress_status | The relation table of hadith status with `id`, `status`, `slug`       
| narrators  | array of narrators `[]` with `id`, `name`, `slug`, `full_name`, `info`
| references | Array of references `[]` with `id`, `title`, `slug`, `description`, `author`
| created_by | The huffaz (user) ID _Currently the authorization is still in development, the output will the user with id 1_       
| tags | The array of tags with `id`, `tag`, `slug`       

## EXAMPLE OF RESPONSE PARAMTER
``` json
{
    "data": [
        {
            "id": 1,
            "title": "Hadith bedkenaan2aqaqaaa",
            "slug": "hadith-bedkenaan2aqaqaaa",
            "text_malay": "Daripada Amirul Mukminin Abu Hafsin 'Umar ibn al-Katthab r.a. beliau berkata: Aku mendengar Rasulullah SAW bersabda:&nbsp;<div><br></div><blockquote>Bahawa sesungguhnya setiap amalan itu bergantung kepada niat, dan bahawa sesungguhnya bagi setiap orang apa yang dia niatkan. Barangsiapa yang hijrahnya menuju kepada Allah dan RasulNya, maka hijrahnya kepada Allah dan RasulNya. Barangsiapa yang hijrahnya kerana dunia yang dia mahu mencari habuannya, atau kerana seorang perempuan yang dia mahu kahwininya, maka hijrahnya ke arah perkara yang ditujuinya itu.&nbsp;</blockquote><div><br></div><div>Hadis ini diriwayat oleh dua orang Imam Ahli Hadis; Abu Abdullah Muhammad ibn Ismail ibn Ibrahim ibn al-Mughirah ibn Barzirbah al-Bukhari dan Abu al-Husain Muslim ibn al-Hajjaj ibn Muslim al-Qusyairie al-Naisaburi dalam kitab sahih mereka berdua yang merupakan antara kitab yang paling sahih&nbsp;<span style=\"font-size: 10.5px; line-height: 0; position: relative; vertical-align: baseline; bottom: -0.25em;\">(Al-Imam al-Bukhari meriwayatkannya pada bahagian awal kitab sahihnya, juga dalam Kitab Iman dan beberapa tempat lain dalam kitab sahihnya. Al-Imam Muslim meriwayatkannya dalam Kitab al-Imarah Bab : الأعمال إنما (بالنيةLقوله باب (hadis nombor 1908)</span>.&nbsp;</div><div><br></div><div>Hadis ini adalah salah satu hadis utama dalam lslam.&nbsp;</div><div><br></div><div><b>Pokok perbincangan hadis&nbsp;</b>:&nbsp;</div><div><ol><li>Sebab keluar Hadis ini - kisah Hijrah Ummu Qais&nbsp;<br></li><li>Kenapa niat penting :&nbsp;</li><ul><li>untuk bezakan ibadat dengan adat.&nbsp;</li><li>untuk tentukan qasad amal - adakah untuk Allah atau lainnya.&nbsp;</li></ul><li>Hukum melafazkan niat(jahr) - bid’ah mungkarah :&nbsp;</li><ul><li>tidak thabit dalam quran dan sunnah - (asal ibadah haram kecuali berdalil) - fuqaha’ Syafie : sunnat. haram sekiranya dengan jahr niat boleh mengganggu orang lain (solat).&nbsp;<br></li></ul><li>Kesan niat baik pada perkara yang harus :&nbsp;</li><ul><li>dikira sebagai qurbah (hampir dengan Allah), dan diberi pahala baginya. makan minum - niat nak buat ketaatan/ memberi nafkah - (hak anak/isteri) jima’@ bergaul dgn isteri - dikira ibadah (memberi hak).&nbsp;<br></li></ul><li>Beberapa Langkah Perkara Harus bertukar menjadi Qurbah:&nbsp;</li><ul><li>Tidak boleh jadikan gambaran luaran perkara harus sebagai qurbah. Cth- berdiri di bawah panas matahari …..(hadis nazar seorang lelaki) Perkara yang mubah sebagai wasilah kepada ibadah. Mengambil ia sebagai tasyri’ ilahi - yakin bahawa ianya harus/ tidak melampau/ menepati syariat. Menganggap ianya sebagai juz’ie - tak boleh berpanjangan sehingga membinasakan diri - sprt - tak makan - berdosa.&nbsp;</li></ul></ol><span style=\"background-color: transparent;\"><b>Antara pengajaran hadis:</b>&nbsp;</span></div><div><span style=\"background-color: transparent;\">Niat adalah teras segala amalan. Amalan baik mesti disertakan niat yang baik. Amalan yang buruk atau amalan yang baik tetapi dijalankan tidak mengikut aturan syara', tidak membawa apa-apa faedah walaupun dilakukan dengan niat yang baik. Demikian juga amalan baik jika diniatkan bukan kerana Allah, seumpama kerana riya', menunjuk-nunjuk atau kerana suatu tujuan duniawi, maka ia tidak memberikan apa-apa faedah.&nbsp;</span></div><div><span style=\"background-color: transparent;\">Ulama ada berkata: Boleh jadi suatu amalan kecil menjadi besar kerana niat dan suatu amalan yang besar menjadi kecil kerana niat. Sesuatu amalan dibalas berdasarkan niat pelakunya.&nbsp;</span></div><div><span style=\"background-color: transparent;\">Hijrah adalah suatu peristiwa besar dalam lslam di mana umat lslam diperintahkan berhijrah. Sesiapa yang berhijrah kerana Allah dan RasulNya, dia akan dikurniakan pahala besar, sebaliknya jika kerana dunia atau perempuan, maka dia hanya mendapat apa yang diniatkannya.&nbsp;</span></div><div><span style=\"background-color: transparent;\">Walaupun hijrah sudah tiada lagi, namun hijrah dengan makna meninggalkan maksiat kepada melakukan taat, ia juga dianggap hijrah yang akan dikurniakan pahala.</span></div>",
            "text_arab": "عن أمِيْرِ المُؤْمِنِيْنَ أبِيْ حَفْصٍ عُمَرَ بْنِ الخَطَّاب رَضِيَ االلهُ عَنْهُ قَالَ: سَمِعْتُ رَسُولَ االلهِ\nصلى االله عليه وسلم یَقُولُ: (( إِنَّمَا الأَعْمَالُ بِالنِّيَّاتِ وَإِنَّمَا لِكُلِّ امْرِئٍ مَا نَوَى فَمَنْ آَانَتْ\nهـِجْرَتُهُ إِلىَ االلهِ وَرَسُولِهِ فَهِجْرَتُهُ إلى االلهِ ورَسُولِهِ وَمَنْ آَانَتْ هِجْرَتُهُ لِدُنْيَا یُصِيْبُهَا أَوِ امْرَأَةٍ\nیَنْكِحُهَا فَهِجْرَتُهُ إِلَى مَا هَاجَرَ إِلَيْهِ)) . رواه إماما الحدثين أبو عبد االله محمد بن إسماعيل بن\nإبراهيم بن المغيرة بن بردزیة البخاري، وأبو الحسين مسلم بن الحجاج بن مسلم القشيري\nالنيسابوري في صحيحيهما اللذین من أصح الكتب المصنفة.&nbsp;",
            "description": "komen sini bhai",
            "hadith_statuses_id": 3,
            "hadith_progress_statuses_id": 2,
            "hadith_narrators_id": null,
            "hadith_references_id": null,
            "created_by": 3,
            "logs": null,
            "created_at": "2018-06-05 06:40:13",
            "updated_at": "2018-06-08 09:42:42"
        },
]

```
---
# Get a hadith
[HTTP REQUEST](#http-request-3) | [REQUIRED ARGUMENTS](#required-arguments-3) | [RESPONSE PARAMETERS](#response-parameter-json-3) 

## HTTP REQUEST
`GET api/v1/hadith/{hadith_id}` or `GET api/v1/hadith/{hadith_slug}`

## REQUIRE ARGUMENT
| Parameter | Desctiption
| --------- | -----------
| hadith_id `in URL` | The hadiths id
| slug `in URL` | The slug that created automated using the title

## EXAMPLE OF GET REQUEST
`GET /api/v1/hadith/1 HTTP/1.1`
*or* ` GET /api/v1/hadith/hadith-bekenaan-percubaan" HTTP/1.1` 
`Host: semakhadis-api.test` 
`Content-Type: application/json`

## RESPONSE PARAMETER `json`

| Parameters            |  Description            
| --------------------- |---------------------
| title |  The title of the hadith and the slug will be created by this title
| slug | The slug created by referred to the hadith title
| text_arab | The hadith in arab            
| text_malay | The translation of the hadith in malay            
| description | Explanation of the hadiths            
| hadith_statuses_id | The hadith status id           
| hadith_status | The relation table of hadith status with `id`, `status`, `slug`
| hadith_progress_statuses_id | The hadith progress status id           
| hadith_progress_status | The relation table of hadith status with `id`, `status`, `slug`       
| narrators  | array of narrators `[]` with `id`, `name`, `slug`, `full_name`, `info`
| references | Array of references `[]` with `id`, `title`, `slug`, `description`, `author`
| created_by | The huffaz (user) ID _Currently the authorization is still in development, the output will the user with id 1_       
| tags | The array of tags with `id`, `tag`, `slug`       

## EXAMPLE OF RESPONSE PARAMTER
``` json
{
    "data": {
        "title": "Hadith bekenaan percubaan",
        "text_malay": "Daripada Amirul Mukminin Abu Hafsin 'Umar ibn al-Katthab r.a. beliau berkata: Aku mendengar Rasulullah SAW bersabda:&nbsp;<div><br></div><blockquote>Bahawa sesungguhnya setiap amalan itu bergantung kepada niat, dan bahawa sesungguhnya bagi setiap orang apa yang dia niatkan. Barangsiapa yang hijrahnya menuju kepada Allah dan RasulNya, maka hijrahnya kepada Allah dan RasulNya. Barangsiapa yang hijrahnya kerana dunia yang dia mahu mencari habuannya, atau kerana seorang perempuan yang dia mahu kahwininya, maka hijrahnya ke arah perkara yang ditujuinya itu.&nbsp;</blockquote><div><br></div><div>Hadis ini diriwayat oleh dua orang Imam Ahli Hadis; Abu Abdullah Muhammad ibn Ismail ibn Ibrahim ibn al-Mughirah ibn Barzirbah al-Bukhari dan Abu al-Husain Muslim ibn al-Hajjaj ibn Muslim al-Qusyairie al-Naisaburi dalam kitab sahih mereka berdua yang merupakan antara kitab yang paling sahih&nbsp;<span style=\"font-size: 10.5px; line-height: 0; position: relative; vertical-align: baseline; bottom: -0.25em;\">(Al-Imam al-Bukhari meriwayatkannya pada bahagian awal kitab sahihnya, juga dalam Kitab Iman dan beberapa tempat lain dalam kitab sahihnya. Al-Imam Muslim meriwayatkannya dalam Kitab al-Imarah Bab : الأعمال إنما (بالنيةLقوله باب (hadis nombor 1908)</span>.&nbsp;</div><div><br></div><div>Hadis ini adalah salah satu hadis utama dalam lslam.&nbsp;</div><div><br></div><div><b>Pokok perbincangan hadis&nbsp;</b>:&nbsp;</div><div><ol><li>Sebab keluar Hadis ini - kisah Hijrah Ummu Qais&nbsp;<br></li><li>Kenapa niat penting :&nbsp;</li><ul><li>untuk bezakan ibadat dengan adat.&nbsp;</li><li>untuk tentukan qasad amal - adakah untuk Allah atau lainnya.&nbsp;</li></ul><li>Hukum melafazkan niat(jahr) - bid’ah mungkarah :&nbsp;</li><ul><li>tidak thabit dalam quran dan sunnah - (asal ibadah haram kecuali berdalil) - fuqaha’ Syafie : sunnat. haram sekiranya dengan jahr niat boleh mengganggu orang lain (solat).&nbsp;<br></li></ul><li>Kesan niat baik pada perkara yang harus :&nbsp;</li><ul><li>dikira sebagai qurbah (hampir dengan Allah), dan diberi pahala baginya. makan minum - niat nak buat ketaatan/ memberi nafkah - (hak anak/isteri) jima’@ bergaul dgn isteri - dikira ibadah (memberi hak).&nbsp;<br></li></ul><li>Beberapa Langkah Perkara Harus bertukar menjadi Qurbah:&nbsp;</li><ul><li>Tidak boleh jadikan gambaran luaran perkara harus sebagai qurbah. Cth- berdiri di bawah panas matahari …..(hadis nazar seorang lelaki) Perkara yang mubah sebagai wasilah kepada ibadah. Mengambil ia sebagai tasyri’ ilahi - yakin bahawa ianya harus/ tidak melampau/ menepati syariat. Menganggap ianya sebagai juz’ie - tak boleh berpanjangan sehingga membinasakan diri - sprt - tak makan - berdosa.&nbsp;</li></ul></ol><span style=\"background-color: transparent;\"><b>Antara pengajaran hadis:</b>&nbsp;</span></div><div><span style=\"background-color: transparent;\">Niat adalah teras segala amalan. Amalan baik mesti disertakan niat yang baik. Amalan yang buruk atau amalan yang baik tetapi dijalankan tidak mengikut aturan syara', tidak membawa apa-apa faedah walaupun dilakukan dengan niat yang baik. Demikian juga amalan baik jika diniatkan bukan kerana Allah, seumpama kerana riya', menunjuk-nunjuk atau kerana suatu tujuan duniawi, maka ia tidak memberikan apa-apa faedah.&nbsp;</span></div><div><span style=\"background-color: transparent;\">Ulama ada berkata: Boleh jadi suatu amalan kecil menjadi besar kerana niat dan suatu amalan yang besar menjadi kecil kerana niat. Sesuatu amalan dibalas berdasarkan niat pelakunya.&nbsp;</span></div><div><span style=\"background-color: transparent;\">Hijrah adalah suatu peristiwa besar dalam lslam di mana umat lslam diperintahkan berhijrah. Sesiapa yang berhijrah kerana Allah dan RasulNya, dia akan dikurniakan pahala besar, sebaliknya jika kerana dunia atau perempuan, maka dia hanya mendapat apa yang diniatkannya.&nbsp;</span></div><div><span style=\"background-color: transparent;\">Walaupun hijrah sudah tiada lagi, namun hijrah dengan makna meninggalkan maksiat kepada melakukan taat, ia juga dianggap hijrah yang akan dikurniakan pahala.</span></div>",
        "text_arab": "عن أمِيْرِ المُؤْمِنِيْنَ أبِيْ حَفْصٍ عُمَرَ بْنِ الخَطَّاب رَضِيَ االلهُ عَنْهُ قَالَ: سَمِعْتُ رَسُولَ االلهِ\nصلى االله عليه وسلم یَقُولُ: (( إِنَّمَا الأَعْمَالُ بِالنِّيَّاتِ وَإِنَّمَا لِكُلِّ امْرِئٍ مَا نَوَى فَمَنْ آَانَتْ\nهـِجْرَتُهُ إِلىَ االلهِ وَرَسُولِهِ فَهِجْرَتُهُ إلى االلهِ ورَسُولِهِ وَمَنْ آَانَتْ هِجْرَتُهُ لِدُنْيَا یُصِيْبُهَا أَوِ امْرَأَةٍ\nیَنْكِحُهَا فَهِجْرَتُهُ إِلَى مَا هَاجَرَ إِلَيْهِ)) . رواه إماما الحدثين أبو عبد االله محمد بن إسماعيل بن\nإبراهيم بن المغيرة بن بردزیة البخاري، وأبو الحسين مسلم بن الحجاج بن مسلم القشيري\nالنيسابوري في صحيحيهما اللذین من أصح الكتب المصنفة.&nbsp;",
        "description": "komen sini bhai",
        "hadith_statuses_id": 3,
        "hadith_progress_statuses_id": 2,
        "created_by": {
            "id": 3,
            "name": "kamarol",
            "email": "kamarol@gmail.com",
            "fullname": "muhammad kamarol",
            "roles_id": 1002,
            "created_at": "2018-04-25 17:15:46",
            "updated_at": "2018-04-25 19:06:37"
        },
        "slug": "hadith-bekenaan-percubaan",
        "updated_at": "2018-06-13 04:49:38",
        "created_at": "2018-06-13 04:49:38",
        "id": 5,
        "tags": [
            {
                "id": 1,
                "tag": "kahwin",
                "slug": "kahwin",
                "pivot": {
                    "hadiths_id": 5,
                    "tags_id": 1,
                    "created_at": "2018-06-13 04:49:38",
                    "updated_at": "2018-06-13 04:49:38"
                }
            }
        ],
        "narrators": [
            {
                "id": 10,
                "name": "Abu Hurairah 1",
                "slug": "abu-hurairah-1",
                "full_name": "Abdulrahman bin Shakhr ad-Dausi",
                "info": "Nama lengkapnya lengkap Abdulrahman bin Shakhr ad-Dausi. Rasullulah saw memberikan gelaran \"Abu Hurairah\" sebab Abdurrahman seringkali membawa kucing kesana kemari. Ia juga meriwayatkan hadis tentang seorang wanita yang masuk neraka gara-gara kucing. Abu Hurairah hidup bersama-sama Rasullulah saw di Madinah. Meskipun demikian, Abu Hurairah menimba ilmu sebanyak-banyaknya dari Nabi. Suatu hari, Nabi mendoakan agar Abu Hurairah memiliki hafalan yang kuat. Menurut Abu Hurairah, semenjak itu dia tidak pernah lupa sesuatupun apa yang didengarkan daripada Nabi Saw. Layaknya Ahlu as-Shuffah (para sahabat mimbar masjid) sehari-harinya Abu Hurairah terkenal dengan sifat zuhud dan ahli ibadah. Abu Hurairah lebih untuk memilih menuntut ilmu dan mengikat perut. Abu Hurairah wafat di Kota Madinah pada akhir pemerintahan Muawiyah.",
                "pivot": {
                    "hadiths_id": 5,
                    "narrators_id": 10,
                    "created_at": "2018-06-13 04:49:38",
                    "updated_at": "2018-06-13 04:49:38"
                }
            }
        ],
        "hadith_status": {
            "id": 3,
            "status": "palsu",
            "slug": "palsu"
        },
        "hadith_progress_status": {
            "id": 2,
            "status": "diterbitkan",
            "slug": "diterbitkan"
        }
    }
}
```

Back to top  [⬆](#hadith)

---

