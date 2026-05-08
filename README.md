# Airline Ticket Price Random Forest Regression

Saya membangun model random forest regression untuk memprediksi harga tiket pesawat. Awalnya saya membangun model regresi linier, namun dikarenakan R-squared yang cenderung rendah, saya bermigrasi ke metode Random Forest Regression. Saya terlebih dahulu melakukan impor data untuk diperiksa kelengkapannya.

![App Screenshot](images/importdata.png)

Setelah data siap, saya melakukan One Hot Encoding untuk kolom Airline, Source City, Departure Time, Arrival Time, Destination City, dan Class. Saya juga melakukan ordinal encoding untuk kolom Stops.

![App Screenshot](images/encode.png)

Setelah melakukan encode, saya mulai memilih feature yang ingin saya gunakan untuk memprediksi harga, dan membangun model Random Forest Regression.

![App Screenshot](images/model1.png)

Model ini sangat solid jika dilihat dari R-Squarednya, yaitu 0.98. Artinya, variabel yang dipilih mampu menjelaskan 98% variabel dependen (Price). Namun saya harus melihat performa model ini saat training dan test untuk memastikan model ini tidak mengalami overfit.

![App Screenshot](images/performance1.png)

Merujuk pada gambar, model ini memiliki R-Squared sempurna, yaitu 1.00 saat training dan 0.98 saat test. Angka ini memang terlihat bagus, namun R-Squared 1.00 saat training bukan berarti model pintar. Model hanya menghafal jawaban sehingga bisa mendapatkan R-Squared 1.00. Untuk itu, saya menampilkan visualisasi yang berisi feature importances.

![App Screenshot](images/featureimportance1.png)

Dari visualisasi yang terlihat, sangat jelas bahwa hanya terdapat beberapa variabel independen yang sangat signifikan dalam menjelaskan variabel dependen (Price). Untuk itu, saya mengubah feature yang saya gunakan.

![App Screenshot](images/model2.png)

Model ini tidak memiliki R-Squared setinggi model pertama, namun saya harus teliti lebih lanjut. Saya akan lihat performa model ini saat training dan test.

![App Screenshot](images/performance2.png)

Setelah dilihat, model ini lebih sehat jika dibandingkan model pertama. R-Squared 0.95 dan 0.92 menunjukkan bahwa model tidak menghafal jawaban, namun tetap kompeten dalam memprediksi variabel dependen (Price). Saya kemudian memvisualisasikan feature importancenya.

![App Screenshot](images/featureimportance2.png)

Visualisasi tersebut masih menunjukkan ketimpangan yang tinggi antara feature Class dan 2 feature lainnya, yaitu Duration dan Days Left. Ini berarti model hampir sepenuhnya bergantung pada variabel Class untuk memprediksi harga tiket pesawat. Namun hal ini terbilang logis dalam bisnis, dimana kelas penerbangan pasti memiliki jarak harga yang tinggi, diikuti dengan durasi terbang dan jarak antara pembelian tiket pesawat dan hari penerbangan. Terakhir, saya memberi dataset dengan missing values pada kolom Price agar model dapat memprediksi harga tiket pesawat, hasilnya:

![App Screenshot](images/result.png)

Kolom berwarna kuning adalah harga tebakan model. Untuk lebih jelas, soal dapat dilihat pada file 'airline_flights_prediction.csv' dan jawaban model dapat dilihat pada file 'airline_flights_result.xlsx'.