# Tutorial 7 - Exercise Profiling

## Test Plan untuk /all-student-name

Berikut adalah hasil performance testing menggunakan JMeter untuk endpoint /all-student-name:

![Screenshot 4](image/Screenshot%20(4).png)

![Screenshot 5](image/Screenshot%20(5).png)

![Screenshot 6](image/Screenshot%20(6).png)

![Screenshot command line](image/Screenshot%202026-04-27%20200201.png)

## Test Plan untuk /highest-gpa

Berikut adalah hasil performance testing menggunakan JMeter untuk endpoint /highest-gpa:

![Screenshot 7](image/Screenshot%20(7).png)

![Screenshot 8](image/Screenshot%20(8).png)

![Screenshot 9](image/Screenshot%20(9).png)

![Screenshot 10](image/Screenshot%20(10).png)

## Hasil JMeter via Command Line

### Sebelum Optimasi

Hasil JMeter sebelum dilakukan optimasi kode:

- /all-student (result.jtl)
![Screenshot 11](image/Screenshot%20(11).png)

- /all-student-name (result2.jtl)
![Screenshot 12](image/Screenshot%20(12).png)

- /highest-gpa (result3.jtl)
![Screenshot 13](image/Screenshot%20(13).png)

### Sesudah Optimasi

Hasil JMeter setelah dilakukan optimasi kode:

- /all-student (result_after_1.jtl)
![Screenshot 19](image/Screenshot%20(19).png)

- /all-student-name (result_after_2.jtl)
![Screenshot 20](image/Screenshot%20(20).png)

- /highest-gpa (result_after_3.jtl)
![Screenshot 21](image/Screenshot%20(21).png)

## Perbandingan Hasil dan Kesimpulan

Setelah melakukan profiling dan optimasi, saya menjalankan ulang semua test plan JMeter dan membandingkan hasilnya. Berikut perbandingannya:

| Endpoint | Sebelum (avg ms) | Sesudah (avg ms) | Peningkatan |
|---|---|---|---|
| /all-student | ~52.463 ms | ~11.520 ms | 78% lebih cepat |
| /all-student-name | ~1.414 ms | ~54 ms | 96% lebih cepat |
| /highest-gpa | ~50 ms | ~8 ms | 84% lebih cepat |

Dari hasil di atas, bisa dilihat bahwa ada peningkatan performa yang sangat signifikan di ketiga endpoint. Semua endpoint berhasil mencapai improvement jauh di atas target minimum 20%.

Untuk endpoint /all-student, sebelumnya rata-rata response time-nya sekitar 52 detik per request, yang mana itu sangat lambat. Setelah saya refactor method getAllStudentsWithCourses() dengan menghilangkan N+1 query problem (sebelumnya dia query database satu-satu untuk setiap student), response time turun drastis jadi sekitar 11 detik. Masih lumayan lama sih karena datanya memang banyak, tapi improvement-nya sudah 78%.

Untuk endpoint /all-student-name, sebelumnya rata-rata sekitar 1.4 detik. Setelah saya ganti String concatenation pakai += yang O(n²) jadi StringJoiner yang O(n), response time turun jadi cuma 54ms. Improvement-nya 96%, yang mana itu sangat besar.

Untuk endpoint /highest-gpa, sebelumnya sekitar 50ms karena dia load semua data student ke memory lalu loop satu-satu cari GPA tertinggi. Setelah saya buat query database langsung pakai findTopByOrderByGpaDesc() yang cuma return 1 row, response time turun jadi 8ms. Improvement-nya 84%.

Jadi kesimpulannya, ya memang ada improvement yang sangat jelas dari hasil JMeter. Profiling membantu kita untuk identifikasi bottleneck di kode, dan setelah di-refactor, hasilnya langsung kelihatan dari pengukuran JMeter.

## Refleksi

1. Perbedaan antara performance testing dengan JMeter dan profiling dengan IntelliJ Profiler itu pada dasarnya terletak di perspektifnya. JMeter itu lebih ke pengujian dari sisi luar, yaitu kita mengirim request ke endpoint dan mengukur berapa lama response-nya, throughput-nya berapa, dan apakah ada error. Jadi JMeter memberitahu kita "ada masalah performa" tapi tidak memberitahu di mana masalahnya secara spesifik di kode. Sedangkan IntelliJ Profiler itu menganalisis dari dalam, yaitu dia menunjukkan method mana yang paling banyak memakan CPU time, berapa kali dipanggil, dan di baris kode mana bottleneck-nya. Jadi keduanya saling melengkapi, JMeter untuk deteksi masalah secara general, IntelliJ Profiler untuk pinpoint masalahnya di mana.

