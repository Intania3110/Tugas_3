Nama : Intania Mustofa  
No. Presensi : 145  
Keterangan : Tugas Week 3 Case Analysis  
GEO Accession : GSE18090

### A. Pendahuluan

<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Penyakit Demam Berdarah Dengue (DBD) yang disebabkan oleh virus Dengue
merupakan salah satu masalah kesehatan masyarakat utama di berbagai wilayah tropis dan
subtropis. Infeksi virus ini dapat bermanifestasi dari spektrum yang ringan, yaitu <i>Dengue
Fever</i> (DF), hingga kondisi klinis yang mengancam jiwa seperti <i>Dengue Hemorrhagic
Fever</i> (DHF). Memahami respons imun inang pada tingkat molekuler khususnya melalui
profil ekspresi gen pada <i>Peripheral Blood Mononuclear Cells</i> (PBMC) sangat penting
untuk mengungkap patogenesis penyakit ini. Laporan ini bertujuan untuk menganalisis
data <i>microarray</i> dari dataset GSE18090 guna mengidentifikasi <i>Differentially Expressed
Genes</i> (DEGs) antara pasien terinfeksi Dengue dan individu sehat (kontrol). Hasil analisis
ini diharapkan dapat memberikan wawasan mengenai jalur biologis yang terpengaruh
selama masa infeksi, yang secara potensial dapat menjadi target strategis dalam
pengembangan dan desain vaksin Dengue yang lebih efektif.
</p>

### B. Metode

<p>
Analisis bioinformatika pada modul ini dilakukan menggunakan perangkat lunak
komputasi R dengan tahapan sebagai berikut:
</p>

- Pengambilan Data: Data ekspresi gen mentah (dataset GSE18090, <i>platform</i> GPL570)
diunduh secara otomatis dari basis data NCBI <i>Gene Expression Omnibus</i> (GEO)
menggunakan paket GEOquery.
- Preprocessing Data: Melakukan kontrol kualitas dan evaluasi data, dilanjutkan dengan
transformasi log2 untuk memastikan distribusi data menjadi normal dan optimal untuk
analisis lanjutan.
- Analisis Statistik: Menggunakan paket limma untuk memodelkan data ke dalam
matriks desain. Sampel dipisahkan menjadi dua kelompok utama untuk dibandingkan:
kelompok infeksi (gabungan sampel <i>Dengue Fever</i>/DF dan <i>Dengue Hemorrhagic
Fever</i>/DHF) versus kelompok kontrol (sampel <i>Non-Dengue</i>/ND). Signifikansi
<i>Differentially Expressed Genes</i> (DEGs) dievaluasi menggunakan <i>p-value</i> dan <i>Log Fold
Change</i> (LogFC).
- Analisis Pengayaan Fungsional (<i>Enrichment Analysis</i>): Melakukan analisis <i>Gene
Ontology</i> (GO) khusus pada kategori <i>Biological Process</i> dan analisis <i>KEGG Pathway</i> menggunakan paket clusterProfiler. Tahapan ini diawali dengan mengonversi simbol
gen menjadi Entrez ID melalui anotasi <i>database</i> org.Hs.eg.db.

### C. Hasil dan Interpretasi

<img width="984" src="https://raw.githubusercontent.com/Intania3110/Tugas_3/main/volcano_map.png">

<p align="center">Gambar 1. Volcano Plot (Dengue vs Control)</p>

<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Gambar 1 menunjukkan perbandingan ekspresi gen antara kelompok Dengue (DF dan DHF) dan kontrol (Non-Dengue/ND). Sumbu X merepresentasikan Log2 Fold Change (LogFC), sedangkan sumbu Y menunjukkan −Log10 P-value sebagai indikator signifikansi statistik. Gen yang mengalami penurunan ekspresi signifikan (down-regulated) ditampilkan berwarna biru, sementara gen dengan peningkatan ekspresi signifikan (up- regulated) berwarna merah, dan gen tidak signifikan berwarna abu-abu. Hasilnya memperlihatkan bahwa gen yang mengalami down-regulation lebih dominan dibandingkan up-regulation pada infeksi Dengue, dengan beberapa gen menunjukkan tingkat signifikansi sangat tinggi dan perubahan ekspresi yang ekstrem.
</p>

<img width="984" src="https://raw.githubusercontent.com/Intania3110/Tugas_3/main/heatmap.png">

<p align="center">Gambar 2. Heatmap TOP 50 Genes</p>

<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Gambar 2 menampilkan pola ekspresi relatif dari 50 gen paling signifikan. Baris merepresentasikan gen dan kolom merepresentasikan sampel individu. Warna merah menunjukkan ekspresi tinggi, biru rendah, dan kuning/krem netral. Sampel ND
terkelompok terpisah dari DF dan DHF berdasarkan analisis klaster hierarkis, menandakan
perbedaan profil ekspresi gen yang jelas antara individu terinfeksi dan sehat. Pola ini
mengonfirmasi adanya perubahan regulasi gen yang signifikan akibat infeksi Dengue.</p>

<img width="984" src="https://raw.githubusercontent.com/Intania3110/Tugas_3/main/Gene_Ontology.png">

<p align="center">Gambar 3. TOP 10 GO  Biological Process</p>

<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Gambar 3 memperlihatkan 10 proses biologis yang paling diperkaya berdasarkan
DEGs. Parameter yang ditampilkan meliputi GeneRatio, jumlah gen (Count), dan nilai
p.adjust. Proses yang paling menonjol adalah chromosome segregation, diikuti regulasi
metabolisme DNA dan pembelahan inti. Dominannya proses terkait siklus sel dan
segregasi kromosom menunjukkan bahwa infeksi Dengue secara signifikan memengaruhi
regulasi siklus sel dan stabilitas genom pada sel PBMC.</p>

<img width="984" src="https://raw.githubusercontent.com/Intania3110/Tugas_3/main/KEGG_Pathways.png">

<p align="center">Gambar 4. TOP 10 KEGG Pathways</p>

<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Gambar 4 menunjukkan 10 jalur paling diperkaya, dengan MAPK signaling
pathway sebagai jalur paling dominan berdasarkan GeneRatio dan jumlah gen. Jalur
signifikan lain mencakup protein processing in endoplasmic reticulum dan cell cycle.
Keterlibatan jalur MAPK mengindikasikan perannya dalam respons inflamasi, proliferasi,
dan modulasi imun selama infeksi Dengue, sehingga berpotensi menjadi target terapi.</p>

### D. Kesimpulan

<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Analisis bioinformatika terhadap dataset GSE18090 berhasil mengidentifikasi
perubahan ekspresi gen yang signifikan pada PBMC pasien dengue dibandingkan individu
sehat. Secara keseluruhan, infeksi virus dengue menyebabkan gangguan besar pada
regulasi siklus sel, integritas genomik, serta mekanisme pensinyalan seluler, terutama
melalui jalur MAPK signaling pathway yang merupakan jalur paling dominan dengan
keterlibatan lebih dari 100 gen. Proses biologis terkait segregasi kromosom dan
pembelahan sel juga terganggu secara signifikan, yang mengindikasikan bahwa virus
dengue secara aktif memanipulasi mekanisme seluler inang untuk memfasilitasi replikasi
dan penyebaran infeksi. Temuan-temuan dapat menjadi rujukan bagi pengembangan strategi vaksin maupun terapi dengue yang lebih efektif di masa mendatang, khususnya
yang menargetkan jalur MAPK dan proses regulasi siklus sel yang terganggu selama
infeksi.</p>
