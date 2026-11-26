# Tugas 2 IPSD — Klasifikasi Foto Kulit Mpox

Nama / NIM: Leviana Secilli - 109102500001
            Adhwa Zahra Prasesti - 109102500002
            Salsabila Oktavia Rahmadani - 109102500007
            Marchello Christian - 109102500014

## Video
https://youtu.be/_XG1qnvgyKo

## Dataset
https://www.kaggle.com/datasets/joydippaul/mpox-skin-lesion-dataset-version-20-msld-v20

## Hasil (rata-rata 5 fold)

| Metrik | Dengan augmentasi | Tanpa augmentasi |
|---|---|---|
| Accuracy | 0,495 | 0,412 |
| Precision | 0,472 | 0,342 |
| Recall | 0,495 | 0,412 |
| F1-score | 0,450 | 0,319 |
| ROC-AUC | ... | ... |

## Gambar
![Ukuran gambar] (Satu foto Monkeypox sebelum (224×224) dan sesudah (100×100) diperkecil. Bukti bahwa foto diseragamkan ukurannya)
![Loss fold 1] (Grafik loss pelatihan fold 1 dengan augmentasi. Garis merah adalah loss data latih, garis biru loss data validasi, sumbu x adalah epoch 1-20. Menunjukkan apakah model belajar)
![Confusion matrix fold 1] (Tabel tebakan model fold 1 dengan augmentasi. Baris adalah jawaban asli, kolom adalah tebakan. Angka diagonal adalah tebakan yang benar.)

## Jawaban pertanyaan
1.  Ya, augmentasi membantu. Accuracy rata-rata naik dari 0,41 (tanpa augmentasi) menjadi 0,50 (dengan augmentasi), dan F1-score naik dari sekitar 0,32 menjadi 0,45. Augmentasi menambah jumlah dan variasi foto latih, sehingga model tidak hanya menghafal sedikit foto asli.

2. Kelas yang paling sering salah ditebak adalah Chickenpox dan Measles. Chickenpox hanya benar 3 dari 42 foto, dan 34 di antaranya ditebak sebagai Monkeypox. Measles hanya benar 2 dari 30 foto, dan paling sering tertukar dengan HFMD dan Monkeypox. Cowpox dan Healthy juga banyak ditebak sebagai Monkeypox.

3. Recall Monkeypox dengan augmentasi rata-rata sekitar 0,77, misalnya di fold 1 ada 22 dari 27 foto Monkeypox yang terdeteksi. Tanpa augmentasi recall-nya 0,89, tetapi itu menyesatkan karena model menebak Monkeypox untuk hampir semua foto sehingga accuracy-nya rendah. Recall lebih penting daripada accuracy untuk penyakit menular karena pasien sakit yang tidak terdeteksi bisa menularkan ke orang lain, sedangkan accuracy bisa tampak wajar walaupun banyak kasus yang terlewat.

4. Model masih sering salah karena CNN-nya sangat sederhana (hanya 2 blok konvolusi), gambar diperkecil menjadi 100×100 piksel sehingga detail kulit hilang, dan jumlah foto tiap kelas tidak seimbang, dengan Monkeypox paling banyak sehingga model condong menebaknya. Salah satu cara memperbaikinya adalah memakai transfer learning dari model yang sudah terlatih, misalnya ResNet, atau menambah foto untuk kelas yang jumlahnya sedikit..