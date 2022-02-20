
<div dir="rtl">

### آپدیت اولیه

در ابتدای امر که سرور رو تحویل گرفتیم و پسورد سرور را (هم یوزر روت و هم یوزر ubuntu) عوض کردیم، بهتره که یک upgarde انجام بشه تا نرم افزارهایی که روی سیستم نصب شدند، به جدیدترین (و پایدارترین) نسخه خودشون آپگرید بشن.
برای انجام اینکار، بعد از گرفتن مشخصات سرور و ssh زدن به اون، دستورات زیر رو بزنید:

تغییر پسورد با دستور زیر انجام میشود:

</div>

`passwd`

<div dir="rtl">

که پسورد یوزر شما را عوض میکند.
پسورد یوزر روت هم باید تغییر کند:

</div>

```bash
sudo su -
passwd
```

<div dir="rtl">

انجام آپگرید:

</div>

```bash
sudo su - # change user to root
apt update
apt upgrade -y
reboot
```
<div dir="rtl">

علت اینکه در آخرکار `reboot` کردیم، این است که در هنگام آپگرید، کرنل هم آپدیت میشود. برای تغییر کرنل سیستم و اعمال فیچرهای جدید آن، باید سیستم دوباره راه اندازی شود.

<hr>

###  نصب Nginx
نسخه نرم افزار nginx که در ریپوزیتوری رسمی دیستروی ubuntu قرار دارد، `1.14` است که برای کار ما مفید نیست. لذا باید ابتدا ریپوزیتوری رسمی nginx را به `apt` اضافه کنیم تا بتوانیم نسخه جدیدتری را بگیریم. 

