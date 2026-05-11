1. Dalam satu kali dijalankan, program publisher akan mengirim data sebesar total seluruh pesan yang dipublish ke message broker. Misalnya, jika program mengirim 5 pesan dengan ukuran masing-masing sekitar 100 byte, maka total data yang dikirim kira-kira 500 byte ditambah sedikit overhead dari protokol AMQP.

2. URL amqp://guest:guest@localhost:5672 yang sama pada publisher dan subscriber berarti keduanya terhubung ke message broker AMQP yang sama. Dengan demikian, publisher dapat mengirim pesan ke broker dan subscriber dapat menerima pesan dari broker tersebut melalui server yang sama.

3. 
![RabbitMQ](/images/image1.png)

4. 
![RabbitMQ](/images/image2.png)
![Publisher](/images/image3.png)

5. 
![](/images/image4.png)

6.
![Publisher](/images/image5.png)