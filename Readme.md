1. Dalam satu kali dijalankan, program publisher akan mengirim data sebesar total seluruh pesan yang dipublish ke message broker. Misalnya, jika program mengirim 5 pesan dengan ukuran masing-masing sekitar 100 byte, maka total data yang dikirim kira-kira 500 byte ditambah sedikit overhead dari protokol AMQP.

2. URL amqp://guest:guest@localhost:5672 yang sama pada publisher dan subscriber berarti keduanya terhubung ke message broker AMQP yang sama. Dengan demikian, publisher dapat mengirim pesan ke broker dan subscriber dapat menerima pesan dari broker tersebut melalui server yang sama.

3. 
![RabbitMQ](/images/image1.png)

4. 
![RabbitMQ](/images/image2.png)
![Publisher](/images/image3.png)

Saat subscriber dijalankan, subscriber membuat koneksi ke RabbitMQ dan menunggu message dari broker. Ketika publisher dijalankan menggunakan cargo run, publisher mengirimkan 5 event ke RabbitMQ, kemudian event tersebut diteruskan dan diproses oleh subscriber sehingga pesan muncul pada console subscriber.

5. 
![](/images/image4.png)

Spike pada chart RabbitMQ terjadi karena publisher mengirim banyak message ke broker dalam waktu singkat saat cargo run dijalankan. Setiap kali publisher dijalankan, RabbitMQ menerima lonjakan aktivitas publish dan delivery sehingga grafik message rate meningkat secara tiba-tiba sebelum kembali turun setelah seluruh pesan diproses oleh subscriber.

6. 
![Publisher](/images/image5.png)

Nilai maksimum queue menjadi 15 karena pada saat pengujian, jumlah pesan yang dikirim publisher dalam waktu singkat hanya sempat menumpuk sebanyak 15 sebelum subscriber mulai memproses dan mengurangi antrean tersebut. Jumlah ini dapat berbeda pada setiap mesin tergantung kecepatan komputer, jumlah subscriber yang aktif, timing saat menjalankan cargo run, serta seberapa cepat RabbitMQ dan subscriber memproses pesan yang masuk.

7. 
![Subscriber](/images/image6.png)
![Publisher](/images/image7.png)

Ini terjadi karena setiap subscriber membuat koneksi dan channel sendiri ke RabbitMQ, jadi saat kita membuka banyak console subscriber lalu publisher spam message, jumlah Connections, Channels, dan traffic message langsung naik