2. Proses profiling sangat membantu karena dia menampilkan flame graph dan call tree yang menunjukkan method mana yang paling banyak menghabiskan waktu eksekusi. Misalnya, dari profiling saya bisa lihat bahwa method getAllStudentsWithCourses() menghabiskan waktu yang sangat lama karena ada banyak panggilan ke database secara berulang-ulang (N+1 query). Tanpa profiling, saya mungkin hanya tahu bahwa endpoint /all-student lambat tapi tidak tahu penyebab pastinya. Dengan profiling, saya bisa langsung drill down ke method yang bermasalah dan melihat bahwa masalahnya ada di query database yang tidak efisien.

3. Menurut saya IntelliJ Profiler cukup efektif untuk membantu menganalisis bottleneck di kode. Fitur flame graph dan method list memudahkan kita untuk melihat secara visual method mana yang paling banyak menghabiskan CPU time. Timeline view juga berguna untuk melihat aktivitas thread secara real-time. Namun, perlu diingat bahwa profiler menambahkan sedikit overhead ke aplikasi yang dijalankan, jadi angka-angka yang ditampilkan mungkin tidak 100% akurat dibandingkan production environment. Tapi secara keseluruhan, tool ini sangat berguna untuk menemukan dan memahami bottleneck.

4. Tantangan utama yang saya hadapi adalah pertama, setup environment-nya cukup ribet, terutama karena harus install PostgreSQL, buat database, dan pastikan semua koneksi berjalan dengan benar. Kedua, hasil testing kadang tidak konsisten karena dipengaruhi oleh kondisi hardware saat itu (misalnya kalau ada banyak aplikasi lain yang berjalan). Ketiga, memahami output dari profiler juga butuh waktu karena informasinya cukup banyak dan perlu difilter mana yang relevan. Cara saya mengatasinya adalah dengan menjalankan test beberapa kali untuk mendapatkan hasil yang lebih stabil, dan fokus pada method-method yang memang ada di kode saya, bukan library calls.

5. Manfaat utama dari IntelliJ Profiler adalah kemampuannya untuk menunjukkan secara detail di mana waktu eksekusi dihabiskan. Dengan flame graph, saya bisa langsung melihat proporsi waktu yang digunakan oleh setiap method. Call tree membantu memahami urutan pemanggilan method. Dan yang paling penting, profiler membantu saya mengambil keputusan refactoring yang tepat, karena saya tahu pasti method mana yang perlu dioptimasi, bukan hanya menebak-nebak.

6. Kalau hasil profiling dan JMeter tidak konsisten, yang perlu diingat adalah keduanya mengukur hal yang berbeda. JMeter mengukur end-to-end response time yang mencakup network latency, serialization, dan faktor eksternal lainnya. Sedangkan profiler mengukur CPU time di level method. Jadi bisa saja suatu method terlihat cepat di profiler tapi endpoint-nya lambat di JMeter karena ada bottleneck di layer lain seperti network atau I/O. Dalam situasi seperti ini, saya akan menganalisis kedua hasil tersebut secara komprehensif dan mencari tahu apa yang menyebabkan perbedaan tersebut, apakah itu masalah di kode, database query, atau faktor infrastruktur.

7. Strategi yang saya terapkan dalam optimasi kode setelah menganalisis hasil profiling dan testing adalah: pertama, identifikasi bottleneck utama dari profiler (method dengan CPU time tertinggi). Kedua, analisis penyebab lambatnya method tersebut, apakah karena query yang tidak efisien (seperti N+1 problem), algoritma yang kurang optimal (seperti String concatenation), atau memproses data yang seharusnya bisa didelegasikan ke database. Ketiga, lakukan refactoring secara bertahap, satu method per commit, agar mudah di-track perubahannya. Untuk memastikan perubahan tidak merusak fungsionalitas, saya memastikan bahwa output dari endpoint tetap sama sebelum dan sesudah refactoring. Selain itu, running unit test yang sudah ada juga membantu memverifikasi bahwa behaviour aplikasi tidak berubah.
