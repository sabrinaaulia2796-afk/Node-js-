# Node logging, Node monitoring, Node perfomance

**1.Node logging**

Logging adalah proses mencatat aktivitas yang terjadi di dalam aplikasi. Dalam node.js, logging digunakan untuk mengetahui apa yang sedang dilakukan aplikasi, menemukan kesalahan, dan memantau kondisi aplikasi, mencatat aktivatas penting aplikasi, dan mengumpulkan data mengenai penggunaan dan perilaku aplikasi. 

**Logging dasar menggunakan console**
node. js menyediakan metode console bawaan untuk melakukan pencatatan aktivitas

 contoh :

       // Basic logging

        console.log('Info message');

        console.error('Error message');

        console.warn('Warning message');

        console.debug('Debug message');

        // Log objects

        const user = { id: 1, name: 'John', roles: ['admin', 'user'] };

        console.log('User object:', user);

        // Table output for arrays or objects

        console.table([
 
          { name: 'John', age: 30, role: 'admin' },
 
          { name: 'Jane', age: 25, role: 'user' },
 
          { name: 'Bob', age: 40, role: 'guest' }
        
        ]);

       // Timing operations

        console.time('operation');

        // Perform some operations...

        for (let i = 0; i < 1000000; i++) {
  
          // Do something

        }

        console.timeEnd('operation'); // Outputs: operation: 4.269ms

        // Grouping related logs

        console.group('User Processing');

        console.log('Loading user data...');

        console.log('Validating user...');

        console.log('Updating user profile...');

        console.groupEnd();

        // Stack trace

        console.trace('Trace message');

Meskipun mudah digunakan, console memiliki beberapa keterbatasan untuk aplikasi yang sudah digunakan secara langsung (production), yaitu: 

-tidak mmepunyai pengaturan tingkat log bawaan untuk menyaring pesan 

-tidak mempunyai pengelolaan dan pergantian file secara otomatis 

tidak memyediakan format terstruktur seperti JSON secara bawaan 

-integritasnya dengan sistem monitoring masih terbatas

selain itu, penggunaan consloe secara berlebihan dapat mempengaruhi kinerja aplikasi karena proses pencatatan tertentu bisa berjalan secara sinkron. 

**Struktur logging**

Adalah teknik pencatatan aktivitas menggunakan format data terstruktur, biasanya JSON, bukan hanya teks biasa.

Manfaatnya : format lebih konsisten dan mudah dibaca mesin, mempermudah pencarian dan penyaringan informasi, mempermudah peggabungan log dari berbagai sistem, menyediakan informasi tambahan atau metadata. 

contoh : 

      {
  
          "timestamp": "2023-11-28T15:24:39.123Z",
  
          "level": "error",
  
          "message": "Failed to connect to database",
  
          "service": "user-service",
  
          "context": {
    
          "requestId": "req-123-456",
    
          "userId": "user-789",
    
          "databaseHost": "db.example.com"

      },
 
      "error": {
   
      "name": "ConnectionError",
    
      "message": "Connection refused",
    
      "stack": "..."
      
      }

  }

**Library logging pada node js** 

pada web W3Schools menjelaskan beberapa library yang bisa menggunakan untuk pencatatan aktivitas 

- winston, library logging yang mendukung berbagai tempat penyimpanan log, seperti file dan console

- Pino, library yang dirancang agar ringan dan mempunyai kinerja tinggi

- Bunyan, library untuk membuat log terstruktur dan menyediakan alat untuk melihat hasil log. 

