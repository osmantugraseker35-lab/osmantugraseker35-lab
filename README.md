**[All programs and models on one page](https://osmantugraseker35-lab.github.io/?lang=en)** · [Türkçe](#türkçe)

<a href="https://osmantugraseker35-lab.github.io/school-timetable/?lang=en"><img src="kart/school-timetable.jpg" width="49%" alt="School Timetable: free school timetable maker"></a>
<a href="https://osmantugraseker35-lab.github.io/e-invoice-checker/?lang=en"><img src="kart/e-invoice-checker.jpg" width="49%" alt="E-Invoice Checker: Turkish e-invoice XML viewer"></a>
<a href="https://osmantugraseker35-lab.github.io/collab-editor/?lang=en"><img src="kart/collab-editor.jpg" width="49%" alt="Collab Editor: write one text together, even offline"></a>
<a href="https://osmantugraseker35-lab.github.io/raft-playground/?lang=en"><img src="kart/raft-playground.jpg" width="49%" alt="Raft Playground: break a Raft cluster, then rewind it"></a>

### Start here

**[School Timetable](https://github.com/osmantugraseker35-lab/school-timetable)** · Rust, TypeScript
Builds a school's weekly timetable in the browser, from primary to high school. You move lessons by hand, it warns about clashes and can fix them. Each class and teacher timetable downloads as PNG. The SAT solver is written from scratch and compared against OR-Tools. [Try it](https://osmantugraseker35-lab.github.io/school-timetable/?lang=en)

**[E-Invoice Checker](https://github.com/osmantugraseker35-lab/e-invoice-checker)** · TypeScript
Opens Turkish e-invoice XML in the browser and checks its totals and electronic signature. It has its own engine for the XSLT that Chrome removed and gives the same result as libxslt on the revenue administration's sample invoices. Exports many invoices to Excel. [Try it](https://osmantugraseker35-lab.github.io/e-invoice-checker/?lang=en)

**[Collab Editor](https://github.com/osmantugraseker35-lab/collab-editor)** · TypeScript
An editor where several people write the same text at once. Keep typing offline; everything merges when you reconnect. On your own server there are accounts, per-document read and write permissions and no default size limit. The CRDT is written from scratch and tested with random scenarios. [Try it](https://osmantugraseker35-lab.github.io/collab-editor/?lang=en)

**[Raft Playground](https://github.com/osmantugraseker35-lab/raft-playground)** · TypeScript
A distributed key-value store that agrees through Raft. Acknowledged writes survive a leader crash. Linearizability is checked over thousands of random runs with crashes, broken networks and torn disk writes. In the browser you can break a five-server cluster and rewind it. [Try it](https://osmantugraseker35-lab.github.io/raft-playground/?lang=en)

### More software

**[Cutstock](https://github.com/osmantugraseker35-lab/cut-stock)** · JavaScript, Web Workers
Plans cuts from equal-length bars in the browser. The sample order fits 17 pieces into five bars instead of the six used by first fit decreasing. Print the layout or export the cuts as CSV. [Try it](https://osmantugraseker35-lab.github.io/cut-stock/?v=4)

**[Project Launcher](https://github.com/osmantugraseker35-lab/project-launcher)** · Rust
A small Windows app that downloads and opens my programs from one place. It updates and removes them, and checks the size and SHA-256 of every file it downloads. [Download](https://github.com/osmantugraseker35-lab/project-launcher/releases/latest/download/project-launcher.exe)

**[flowchartmaker](https://github.com/osmantugraseker35-lab/flowchartmaker)** · C#
Flowchart editor. Draw a chart, run it step by step and watch the variables. There are Windows, Linux and Android builds, and it opens Flowgorithm and draw.io files.

**[Structural Merge](https://github.com/osmantugraseker35-lab/structural-merge)** · Rust
A merge tool that resolves git conflicts by the structure of the code instead of its lines, in nine languages. Across 10 open source repositories it resolved 737 of 1,503 files git left in conflict, 630 of them identical to what the human committed that day. [Try it](https://osmantugraseker35-lab.github.io/structural-merge/?lang=en)

**[Regex Doctor](https://github.com/osmantugraseker35-lab/regex-doctor)** · TypeScript
Finds JavaScript regexes that a single string can hang, and writes a fast one proven to match the same way on every input. All 76 exponential regexes it found among 23,704 from popular npm packages really did hang Node. Command line and ESLint rule included. [Try it](https://osmantugraseker35-lab.github.io/regex-doctor/?lang=en)

**[Python Rewind](https://github.com/osmantugraseker35-lab/python-rewind)** · Python
A debugger that records a program line by line and scrubs back and forth in the browser. Click a variable to list every line that changed it; failing pytest tests get a recording too. Recordings are compared against an independent tracer on random programs. [Try it](https://osmantugraseker35-lab.github.io/python-rewind/?lang=en)

**[PG Lock Check](https://github.com/osmantugraseker35-lab/pg-lock-check)** · TypeScript
Runs a Postgres migration in an embedded Postgres, shows which table it closes and until when, and writes a version that does not. Its predictions are tested in CI against real servers from Postgres 14 to 19 through a second connection. [Try it](https://osmantugraseker35-lab.github.io/pg-lock-check/?lang=en)

**[Static Search](https://github.com/osmantugraseker35-lab/static-search)** · TypeScript
Serverless search for static sites that strips Turkish suffixes, so typing "kitaplarımızdan" also finds a page that says "kitabı". On the same queries Pagefind found 85% of the pages and this found 97%. It also searches your own Word, epub and subtitle files. [Try it](https://osmantugraseker35-lab.github.io/static-search/?lang=en)

**[Turkish Lang](https://github.com/osmantugraseker35-lab/turkish-lang)** · Rust
A statically typed programming language with Turkish syntax. The compiler emits WebAssembly and itself runs in the browser. Generated code is tested against an independent interpreter on random programs. [Try it](https://osmantugraseker35-lab.github.io/turkish-lang/?lang=en)

**[Pure Python SQL](https://github.com/osmantugraseker35-lab/pure-python-sql)** · Python
A single-file SQL database written from scratch: B+ tree, write-ahead log, query planner. Tested against SQLite with random queries, and against power cuts with a fake disk that stops at every write. [Try it](https://osmantugraseker35-lab.github.io/pure-python-sql/?lang=en)

**[Webhook Delivery](https://github.com/osmantugraseker35-lab/webhook-delivery)** · Rust
A webhook delivery server: writes each event to disk, signs it, retries while the receiver is down and shows the history in a panel. The panel has user accounts and four roles, and several servers on one machine can share a database. It accepts 12 thousand events a second on a desktop PC. Tests kill the process under load and look for losses.

**[Print Check](https://github.com/osmantugraseker35-lab/print-check)** · TypeScript
Checks STL and 3MF models before 3D printing: thin walls, unsupported areas, open edges, whether it fits the bed. Checks many files in one list. Runs in the browser and the file stays on your computer. [Try it](https://osmantugraseker35-lab.github.io/print-check/?lang=en)

### 3D-printable scale models

Print-ready scale models made with Python and Blender. Unofficial fan projects.

- **Air:** [KAAN](https://github.com/osmantugraseker35-lab/KAAN_3D_Maket) · [Hürkuş](https://github.com/osmantugraseker35-lab/Hurkus_3D_Maket) · [ATAK](https://github.com/osmantugraseker35-lab/ATAK_3D_Maket) · [Gökbey](https://github.com/osmantugraseker35-lab/gokbey3dbaski) · [TB2](https://github.com/osmantugraseker35-lab/TB2_3D_Maket) · [TB3](https://github.com/osmantugraseker35-lab/TB3_3D_Maket) · [Akıncı](https://github.com/osmantugraseker35-lab/Akinci_3D_Maket) · [ANKA](https://github.com/osmantugraseker35-lab/ANKA_3D_Maket) · [Aksungur](https://github.com/osmantugraseker35-lab/Aksungur_3D_Maket)
- **Land:** [Altay](https://github.com/osmantugraseker35-lab/Altay_3D_Maket) · [Fırtına](https://github.com/osmantugraseker35-lab/Firtina_3D_Maket) · [KORKUT](https://github.com/osmantugraseker35-lab/KORKUT_3D_Maket) · [KAPLAN STA](https://github.com/osmantugraseker35-lab/KAPLAN_STA_3D_Maket) · [PARS İzci](https://github.com/osmantugraseker35-lab/Pars_Izci_3D_Maket) · [ZAHA](https://github.com/osmantugraseker35-lab/ZAHA_3D_Maket) · [Kirpi II](https://github.com/osmantugraseker35-lab/Kirpi_II_3D_Maket) · [Ejder Yalçın](https://github.com/osmantugraseker35-lab/Ejder_Yalcin_3D_Maket) · [HİSAR A+](https://github.com/osmantugraseker35-lab/HISAR_A_3D_Maket) · [SİPER](https://github.com/osmantugraseker35-lab/SIPER_3D_Maket) · [Yıldırımhan](https://github.com/osmantugraseker35-lab/yildirimhan3dbaski)
- **Sea:** [TCG Anadolu](https://github.com/osmantugraseker35-lab/TCG_Anadolu_3D_Maket) · [TCG İstanbul](https://github.com/osmantugraseker35-lab/TCG_Istanbul_3D_Maket) · [TCG Pirireis](https://github.com/osmantugraseker35-lab/TCG_Pirireis_3D_Maket) · [TCG Ufuk](https://github.com/osmantugraseker35-lab/TCG_Ufuk_3D_Maket) · [SANCAR SİDA](https://github.com/osmantugraseker35-lab/Sancar_SIDA_3D_Maket)

## Türkçe

**[Bütün programlar ve maketler tek sayfada](https://osmantugraseker35-lab.github.io/?lang=tr)**

### Önce bunlar

**[çizelge](https://github.com/osmantugraseker35-lab/school-timetable)** · Rust, TypeScript
Okulun haftalık ders programını tarayıcıda hazırlar: ilkokul, ortaokul, lise. Dersleri elle taşırsın, çakışma olursa uyarır, istersen düzeltir. Her sınıfın ve öğretmenin programı PNG olarak iner. SAT çözücüsü sıfırdan yazıldı, yanıtları OR-Tools ile karşılaştırılıyor. [Dene](https://osmantugraseker35-lab.github.io/school-timetable/?lang=tr)

**[suret](https://github.com/osmantugraseker35-lab/e-invoice-checker)** · TypeScript
e-Fatura XML'ini tarayıcıda açar, hesabını ve elektronik imzasını denetler. Chrome'un kaldırdığı XSLT için kendi motoru var, GİB'in örnek faturalarında libxslt ile aynı sonucu veriyor. Birden çok faturayı Excel'e aktarır. [Dene](https://osmantugraseker35-lab.github.io/e-invoice-checker/?lang=tr)

**[beraber](https://github.com/osmantugraseker35-lab/collab-editor)** · TypeScript
Birkaç kişinin aynı metni aynı anda yazdığı düzenleyici. Bağlantı kopunca yazmaya devam edilir, geri gelince herkesin yazdığı birleşir. Kendi sunucunda hesap ve belge başına okuma, yazma yetkisi var, varsayılan boyut sınırı yok. Birleştirmeyi yapan CRDT sıfırdan yazıldı, rastgele senaryolarla test ediliyor. [Dene](https://osmantugraseker35-lab.github.io/collab-editor/?lang=tr)

**[çoğunluk](https://github.com/osmantugraseker35-lab/raft-playground)** · TypeScript
Raft ile uzlaşan dağıtık anahtar-değer deposu. Lider çökse de yanıtlanmış yazma kaybolmaz. Çöken sunucu, kopan ağ ve yarım kalan disk yazmasıyla binlerce rastgele senaryoda doğrusallanabilirliği denetleniyor. Tarayıcıda beş sunuculu bir küme bozulup zamanı geri sarılabiliyor. [Dene](https://osmantugraseker35-lab.github.io/raft-playground/?lang=tr)

### Diğer programlar

**[Cutstock](https://github.com/osmantugraseker35-lab/cut-stock)** · JavaScript, Web Workers
Aynı boydaki profillerden hangi parçaları keseceğini tarayıcıda gösterir. Örnek siparişte ilk yerleştirme 6 profil kullanırken Cutstock 17 parçayı 5 profile sığdırır. Planı yazdırabilir veya kesim listesini CSV olarak indirebilirsin. [Dene](https://osmantugraseker35-lab.github.io/cut-stock/?v=4)

**[atölye](https://github.com/osmantugraseker35-lab/project-launcher)** · Rust
Programlarımı tek yerden indirip açan küçük Windows uygulaması. Günceller ve kaldırır, inen dosyanın boyutunu ve SHA-256 özetini denetler. [İndir](https://github.com/osmantugraseker35-lab/project-launcher/releases/latest/download/project-launcher.exe)

**[flowchartmaker](https://github.com/osmantugraseker35-lab/flowchartmaker)** · C#
Akış şeması düzenleyicisi. Şemayı çizip adım adım çalıştırır, değişkenleri gösterir. Windows, Linux ve Android sürümü var, Flowgorithm ve draw.io dosyalarını açar.

**[kaynak](https://github.com/osmantugraseker35-lab/structural-merge)** · Rust
Git çakışmalarını satırlara değil kodun yapısına bakarak çözen birleştirme aracı, dokuz dil tanır. 10 açık kaynak depoda git'in çakışmayla bıraktığı 1.503 dosyanın 737'sini çözdü, 630'u o gün insanın kaydettiğiyle aynı. [Dene](https://osmantugraseker35-lab.github.io/structural-merge/?lang=tr)

**[kördüğüm](https://github.com/osmantugraseker35-lab/regex-doctor)** · TypeScript
Tek bir metinle kilitlenen JavaScript regexlerini bulur, her metinde aynı eşleştiğini kanıtladığı hızlı karşılığını yazar. Popüler npm paketlerinin 23.704 regexinde bulduğu 76 üstel regexin hepsi Node'u gerçekten kilitledi. Komut satırı ve ESLint kuralı var. [Dene](https://osmantugraseker35-lab.github.io/regex-doctor/?lang=tr)

**[gerisar](https://github.com/osmantugraseker35-lab/python-rewind)** · Python
Programı satır satır kaydedip tarayıcıda ileri geri sardıran hata ayıklayıcı. Bir değişkene tıklayınca onu değiştiren bütün satırlar sıralanır, kalan pytest testlerinin kaydını da çıkarır. Kaydı, rastgele programlarda bağımsız bir izleyiciyle karşılaştırılıyor. [Dene](https://osmantugraseker35-lab.github.io/python-rewind/?lang=tr)

**[kilit](https://github.com/osmantugraseker35-lab/pg-lock-check)** · TypeScript
Postgres taşıma dosyasını gömülü bir Postgres'te çalıştırıp hangi tabloyu ne zamana kadar kapattığını gösterir, tabloyu kapatmayan karşılığını yazar. Öngörüleri CI'da Postgres 14'ten 19'a kadar gerçek sunucularda ikinci bir bağlantıyla sınanıyor. [Dene](https://osmantugraseker35-lab.github.io/pg-lock-check/?lang=tr)

**[arabul](https://github.com/osmantugraseker35-lab/static-search)** · TypeScript
Statik siteler için sunucusuz arama. Türkçe ekleri söker, "kitaplarımızdan" yazınca "kitabı" geçen sayfayı da bulur. Aynı sorgularda Pagefind sayfaların %85'ini, arabul %97'sini buldu. Kendi Word, epub ve altyazı dosyalarında da arar. [Dene](https://osmantugraseker35-lab.github.io/static-search/?lang=tr)

**[hece](https://github.com/osmantugraseker35-lab/turkish-lang)** · Rust
Türkçe sözdizimli, statik türlü programlama dili. Derleyicisi WebAssembly üretir ve kendisi de tarayıcıda çalışır. Üretilen kod, rastgele programlarla bağımsız bir yorumlayıcıya karşı test ediliyor. [Dene](https://osmantugraseker35-lab.github.io/turkish-lang/?lang=tr)

**[defter](https://github.com/osmantugraseker35-lab/pure-python-sql)** · Python
Sıfırdan yazılmış tek dosyalık SQL veritabanı: B+ ağacı, işlem günlüğü, sorgu planlayıcı. Rastgele sorgularla SQLite'a karşı, her yazma noktasında kesilen sahte bir diskle de elektrik kesintisine karşı test ediliyor. [Dene](https://osmantugraseker35-lab.github.io/pure-python-sql/?lang=tr)

**[kanca](https://github.com/osmantugraseker35-lab/webhook-delivery)** · Rust
Webhook teslim sunucusu: olayı diske yazar, imzalar, alıcı kapalıysa yeniden dener, geçmişini panelde gösterir. Panelde kullanıcı hesapları ve dört yetki var, aynı makinede birden çok sunucu aynı veritabanını paylaşabilir. Masaüstü bilgisayarda saniyede 12 bin olay kabul ediyor. Testleri süreci yük altında öldürüp kayıp arıyor. `kanca --dene` hazır örneklerle açılır.

**[baski-kontrol](https://github.com/osmantugraseker35-lab/print-check)** · TypeScript
STL ve 3MF modellerini 3D baskıdan önce denetler: ince duvar, desteksiz bölge, açık kenar, tablaya sığma. Birden çok dosyayı bir listede denetler. Tarayıcıda çalışır, dosya bilgisayardan çıkmaz. [Dene](https://osmantugraseker35-lab.github.io/print-check/?lang=tr)

### 3D baskı maketleri

Python ve Blender ile hazırlanan, ölçekli, basılmaya hazır modeller. Resmî değildir, hobi projesidir.

- **Hava:** [KAAN](https://github.com/osmantugraseker35-lab/KAAN_3D_Maket) · [Hürkuş](https://github.com/osmantugraseker35-lab/Hurkus_3D_Maket) · [ATAK](https://github.com/osmantugraseker35-lab/ATAK_3D_Maket) · [Gökbey](https://github.com/osmantugraseker35-lab/gokbey3dbaski) · [TB2](https://github.com/osmantugraseker35-lab/TB2_3D_Maket) · [TB3](https://github.com/osmantugraseker35-lab/TB3_3D_Maket) · [Akıncı](https://github.com/osmantugraseker35-lab/Akinci_3D_Maket) · [ANKA](https://github.com/osmantugraseker35-lab/ANKA_3D_Maket) · [Aksungur](https://github.com/osmantugraseker35-lab/Aksungur_3D_Maket)
- **Kara:** [Altay](https://github.com/osmantugraseker35-lab/Altay_3D_Maket) · [Fırtına](https://github.com/osmantugraseker35-lab/Firtina_3D_Maket) · [KORKUT](https://github.com/osmantugraseker35-lab/KORKUT_3D_Maket) · [KAPLAN STA](https://github.com/osmantugraseker35-lab/KAPLAN_STA_3D_Maket) · [PARS İzci](https://github.com/osmantugraseker35-lab/Pars_Izci_3D_Maket) · [ZAHA](https://github.com/osmantugraseker35-lab/ZAHA_3D_Maket) · [Kirpi II](https://github.com/osmantugraseker35-lab/Kirpi_II_3D_Maket) · [Ejder Yalçın](https://github.com/osmantugraseker35-lab/Ejder_Yalcin_3D_Maket) · [HİSAR A+](https://github.com/osmantugraseker35-lab/HISAR_A_3D_Maket) · [SİPER](https://github.com/osmantugraseker35-lab/SIPER_3D_Maket) · [Yıldırımhan](https://github.com/osmantugraseker35-lab/yildirimhan3dbaski)
- **Deniz:** [TCG Anadolu](https://github.com/osmantugraseker35-lab/TCG_Anadolu_3D_Maket) · [TCG İstanbul](https://github.com/osmantugraseker35-lab/TCG_Istanbul_3D_Maket) · [TCG Pirireis](https://github.com/osmantugraseker35-lab/TCG_Pirireis_3D_Maket) · [TCG Ufuk](https://github.com/osmantugraseker35-lab/TCG_Ufuk_3D_Maket) · [SANCAR SİDA](https://github.com/osmantugraseker35-lab/Sancar_SIDA_3D_Maket)
