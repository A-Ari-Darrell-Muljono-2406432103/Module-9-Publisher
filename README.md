# Understanding Publisher and Message Broker

**a. How much data does the publisher send in one run?**
Dalam satu siklus eksekusi (`cargo run`), program *publisher* mentransmisikan secara eksak 5 buah pesan (*event*) ke *message broker*. Setiap pesan adalah objek dari struktur data `UserCreatedEventMessage` yang telah diserialisasi, yang berisi parameter `user_id` (bernilai 1 hingga 5) dan `user_name` (string yang memuat NPM dan nama).

**b. Why is the URL `amqp://guest:guest@localhost:5672` the same as the subscriber?**
Parameter jaringan wajib identik karena arsitektur *event-driven* mengharuskan *Publisher* dan *Subscriber* melakukan terminasi koneksi TCP pada instans *message broker* yang sama persis. *Publisher* mendistribusikan *event* ke *exchange* di dalam memori *broker* tersebut, dan *Subscriber* melakukan *binding* ke struktur antrean di lokasi memori yang sama. Disparitas konfigurasi akan mendegradasi sistem menjadi terisolasi dan komunikasi *event* akan gagal total.

PHOTO 1:
![Photo1](photo/photo1.png)

PHOTO 2:
![Photo2](photo/photo2.png)

PHOTO 3:
![Photo2](photo/photo3.png)