contoh pada wiston : 

    const winston = require('winston');

    // Create a logger
    
    const logger = winston.createLogger({
  
      level: 'info',
  
      format: winston.format.json(),
  
      defaultMeta: { service: 'user-service' },
  
      transports: [
    
          // Write logs to a file
    
          new winston.transports.File({ filename: 'error.log', level: 'error' }),
   
          new winston.transports.File({ filename: 'combined.log' }),
  
        ],

    });

    // If not in production, also log to the console

    if (process.env.NODE_ENV !== 'production') {
  
        logger.add(new winston.transports.Console({
    
        format: winston.format.simple(),
  
      }));

    }


    // Usage

    logger.log('info', 'Hello distributed log files!');

    logger.info('Hello again distributed logs');

    logger.error('Something went wrong', { additionalInfo: 'error details' });

**Tingkatan logging**

Tingkatan logging digunakan untuk mengelompokkan pesan berdasarkan tingkat kepentingan dan urgensinya. 

-error, kesalahan atau kegagalan yang membutuhkan perhatian

-warn, peringatan mengenai kemungkinan masalah 

-info, informasi mengenai aktivitas aplikasi

-debug, informasi terperinci untuk membantu proses debugging. 

-informasi sangat terperinci mengenai jalannya program. 

Hal yang peru dicatat dalam logging yaitu : 

aktivitas ketika aplikasi dimulai dan dihentikan, aktivitas autentikasi dan otoritas, permintaan dan respons API, operasi database, kesalahan dan pengecualian, penggunaan sumber daya dan kinerja aplikasi, perubahan konfigurasi.

hal yang tidak perlu dicatat: 

kata sandi, token, API key, nomor kartu kredit, informasi pribadi sensitif, cookie, dan kunci enkripsi

**Pengelolaan log** 

*log rotation* , yaitu proses pergnatian file log secara otomatis agar ukuran file tidak terus membesar

*Pencatatan log terpusat* , kalau aplikasinya jalan dibanyak server sekaligus, kumpulkan semua catatan log di satu tempat supaya lebih gampang diperiksa 

*mencari debbuging dengan log* , modul debugmenyediakan cara yang mudah untuk menambahkan catatan pencarian kesalahan (hanya muncul saat dibutuhkan saja) 

**2.Node monitoring** 

memantau kondisi aplikasi node.js dilakukan dengan cara mengumpulkan dan memeriksa data angka serta catatan aktivitas untuk memahami cara kerja sistem. 3 pilar utama pemantauan sistemnya : data angka(metriks), catatan aktivitas(log), dan pelacakan alur(traces)

**pengumpulan metrik aplikasi. 

node.js menggunakan prometheus client untuk mengumpulkan metrik aplikasi, contohnya di bawah ini : 

      const express = require('express');

      const client = require('prom-client');


      // Create a Registry to register the metrics

      const register = new client.Registry();


      // Add a default label which is added to all metrics

      register.setDefaultLabels({
  
      app: 'nodejs-monitoring-demo'

    });


    // Enable collection of default metrics

    client.collectDefaultMetrics({ register });

    // Create a custom metric

    const httpRequestDurationMicroseconds = new client.Histogram({
 
      name: 'http_request_duration_seconds',
  
      help: 'Duration of HTTP requests in seconds',
 
      labelNames: ['method', 'route', 'code'],
  
      buckets: [0.1, 0.3, 0.5, 0.7, 1, 3, 5, 7, 10] // buckets for response time

    });

    const app = express();

    // Custom middleware to track request duration
    
    app.use((req, res, next) => {
      
      const end = httpRequestDurationMicroseconds.startTimer();
      
      res.on('finish', () => {
        
        end({ method: req.method, route: req.path, code: res.statusCode });
  
    });

      });
      
      next();

    });

    // Expose metrics endpoint

    app.get('/metrics', async (req, res) => {
  
      res.set('Content-Type', register.contentType);
  
      res.end(await register.metrics());
  
    });

    // Example route

    app.get('/', (req, res) => {
  
      res.send('Hello, Observability!');

    });

    const PORT = process.env.PORT || 3000;

    app.listen(PORT, () => {
  
        console.log(`Server running on port ${PORT}`);

    });

**metrik yang perlu dipantau**   