با توجه به [گفته خود سایت](https://www.nginx.com/resources/wiki/start/topics/tutorials/install/) سازنده، ریپوزیتوری را اینگونه اضافه میکنیم:
</div>


```bash
echo "deb https://nginx.org/packages/ubuntu/ $(cat /etc/os-release  | grep UBUNTU_CODENAME | cut -d '=' -f2) nginx" > \
 /etc/apt/sources.list.d/nginx.list

apt-key adv --keyserver keyserver.ubuntu.com --recv-keys ABF5BD827BD9BF62

apt update
apt install nginx

systemctl start nginx
systemctl enable nginx
```

<div dir="rtl">

توضیح هر خط:

خط اول: ما ریپوزیتوری nginx را به سیستم اضافه میکنیم تا بتوانیم ورژن های جدید را دریافت کنیم.

خط دوم: هر پکیج داخل ریپوزیتوری، با یک عبارت خاصی امضا شده و به این معناست که معتبر است. برای آنکه سیستم ما بتواند این پکیج ها را معتبر تلقی کند، باید کلید عمومی ریپوزیتوری nginx را به سیستم اضافه کنیم.

خط سوم: یک بار دیگر کش apt را بروزرسانی میکنیم تا برنامه های ریپوزیتوری جدید را نیز ایندکس کند.

خط چهارم: نرم افزار nginx را نصب میکنیم.

خط پنجم: سرویس nginx را استارت میکنیم تا شروع به کار کند.

خط ششم: سرویس nginx را enable میکنیم تا در صورت خاموشی برای سرور، سیستم در هنگام بوت، این نرم افزار را اجرا بکند (به صورت اتوماتیک).


------------

البته [این روش](https://www.nginx.com/resources/wiki/start/topics/tutorials/install/#ubuntu-ppa) برای دیسترو اوبونتو مناسبتر است.

<hr>

### ساخت SSL certificate

طبق داکیومنت پروژه، ما باید دو دامنه را روی سرور انجین ایکس میزبانی کنیم: 

</div>

- https://google.com
- https://yahoo.com

<div dir="rtl">
ابتدا برای این دو، گواهی SSL بگیریم تا ارتباط بین سایت و کاربر، رمزنگاری شود.

نحوه کار SSL به این صورت است که فایل certificate همانند کلید عمومی عمل میکند. دیتایی که از سمت کاربر ارسال میشود، با کلید عمومی رمز شده است و فقط از طریق کلید خصوصی (که در سرور موجود است) قابل رمزگشایی است. در ادامه، دیتایی که به عنوان response برای کاربر ارسال میشود، با کلید خصوصی رمز میشود و به کمک کلید عمومی در هنگام رسیدن دیتا به دست کاربر، رمزگشایی میشود.

برای ساخت یک گواهی valid که مرورگر آن را معتبر قلمداد کند، باید از authority هایی که در اینترنت هستند کمک بگیرید (با هزینه یا رایگان). گواهی‌ای که ما در اینجا میسازیم،‌ معتبر نیست و به ما در هنگام استفاده ارور میدهد.

- هدف در اینجا یادگیری است.

برای ساخت گواهی از ابزار OpenSSL استفاده میکنیم. برای ساخت گواهی برای google.com:

</div>

```bash
openssl req \ 
 -newkey rsa:2048 \ 
 -nodes \ 
 -keyout google-key.pem \ 
 -x509 \ 
 -days 365 \ 
 -out google-crt.pem
```

<div dir="rtl">

توضیح: 

- از ابزار openssl میخواهیم یک cert request بگیریم. چون قصد استفاده از x509 داریم، باید از این ساب کامند به عنوان پیشنیاز استفاده کنیم.
- که الگوریتم رمزنگاری آن rsa و 2048 بیتی است (که سختتر بتوان هش آن را شکست).
- عبارت nodes به این منظور استفاده میشود که هنگام استفاده وبسرور از فایل privatekey، نیاز به پسورد نداشته باشد (جهت باز کردن کلید).
- با سوییچ keyout ما نام فایل کلید خصوصی را مشخص میکنیم.
- "X.509" یک استاندارد زیرساخت کلید عمومی است که SSL و TLS برای مدیریت کلید و گواهی خود به آن پایبند هستند. ما می خواهیم یک گواهی X.509 جدید ایجاد کنیم، بنابراین از این ساب کامند استفاده می کنیم. در واقع با زدن این ساب کامند، اعلام میکنیم به openssl که قصد ساخت گواهی خود امضا (self-signed certificate) را داریم.
- مدت زمان اعتبار این گواهی (که 365 روز است).
- با سوییچ out، نام فایل certificate را مشخص میکنیم.


ممکن است توضیحات من درست نباشد. پس عین عبارت انگلیسی را می‌آورم تا ابهامات را رفع کند.

</div>

> -   **openssl**: This is the basic command line tool for creating and managing OpenSSL certificates, keys, and other files.
> -   **req**: This subcommand specifies that we want to use X.509 certificate signing request (CSR) management. The “X.509” is a public
> key infrastructure standard that SSL and TLS adheres to for its key
> and certificate management. We want to create a new X.509 cert, so we
> are using this subcommand.
> -   **-x509**: This further modifies the previous subcommand by telling the utility that we want to make a self-signed certificate
> instead of generating a certificate signing request, as would normally
> happen.
> -   **-nodes**: This tells OpenSSL to skip the option to secure our certificate with a passphrase. We need Apache to be able to read the
> file, without user intervention, when the server starts up. A
> passphrase would prevent this from happening because we would have to
> enter it after every restart.
> -   **-days 365**: This option sets the length of time that the certificate will be considered valid. We set it for one year here.
> -   **-newkey rsa:2048**: This specifies that we want to generate a new certificate and a new key at the same time. We did not create the
> key that is required to sign the certificate in a previous step, so we
> need to create it along with the certificate. The  `rsa:2048`  portion
> tells it to make an RSA key that is 2048 bits long.
> -   **-keyout**: This line tells OpenSSL where to place the generated private key file that we are creating.
> -   **-out**: This tells OpenSSL where to place the certificate that we are creating.

<div dir="rtl">

از شما میخواهد تا موارد موردنیاز را کامل کنید:

</div>

```
Country Name (2 letter code) [AU]:IR
State or Province Name (full name) [Some-State]:Tehran
Locality Name (eg, city) []:Tehran
Organization Name (eg, company) [Internet Widgits Pty Ltd]:Chellekhouneh
Organizational Unit Name (eg, section) []:sistan
Common Name (e.g. server FQDN or YOUR name) []:google.com
Email Address []:info@google.com
```

<div dir="rtl">

همین پروسه را برای yahoo.com هم باید انجام دهیم:

</div>

```bash
openssl req -newkey rsa:2048 -nodes -keyout yahoo-key.pem -x509 -days 365 -out yahoo-crt.pem
```

<div dir="rtl">

از شما میخواهد تا موارد موردنیاز را کامل کنید:

</div>

```
Country Name (2 letter code) [AU]:IR
State or Province Name (full name) [Some-State]:Tehran
Locality Name (eg, city) []:Tehran
Organization Name (eg, company) [Internet Widgits Pty Ltd]:Chellekhouneh
Organizational Unit Name (eg, section) []:sistan
Common Name (e.g. server FQDN or YOUR name) []:yahoo.com
Email Address []:info@google.com
```

<div dir="rtl">

بعد از اجرای دستورهای بالا، به شما ۴ فایل تحویل داده می‌شود:

</div>

```bash
yahoo-key.pem
yahoo-crt.pem
google-crt.pem
google-key.pem
```

<hr>

- https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-apache-in-ubuntu-16-04

- https://www.baeldung.com/openssl-self-signed-cert

- https://linuxize.com/post/creating-a-self-signed-ssl-certificate/

- https://stackoverflow.com/questions/10175812/how-to-generate-a-self-signed-ssl-certificate-using-openssl?rq=1

Why Self-Signed Certificate is Invalid?

- https://stackoverflow.com/a/38037133

<hr>
<div dir="rtl">

این فایل ها را به مسیر زیر منتقل کنید:

</div>

```bash
mkdir -p /etc/nginx/certs
mv yahoo-key.pem yahoo-crt.pem google-crt.pem google-key.pem /etc/nginx/certs
```

<br><br><hr>
<div dir="rtl">

### نوشتن config برای nginx

نوبت به نوشتن کانفیگ nginx میرسد. به مسیر زیر بروید و اولین فایل کانفیگ را بسازید:

</div>

```bash
cd /etc/nginx/conf.d
touch google.com.conf
```
<div dir="rtl">

توضیح: کانفیگ های nginx را در دایرکتوری بالا قرار میدهیم تا nginx به آنها دسترسی داشته باشد (البته میشود در جاهای دیگر نیز قرار داد. اما توصیه نمیشود).
هر فایل کانفیگ نیز با پسوند config مشخص شده است.

محتوای درونی فایل `google.com.conf`:

</div>

```
server {
        listen  80;
        server_name     google.com;
   
        location / {
                return 302 https://$host$request_uri;
        }
}

server {

        listen          443 ssl;
        server_name     google.com;

        ssl_certificate /etc/nginx/certs/google-crt.pem;
        ssl_certificate_key /etc/nginx/certs/google-key.pem;
        
        ssl_protocols   TLSv1.1 TLSv1.2 TLSv1.3;
        ssl_ciphers     HIGH:!aNULL:!MD5;
        
        error_log       /var/log/nginx/google.com_error.log;
        access_log      /var/log/nginx/google.com_access.log;

        location / {
                root    /var/www/google.com;
                index   index.html;
        }

        location /phonebook {
                
                error_log /var/log/nginx/google_phonebook_error.log;
                access_log /var/log/nginx/google_phonebook_access.log;
                
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Proto "https";
                proxy_pass http://192.168.0.11:18080/;
        }
}
```

<div dir="rtl">

توضیح:

کانفیگ نوشتن برای انجین ایکس همانند کدنویسی با زبان c است. که شما باید همان ساختار را رعایت کنید.
از این رو برای ساختن کانفیگ جدید از عبارت server استفاده میکنیم.
در آن مشخص میکنیم که میخواهیم روی پورت 80 به ریکوئست ها گوش دهیم و هرکدام که با عبارت مشخص شده جلوی `server_name` مقارن بود، برای مدیریت در این کانفیگ پردازش شود.

پس از آن گفتیم که وقتی آدرس / یعنی google.com فراخوانی شد، آن را با استتوس کد 302 به آدرس https://google.com منتقل کند.

- استتوس کد 302 به این معناست که آدرس مورد نظر شما به صورت موقتی به آدرس دیگری منتقل شده است.

و این بلاک را میبندیم. هنگامی که میگوییم سایت را به https منتقل کن، یعنی باید روی پورت 443 به جای 80 درخواستها مدیریت شوند.
پس یک بلاک server جدید باز میکنیم و میگوییم روی پورت 443 به درخواست ها گوش بده و تنظیمات ssl را نیز روی آن اعمال کن.

و آدرس certificate و privatekey مربوط به دامنه google.com را داده ایم.

- سعی شود آدرس دهی برای SSL به صورت کامل انجام شود تا از بروز مشکلات احتمالی جلوگیری شود.

پروتکل های TLS را نیز مشخص میکنیم (البته در حال حاضر دستگاه های معدودی باقی مانده اند که از TLSv1.1 و قدیمیتر استفاده کنند).

عبارت ssl_ciphers هم برای مشخص کردن رمزهای فعال است (اینکه چه حالاتی را میتوان به آن داد، در داکیومنت nginx نوشته شده. ولی تمام این cipherها باید برای openssl قابل درک باشند)

با پارامتر های access_log و error_log میتوان لاگهای مربوط به این دامنه (و کانفیگ) را از جریان اصلی جدا کرد. برای مثال ما در این کانفیگ آن را جدا کرده‌ایم.

وقتی بخواهیم دستور بدهیم که اگر کاربر آدرس سایت را به صورت تنها زد،‌این کارها را انجام بده، از `location /` استفاده میکنیم.
در داکیومنت نوشته شده بود که با صدا زدن دامنه سایت، باید یک صفحه استاتیک به ما نشان داده شود. به همین دلیل ما فایلی را در آدرس زیر ساخته ایم  تا آن را نمایش دهد:

</div>

```
        location / {
                root    /var/www/google.com;
                index   index.html;
        }
```

```bash
mkdir -p /var/www/google.com
cd /var/www/google.com
touch index.html
```
<div dir="rtl">

محتوای فایل index.html:

</div>

```html
<html>
        <head>
                <title>
                        Chellekhouneh | Sistan Team
                </title>
        </head>
        <body>
                <br>
                <br>
                <br>
                <br>
                <br>
                <h1>
                        <center>
                                Hello! Welcome To Our Google :D
                        </center>
                </h1>
                <hr>
                <h4>
                        <center>
                                ChelleKhoune | Sistan Team
                        </center>
                </h4>
                <br>
                <h6>
                        <center>
                                1400 | 2022
                        </center>
                </h6>
        </body>
</html>
```

<div dir="rtl">

و ایندکس مسیر را با `index` مشخص میکنیم.

در بخش دیگری از داکیومنت گفته شده بود که در صورتیکه کاربر، مسیر زیر را صدا زد، باید با Rest API نوشته شده توسط تیم تعامل کند.
تنظیمی که در nginx داریم، مشابه زیر است.

برای بررسی راحتتر ارتباطات در این بخش (و عیب یابی سریعتر)، لاگ های این قسمت را نیز جدا میکنیم.

در اینجا nginx به عنوان یک واسطه عمل میکند. برنامه rest روی یک سرور دیگر در شبکه پرایوت  اجرا شده و به وسیله nginx آن را برای دسترس همگان قرار داده ایم.
در اینجا برای واسطه قرار دادن nginx از proxy_pass استفاده میکنیم.

چند header مربوط به proxy را نیز ست میکنیم تا اگر در برنامه Rest نیاز به بررسی بود، به راحتی صورت گیرد.

</div>

```
        location /phonebook {
                
                error_log /var/log/nginx/google_phonebook_error.log;
                access_log /var/log/nginx/google_phonebook_access.log;
                
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Proto "https";
                proxy_pass http://192.168.0.11:18080/;
        }
```

<div dir="rtl">

پس از ذخیره فایل کانفیگ، باید آن را به nginx معرفی کنیم. این کار را به دو طریق می توان انجام داد:

- با reload کردن nginx
- با restart کردن nginx

تفاوت این دو در چیست؟

هنگامی که شما reload کنید، ابتدا تنظیمات جدید بررسی میشوند و اگر مشکلی باشد، به شما ارور میدهد (این در حالی است که سیستم در حال کار است و به فعالیت آن خدشه ای وارد نمیشود. اما با restart کردن، کل پراسس kill شده و همه چیز از نو اجرا میشود. اگر کانفیگی که شما به سیستم اضافه کرده اید، دارای اشکال باشد، سیستم حین اجرا ارور میدهد و حتی اجرا هم نمیشود. 

نکته دیگر اینکه: reload کردن باعث میشود که فقط کانفیگ سیستم دوباره لود شود و پراسس های درحال اجرا تغییر نکنند.

پس راه درست، reload کردن آن است که با دستور زیر انجام میشود:

</div>

```bash
nginx -t # for config test
nginx -s reload # for reload
```

```
root@prj1-nginx:/etc/nginx/conf.d# nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
root@prj1-nginx:/etc/nginx/conf.d# nginx -s reload
root@prj1-nginx:/etc/nginx/conf.d# 
```

<div dir="rtl">

دستور اولی که در خط بالا گفته ایم، کانفیگ را تست میکند و اگر مشکل داشته باشد ارور میدهد. بهتر است که پس از هربار ادیت فایل های کانفیگ، این دستور را بزنید تا تست شود.

به سراغ کانفیگ دوم یعنی yahoo.com میرویم. در داکیومنت گفته شده که کاربر با زدن این آدرس، باید با یک سایت وردپرسی مواجه شود. از آنجایی که وردپرس برای اجرا نیاز به mysql دارد و ارتباط با این ابزار هم از سرور rest امکان پذیر است، پس باید وردپرس را روی سرور rest اجرا کرده و به صورت proxy_pass از nginx با آن تماس بگیریم. 

کانفیگ ما به این صورت است:

</div>

```bash
touch /etc/nginx/conf.d/yahoo.com.conf
vim /etc/nginx/conf.d/yahoo.com.conf
```

/etc/nginx/conf.d/yahoo.com.conf:
```
server {
    listen   *:80;
    server_name  yahoo.com;

    location / {
        return 302 https://$host$request_uri;
    }
}

server {
        listen          443 ssl;
        server_name     yahoo.com;


        error_log       /var/log/nginx/yahoo.com_error.log;
        access_log      /var/log/nginx/yahoo.com_access.log;

        client_max_body_size 100M;

        ssl_certificate /etc/nginx/certs/yahoo.com.crt;
        ssl_certificate_key /etc/nginx/certs/yahoo.com.key;

        ssl_protocols   TLSv1.1 TLSv1.2 TLSv1.3;
        ssl_ciphers     HIGH:!aNULL:!MD5;


    index index.php;

    location / {
        try_files $uri @apache;
    }

    location ~ ^/\.user\.ini {
        deny all;
    }
   location ~*  \.(svg|svgz)$ {
        types {}
        default_type image/svg+xml;
    }

    location = /favicon.ico {
        log_not_found off;
        access_log off;
    }

    location = /robots.txt {
        allow all;
        log_not_found off;
        access_log off;
    }

    location @apache {
        proxy_set_header X-Real-IP  $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Host $host;
        proxy_pass http://192.168.0.11:8081;
    }

    location ~[^?]*/$ {
        proxy_set_header X-Real-IP  $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Host $host;
        proxy_pass http://192.168.0.11:8081;
    }
    location ~ \.php$ {
        proxy_set_header X-Real-IP  $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Host $host;
        proxy_pass http://192.168.0.11:8081;
    }

    location ~/\. {
        deny all;
        access_log off;
        log_not_found off;
    }
}

```

<div dir="rtl">

با کانفیگ google.com یک تفاوت ریز دارد: متغیری داریم به اسم

</div>

`client_max_body_size`

<div dir="rtl">

چرا؟

ممکن است در هنگام کار با وردپرس، بخواهند روی آن فایلی را آپلود کنند. ما با این متغیر، سقف مجاز آپلود را افزایش میدهیم تا این امر راحتتر صورت پذیرد.

در کانفیگ قبلی، ما فقط در آدرس phonebook/ با proxy_pass کار میکردیم اما در اینجا تمام درخواست ها را به سمت وردپرس میفرستیم و با nginx کار خاصی انجام نمیدهیم.
البته یک سری تنظیمات دیگر هم تعبیه شده که مربوط به خود وردپرس است و نویسنده فقط کپی کرده است.

سرتیفیکیت های متناظر yahoo را برای این کانفیگ قرار میدهیم و در نهایت nginx را reload میکنیم.

</div>

```bash
nginx -t
nginx -s reload
```

- _How To install Wordpress?_

https://www.cloudbooklet.com/install-wordpress-with-nginx-reverse-proxy-to-apache-on-ubuntu-18-04-google-cloud/


<div dir="rtl">

سوال پیش می‌آید که چگونه میتوانیم نتیجه کارها را ببینیم. ما که واقعا روی گوگل و یاهو کار نکرده ایم؟

در LPIC1 خوانده بودیم که هربار ما میخواهیم یک سایت یا آدرس را صدا بزنیم، ابتدا باید آیپی آن را پیدا کنیم تا بتوانیم متصل شویم. در هنگام پیدا کردن آیپی، دو فایل بررسی میشوند (به ترتیب اولویت):

</div>

- `/etc/hosts`
- `/etc/resolv.conf`

<div dir="rtl">

و اگر آیپی آدرس مورد نظر ما در فایل hosts باشد، همان را برای ما صدا میزند و به سراغ DNS نمیرود.

از همین نکته استفاده میکنیم و آیپی سرور nginx را برابر با آدرس های google.com , yahoo.com قرار میدهیم:

</div>

```bash
vim /etc/hosts
```

```
188.121.122.228 google.com yahoo.com
```

<div dir="rtl">

اکنون میتوان با صدا زدن دامنه ها، محتوای مورد نظر را مشاهده کرد.

</div>

<div dir="rtl">
<hr>

### نصب و تنظیمات لازم برای فایروال IPTABLES

برای جلوگیری از ورودهای غیر مجاز و خرابکاری، از ابزار iptables استفاده میکنیم. شروع کار با نصب آن است:

</div>

```bash
apt update
apt install -y iptables iptables-persistent
```

<div dir="rtl">

از شما اجازه میگیرد که دو فایل در آدرس زیر بسازد. تا در هنگام ذخیره کردن rule ها، آن ها را در آنجا ثبت کند.

</div>

`/etc/iptables/rules.v4 => for ipv4`

`/etc/iptables/rules.v6 => for ipv6`

<div dir="rtl">

برای هردو، yes را بزنید تا فرایند به اتمام برسد.

اکنون شروع به نوشتن رول های مناسب میکنیم. ابتدا آنها را برای خودمان لیست میکنیم:

طبق داکیومنت باید این شرایط اعمال شود:

- پورت 80 برای nginx باز باشد

- پورت 443 برای nginx باز باشد

- پورت 22 برای nginx باز باشد

- پکت های icmp اجازه ورود داشته باشند

- بقیه پورتها بسته باشد

به ترتیب بالا، رول ها را مینویسیم:

</div>

```bash
iptables -t filter -I INPUT -p tcp --dport 80 -j ACCEPT
```

```bash
iptables -t filter -I INPUT -p tcp --dport 443 -j ACCEPT
```

```bash
iptables -t filter -I INPUT -p tcp --dport 22 -j ACCEPT
```

<div dir="rtl">

_نکته: کار بهتر آن است که یک رنج آیپی مشخص را برای استفاده از ssh استفاده کنیم و به بقیه اجازه ورود ندهیم. اما در اینجا امکان پذیر نیست._

</div>

```bash
iptables -t filter -I INPUT -p icmp -j ACCEPT
```

<div dir="rtl">

چرا این رول را میزنیم؟ تا بتوانیم به سرور ping داشته باشیم.

</div>

```bash
iptables -t filter -A INPUT -j DROP
```

<div dir="rtl">

نکاتی که این دستور دارد:

- به سوییچ A توجه کنید. در واقع ما باید این رول را به انتهای بقیه دستورات اضافه کنیم. اولویت اجرا در iptables براساس ترتیب آنهاست. اگر این دستور را با سوییچ I بزنیم، بقیه دستوراتی که زدیم بی اعتبار خواهند شد. چرا؟ چون ما در واقع آن را به سطح اول (اولویت اول) منتقل کرده ایم.

- با زدن این رول، اینترنت سرور قطع میشود. چرا؟ چون ما میتوانیم به بیرون پکت بفرستیم اما راه برگشت را بسته ایم. نتیجه این میشود که ارتباط قطع میشود. راه حل چیست؟ 

راه حل، رول بعدی است:

</div>

```bash
iptables -t filter -I INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
```

<div dir="rtl">

پکت هایی که به بیرون ارسال میکنیم، request نام دارند (منظور پکتهایی هستند که ما برای شروع ارسال کرده ایم) و پکت هایی که در جواب به سمت ما می آیند، response نام دارند. وضعیت آن ها نیز RELATED تلقی میشود.

با این دستور، به iptables میگوییم که اگر پکت ما به عنوان جواب (response) بود، اجازه ورود بده.

و این گونه اینترنت سرور نیز متصل خواهد ماند.


در آخر باید این تنظیمات را ذخیره کنیم تا در هربار بوت شدن سیستم اعمال شود:

</div>

```bash
iptables-save > /etc/iptables/rules.v4
```

<div dir="rtl">

تنظیمات ذخیره شد. برای دیدن آنها میتوانید از دستور زیر کمک بگیرید:

</div>


```bash
iptables -t filter -nL --line-numbers
```

<div dir="rtl">

نمونه ای از این دستور:

</div>

```
root@prj1-nginx:~# iptables -t filter -nL
Chain INPUT (policy ACCEPT)
target     prot opt source               destination         
ACCEPT     icmp --  0.0.0.0/0            0.0.0.0/0           
ACCEPT     all  --  0.0.0.0/0            0.0.0.0/0            state RELATED,ESTABLISHED
ACCEPT     tcp  --  0.0.0.0/0            0.0.0.0/0            tcp dpt:443
ACCEPT     tcp  --  0.0.0.0/0            0.0.0.0/0            tcp dpt:80
ACCEPT     tcp  --  0.0.0.0/0            0.0.0.0/0            tcp dpt:22
DROP       all  --  0.0.0.0/0            0.0.0.0/0           

Chain FORWARD (policy ACCEPT)
target     prot opt source               destination         

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination         
root@prj1-nginx:~# 

```

<hr>
<div dir="rtl">

### ست کردن آیپی داخلی

طبق نقشه ای که در داکیومنت رسم شده بود، سرور nginx به عنوان reverse_proxy باید از طریق شبکه داخلی با سرورهای مرتبط دیتا رد و بدل کند. پس شبکه ای داخلی باید بین سرورها ایجاد شود. از طریق پنل آروان شبکه ای با نام Rest_Net ایجاد کنید و حتما Port_Security ابرک های موجود در آن را خاموش کنید.

_مهمترین نکته حین ساخت شبکه پرایوت،‌همین بخش Port Security است که حتی در داکیومنتهای خود آروان هم اشاره نشده است!_

پس از انجام اینکار به شما یک مک آدرس داده میشود. شما باید آن را در تنظیمات موردنظر اعمال کنید. پس آن را ذخیره کنید.

به سراغ سرور بروید. به آدرس زیر رفته از فایل 50-cloud-init.yml کپی بگیرید.

</div>

```bash
sudo su -
cd /etc/netplan
cp 50-cloud-init.yaml 50-cloud-init.yaml.bak
vim 50-cloud-init.yaml
```

<div dir="rtl">

در صورتی که ابرک را حین ساخت به شبکه اضافه کنید، فایل چنین ساختاری دارد:

</div>

```yml
# This file is generated from information provided by the datasource.  Changes
# to it will not persist across an instance reboot.  To disable cloud-init's
# network configuration capabilities, write a file
# /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg with the following:
# network: {config: disabled}
network:
    version: 2
    ethernets:
        eth0:
            dhcp4: true
            match:
                macaddress: fa:16:3e:0c:d4:c5
            mtu: 1500
            set-name: eth0
        eth1:
            dhcp4: true
            match:
                macaddress: fa:16:3e:dc:3a:5d
            mtu: 1442
            set-name: eth1
```

<div dir="rtl">

اما اگر بعد از ساخت ابرک، آن را به شبکه اضافه کنید، چنین محتوایی دارد:

</div>

```yml
# This file is generated from information provided by the datasource.  Changes
# to it will not persist across an instance reboot.  To disable cloud-init's
# network configuration capabilities, write a file
# /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg with the following:
# network: {config: disabled}
network:
    version: 2
    ethernets:
        eth0:
            dhcp4: true
            match:
                macaddress: fa:16:3e:0c:d4:c5
            mtu: 1500
            set-name: eth0
```

<div dir="rtl">

تفاوت این دو حالت در این است که اگر شما حین ساخت ابرک، آن را به شبکه اضافه کرده باشید، مک آدرس کارت شبکه هم در اینجا نوشته میشود. در حالت دیگر، باید به صورت دستی آن را اضافه کنید. اما در کلیت کار فرق خاصی ایجاد نمیکند.

اینترفیس eth0 برای اتصال به آیپی پابلیک است. پس با آن کاری نداریم و به حالت پیشفرض قرار میدهیم. باید eth1 را طبق ساختار زیر بنویسید:

</div>

```yml
        eth1:
            dhcp4: false
            addresses:
                - 192.168.0.10/24
            nameservers:
                addresses: 
                    - 2.2.2.2
            match:
                macaddress: fa:16:3e:54:c5:ef
            mtu: 1442
            set-name: eth1
```

<div dir="rtl">

توضیح:

- ابتدا dhcp را غیرفعال میکنیم تا آيپی ثابت را به سرور اختصاص دهیم.

- با کلید addresses، میتوانیم به صورت لیستی یا آرایه ای آیپی (یا آیپی های) لازم را اختصاص دهیم.

- برای ست کردن DNS هم از کلید nameservers کمک میگیریم. در داکیومنت قید شده بود که باید 2.2.2.2 را به عنوان DNS به سیستم معرفی کنیم.

- بخش match را برای این استفاده میکنیم تا مک آدرس را به اینترفیس معرفی کنیم.

- از mtu برای تعیین بزرگترین سایزی که یک پکت در نتورک میتواند داشته باشد استفاده میکنیم.\

- نام آن را نیز eth1 قرار میدهیم.

بعد از ذخیره فایل، با دستور زیر میتوانید چک کنید که خطای فاصله‌گذاری یا سینتکسی در yml نداشته باشید.

</div>

```bash
netplan generate
```

<div dir="rtl">

در صورتی که ارور نداد، دستور بعدی را بزنید تا تنظیمات اعمال شود:

</div>

```bash
netplan apply
```

<div dir="rtl">

پس از اعمال، با دستور `ifconfig` میتوانید نتیجه را ملاحظه کنید:

</div>

```
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 188.121.122.228  netmask 255.255.252.0  broadcast 188.121.123.255
        inet6 fe80::f816:3eff:fe0c:d4c5  prefixlen 64  scopeid 0x20<link>
        ether fa:16:3e:0c:d4:c5  txqueuelen 1000  (Ethernet)
        RX packets 743042  bytes 45168559 (45.1 MB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 5103  bytes 2865237 (2.8 MB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

eth1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1442
        inet 192.168.0.10  netmask 255.255.255.0  broadcast 192.168.0.255
        inet6 fe80::f816:3eff:fe54:c5ef  prefixlen 64  scopeid 0x20<link>
        ether fa:16:3e:54:c5:ef  txqueuelen 1000  (Ethernet)
        RX packets 1868  bytes 2335163 (2.3 MB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 1922  bytes 375941 (375.9 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 5268  bytes 402297 (402.2 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 5268  bytes 402297 (402.2 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```