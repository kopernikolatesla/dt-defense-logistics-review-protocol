# Savunma Lojistiğinde Dijital İkiz: End. 5.0 Perspektifinden Sistematik Literatür Taraması ve Bibliyometrik Analiz — Tarama Protokolü

**Digital Twins in Defence Logistics: A Systematic Literature Review and Bibliometric Analysis from an Industry 5.0 Perspective — Review Protocol**

- Yazar / Author: Mehmet Çakır (ORCID 0000-0003-0533-7860)
- Sürüm / Version: 1.1.0 (ilk kayıt 1.0.0: 16 Aralık 2026; değişiklikler Bölüm 10'da)
- Kayıt tarihi / Registration date: 16 Aralık 2026
- Lisans / Licence: CC BY 4.0
- Raporlama rehberi / Reporting guideline: PRISMA 2020; protokol PRISMA-P 2015 maddelerine göre hazırlanmıştır.

## English summary

This protocol pre-registers a single-author systematic literature review with bibliometric analysis of digital twin (DT) applications in defence and military logistics (maintenance and sustainment, supply and supply chain, inventory and depots, distribution and transport, life-cycle and disposal, planning and decision support). Studies will be coded by logistics function, by the three Industry 5.0 principles (human-centricity, sustainability, resilience), by twin level (digital model, digital shadow, digital twin) and by maturity (concept, simulation/prototype, field use). Sources: Web of Science Core Collection, IEEE Xplore, OpenAlex, and grey literature from DTIC and the NATO Science and Technology Organization. No human participants, no institutional data; ethics approval is not required. The study is not funded.

## 1. Gerekçe

Dijital ikiz yayınları 2022'den bu yana hızla artıyor, ancak savunma lojistiğine özgü ve End. 5.0 merceğinden bakan bir sistematik tarama bulunamadı. Kayıt öncesi kapsam aramasında (16.12.2026) Web of Science'ta ilgili sorguyla dönen 7 derleme ve OpenAlex'te dönen 9 derlemenin hiçbiri savunma lojistiğine odaklanmıyordu (bkz. Bölüm 9).

## 2. Araştırma soruları

- **AS1.** Savunma lojistiğinde dijital ikiz yayınları yıllara, ülkelere, kaynaklara ve yayın türlerine göre nasıl dağılıyor?
- **AS2.** Dijital ikiz hangi lojistik işlevlerinde, hangi ikiz düzeyinde ve hangi olgunlukta kullanılıyor?
- **AS3.** Çalışmalar End. 5.0'ın insan merkezlilik, sürdürülebilirlik ve dayanıklılık ilkelerini ne ölçüde ele alıyor?
- **AS4.** Hangi engeller ve etkinleştirici teknolojiler öne çıkıyor; hangi araştırma boşlukları kalıyor?

## 3. Uygunluk ölçütleri

**Dahil etme**

1. Yayın tarihi 1 Ocak 2015 – arama tarihi arası.
2. Dil: İngilizce veya Türkçe.
3. Tür: hakemli dergi makalesi, derleme, hakemli bildiri; gri literatür kolunda DTIC ve NATO STO teknik raporları.
4. Dijital ikiz (veya dijital gölge) kavramını, savunma ya da askeri bağlamda en az bir lojistik işleve uygulayan, öneren veya değerlendiren çalışma. Lojistik işlevler: bakım/onarım/idame; ikmal ve tedarik zinciri; envanter, depo ve stok; sevk, dağıtım ve ulaştırma; yaşam döngüsü ve imha; lojistik planlama ve karar desteği. Savunma silah sistemlerinin üretim lojistiği (montaj, parça tedariki) dahildir.

**Dışlama**

1. Yalnızca silah tasarımı, atış kontrolü, muharebe simülasyonu, komuta-kontrol ağları veya eğitim simülatörlerine odaklananlar.
2. "Defence/defense" kelimesini siber savunma, enerji şebekesi koruması veya bağışıklık gibi başka anlamlarda kullananlar.
3. Askeri bağlamı yalnızca örnek olarak bir cümlede anan, analizi sivil sistem üzerine olanlar.
4. Sivil havacılık MRO çalışmaları (askeri hava araçlarının bakım ve idamesi dahildir).
5. Tıbbi ve muharebe yaralı bakımı çalışmaları.
6. Editöryal, özet, tam metnine erişilemeyen kayıtlar.
7. Şüpheli yayıncı: yayımlandığı dergi ya da konferans kitabı Web of Science Core Collection (SCIE, SSCI, ESCI, CPCI), Scopus, DOAJ veya TR Dizin'in hiçbirinde dizinlenmeyen kayıtlar (sürüm 1.1.0 ile eklendi). Dizin durumu tam metin aşamasında, karar tarihinde kontrol edilir.

## 4. Bilgi kaynakları ve arama

| Kaynak | Alan | Not |
| --- | --- | --- |
| Web of Science Core Collection | TS (başlık, özet, anahtar kelime) | Tüm sürümler |
| IEEE Xplore | Metadata | Erişim olursa |
| OpenAlex | title_and_abstract.search | API ile |
| DTIC (discover.dtic.mil) | Tam metin araması | Gri literatür kolu |
| NATO STO (sto.nato.int) | Yayın araması | Gri literatür kolu |
| TR Dizin, DergiPark | Başlık/özet | Türkçe yayınlar |

Ek olarak dahil edilen çalışmaların kaynakçalarında geriye doğru tarama yapılır.

**Web of Science dizgesi (ana dizge):**

```
TS=("digital twin*" OR "digital shadow*")
AND TS=(military OR "armed forces" OR army OR navy OR "air force" OR munition* OR ammunition
  OR "defense industr*" OR "defence industr*" OR "defense logistic*" OR "defence logistic*"
  OR "defense system*" OR "defence system*" OR "weapon system*")
AND TS=(logistic* OR "supply chain*" OR maintenance OR sustainment OR MRO OR inventory
  OR warehous* OR depot* OR distribution OR transport*)
```

**End. 5.0 tamamlayıcı dizgesi (WoS):**

```
TS=("digital twin*") AND TS=("industry 5.0" OR "human-centric*" OR "human centric*" OR resilien* OR sustainab*)
AND TS=(military OR "armed forces" OR army OR navy OR "air force" OR munition* OR ammunition
  OR "defense industr*" OR "defence industr*" OR "defense logistic*" OR "defence logistic*")
```

**OpenAlex dizgesi** (filter `title_and_abstract.search`, `from_publication_date:2015-01-01`):

```
("digital twin" OR "digital twins" OR "digital shadow") AND (military OR "armed forces" OR army OR navy
OR "air force" OR munitions OR ammunition OR "defense industry" OR "defence industry" OR "defense logistics"
OR "defence logistics" OR "weapon system" OR "weapon systems") AND (logistics OR "supply chain" OR maintenance
OR sustainment OR MRO OR inventory OR warehouse OR depot)
```

IEEE Xplore, DTIC ve NATO STO için aynı üç kavram bloğu her kaynağın sözdizimine uyarlanır; uyarlanmış dizgeler ve arama tarihleri makalenin ekinde verilir.

## 5. Kayıt yönetimi ve seçim

1. Tüm kaynaklardan kayıtlar dışa aktarılır, DOI ve normalize başlık üzerinden tekrarlar ayıklanır.
2. Başlık-özet taraması, ardından tam metin taraması. Dışlama gerekçeleri Bölüm 3'teki numaralarla kaydedilir.
3. Tek yazarlı çalışma olduğundan güvenilirlik yazar içi uyumla raporlanır: kayıtların rastgele %20'si ilk kodlamadan en az 14 gün sonra kör olarak yeniden taranır ve kodlanır; Cohen kappa raporlanır. Kappa 0,60'ın altındaysa ölçütler netleştirilir ve tüm kayıtlar yeniden taranır.
4. Akış PRISMA 2020 şemasıyla (veri tabanları ve "diğer yöntemler" kolları ayrı) raporlanır.

## 6. Veri çıkarma ve kodlama

Kodlama formu: `coding_form.csv`. Her çalışma için:

- Künye: yazar, yıl, ülke (sorumlu yazar), kaynak türü, kaynak adı.
- **Lojistik işlevi** (çoklu seçim): MNT bakım/onarım/idame; SUP ikmal ve tedarik zinciri; INV envanter, depo, stok; DST sevk, dağıtım, ulaştırma; LCM yaşam döngüsü ve imha; PLN planlama ve karar desteği; PRD üretim lojistiği.
- **Platform/alan:** kara, deniz, hava, mühimmat, genel/çoklu.
- **İkiz düzeyi** (Kritzinger vd., 2018): DM dijital model, DS dijital gölge, DT dijital ikiz, NA belirlenemiyor.
- **Olgunluk:** C kavramsal; S benzetim/prototip; F sahada uygulama.
- **End. 5.0 ilkeleri** (her biri 0/1/2: yok / anılıyor / analizde ele alınıyor): insan merkezlilik; sürdürülebilirlik; dayanıklılık.
- **Etkinleştirici teknolojiler** (çoklu): IoT, YZ/ML, benzetim, blokzincir, AR/VR, bulut/kenar, diğer.
- **Engeller** (çoklu): siber güvenlik/gizlilik; birlikte çalışabilirlik/standartlar; veri kalitesi; maliyet; nitelikli personel; örgütsel/edinim süreçleri; diğer.

## 7. Sentez

- **Bibliyometrik:** yıllık yayın, ülke ve kurum dağılımı, kaynaklar, en çok atıf alanlar, anahtar kelime eş-oluşum ağı (VOSviewer veya Python).
- **Tematik:** lojistik işlevi × End. 5.0 ilkesi çapraz tablosu (ilke puanı 2 olanlar ayrıca); ikiz düzeyi × olgunluk tablosu; engellerin sıklık sıralaması. Boş ve seyrek hücreler araştırma boşluğu olarak raporlanır.
- Meta-analiz yapılmaz; çalışmalar nitel olarak sentezlenir.

## 8. Kalite ve yanlılık

Çalışma türleri çok çeşitli olduğundan biçimsel bir yanlılık riski aracı uygulanmaz. Bunun yerine her çalışma için olgunluk düzeyi ve doğrulama türü (yok / benzetim / gerçek veri / saha) kodlanır ve sentezde ağırlık olarak değil, bağlam olarak raporlanır.

## 9. Kayıt öncesi yapılanlar (şeffaflık beyanı)

16.12.2026'da, literatürün büyüklüğünü kestirmek için kapsam araması yapıldı:

- WoS ana dizgesi: 39 kayıt (17 makale, 14 bildiri, 7 derleme, 1 editöryal; erken erişim 1). Başlık-özet üzerinden keşif amaçlı bir ön eleme yapıldı (13 olası dahil, 8 belirsiz, 18 konu dışı).
- WoS End. 5.0 dizgesi: 25 kayıt.
- OpenAlex dizgesi: 193 kayıt (97 makale, 41 bildiri, 11 kitap bölümü, 9 tez, 9 derleme, diğerleri).

Bu ön eleme ölçütlerin netleştirilmesinde kullanıldı; nihai analize dahil edilmeyecek. Asıl tarama bu protokolün kaydından sonra tüm kaynaklarda yeniden yapılacaktır.

## 10. Değişiklikler

Protokolden sapmalar makalede gerekçesiyle raporlanır ve bu depoda yeni sürüm olarak kaydedilir.

**Sürüm 1.1.0 (16 Aralık 2026):** Dışlama ölçütlerine 7. madde (şüpheli yayıncı) eklendi. Gerekçe: tam metin aşamasının başında, hiçbir tanınmış dizinde yer almayan dergilerde yayımlanmış bazı kayıtların sentezi yanıltabilecek nitelikte olduğu görüldü. Ölçüt, kaydın içeriğine göre değil, yalnızca yayımlandığı yerin dizin durumuna göre uygulanır. Bu değişiklikten önce verilmiş hiçbir dahil etme kararı geri alınmamıştır; ölçüt tam metin aşamasındaki tüm kayıtlara aynı şekilde uygulanır.

## 11. Etik, finansman, çıkar çatışması

İnsan katılımcı ve kurumsal veri kullanılmaz; etik kurul onayı gerekmez. Çalışma herhangi bir kurum tarafından finanse edilmemektedir. Yazar, çalışmanın sonuçlarını etkileyebilecek bir çıkar çatışması beyan etmez. Çalışmadaki görüşler yazara aittir ve görev yaptığı herhangi bir kurumu temsil etmez.

## Kaynaklar

- Kritzinger, W., Karner, M., Traar, G., Henjes, J., & Sihn, W. (2018). Digital Twin in manufacturing: A categorical literature review and classification. *IFAC-PapersOnLine*, 51(11), 1016–1022. https://doi.org/10.1016/j.ifacol.2018.08.474
- Moher, D., Shamseer, L., Clarke, M., et al. (2015). Preferred reporting items for systematic review and meta-analysis protocols (PRISMA-P) 2015 statement. *Systematic Reviews*, 4, 1. https://doi.org/10.1186/2046-4053-4-1
- Page, M. J., McKenzie, J. E., Bossuyt, P. M., et al. (2021). The PRISMA 2020 statement: an updated guideline for reporting systematic reviews. *BMJ*, 372, n71. https://doi.org/10.1136/bmj.n71
- European Commission, Directorate-General for Research and Innovation, Breque, M., De Nul, L., & Petridis, A. (2021). *Industry 5.0: Towards a sustainable, human-centric and resilient European industry*. Publications Office of the European Union. https://doi.org/10.2777/308407
