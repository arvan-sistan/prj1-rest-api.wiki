<div dir="rtl">

در داکیومنت از ما خواسته شده بود تا بک آپ های دیتابیس را به صورت منظم هر ۳ ساعت بگیریم و به سرور Gateway منتقل کنیم. و از سرور Gateway هم بک آپ ها را به استوریج آروان (S3) منتقل کنیم. البته باید بک آپ های قدیمی تر از ۵ روز را نیز حذف کنیم تا فضا را بیهوده اشغال نکنند.

برای انجام این امر از داکیومنتهای خود آروان جلو رفتیم. پیشنهاد شده بود تا ابزار `s3fs` را نصب کنیم و از طریق آن، استوریج ابری را در یکی از دایرکتوری های سرور gateway به صورت Mount شده قرار دهیم.

[داکیومنت آروان](https://www.arvancloud.com/help/fa/article/360019590580-%D8%A7%D8%AA%D8%B5%D8%A7%D9%84-%D8%B5%D9%86%D8%AF%D9%88%D9%82%DA%86%D9%87-%D8%A8%D9%87-%D8%AF%D8%A7%DB%8C%D8%B1%DA%A9%D8%AA%D9%88%D8%B1%DB%8C-%D8%AF%D8%B1-%D9%84%DB%8C%D9%86%D9%88%DA%A9%D8%B3-%D8%A8%D8%A7-%D8%A7%D8%B3%D8%AA%D9%81%D8%A7%D8%AF%D9%87-%D8%A7%D8%B2-%D8%A7%D8%A8%D8%B2%D8%A7%D8%B1-SFS)

ابتدا نرم افزار s3fs را نصب میکنیم:

</div>

```bash
apt update
apt install s3fs
```
<div dir="rtl">

پس از نصب، اطلاعات AccessKey و SecretKey و URL را از پنل آروان کپی کنید. یک فایل به نام `s3fs.password` بسازید و با قالب زیر، مقادیر AccessKey و SecretKey را داخل آن قرار دهید:
- تمام این کارها را با دسترسی root انجام دهید.

</div>

```bash
touch /etc/s3fs.password
chmod 600 /etc/s3fs.password
vim /etc/s3fs.password
```

```
<ACCESS_KEY>:<SECRET_KEY>
```

<div dir="rtl">

پس از ذخیره فایل، یک Mountpoint برای mount کردن انتخاب کنید. مثلا ما برای راحت کردن فرایند، مسیر زیر را انتخاب کرده بودیم (این مسیر، همان بود که از سرور دیتابیس، بک آپ ها به آنجا ریخته میشد)

</div>

`/opt/db-backup`

<div dir="rtl">

یک صندوقچه (bucket) را در پنل با نام زیر ساختیم:

`prj1-db-backup`

با کامند زیر، استوریج را در آن مسیر Mount کردیم.

</div>

```bash
s3fs prj1-db-backup /opt/db-backup/ -o passwd_file=/etc/s3fs.password -o allow_other -o url=https://s3.ir-thr-at1.arvanstorage.com
```

<div dir="rtl">

توضیح: 

ابتدا صندوقچه موردنظر را مشخص میکنیم

پس از آن، mount point مورد نظر را بنویسید

فایل password را جهت اتصال به باکت معرفی میکنیم

آپشن allow_other را به این دلیل میدهیم تا یوزرهای غیر از روت نیز در این دایرکتوری (که mount شده) توانایی نوشتن داشته باشند.

و در آخر هم آدرس استوریج را میدهیم تا متصل شود.

خب. تا اینجا کار به صورت موقت درست شده. بهتر است تا کاری کنیم که این mountpoint به صورت اتوماتیک در هنگام بوت شدن سیستم ایجاد شود. پس آن را به فایل fstab معرفی میکنیم:

</div>

`vim /etc/fstab`

<div dir="rtl">

خط زیر را به آن اضافه کنید:

</div>

```bash
# Added By Sistan Team
#s3fs#prj1-db-backup /opt/db-backup fuse _netdev,allow_other,passwd_file=/etc/s3fs-password,url=https://s3.ir-thr-at1.arvanstorage.com 0 0
```

<div dir="rtl">

پس از ذخیره فایل، با کامند زیر، آن را mount کنید:

</div>

```bash
mount -a
```

<div dir="rtl">

- این روش اشتباه محض است. چون اگر ارتباط با سرور استوریج به هرنحوی قطع شده و سرور اصلی ریبوت شود، در هنگام بوت شدن سعی بر mount کردن این استوریج دارد ولی توانایی آن را ندارد و کل سیستم down میشود (اهمیت سرور به دلیل Gateway بودن آن دوچندان میشود)

- راه حل درست آن است که از api برای ارتباط با S3 استفاده کنیم.

<hr>

### روش درست: استفاده از API

برای کار با وبسرویس دو ابزار معمولا استفاده میشود:

</div>

- s3cmd
- mc

<div dir="rtl">

در اینجا ما از s3cmd استفاده می‌کنیم. آن را اول نصب میکنیم:

</div>

```bash
apt install s3cmd
```

<div dir="rtl">

و پس از آن، با دستور زیر، کانفیگ جهت اتصال ابزار به استوریج را آماده می‌کنیم:

</div>

```bash
s3cmd --configure
```
<div dir="rtl">

اطلاعات مورد نیاز را مانند نمونه کامل کنید:

</div>

```
Access Key: <ACCESS_KEY>
Secret Key: <SECRET_KEY>
Default Region [US]: # NOTHING
S3 Endpoint [s3.amazonaws.com]: s3.ir-thr-at1.arvanstorage.com # YOUR STORAGE URL
DNS-style bucket+hostname:port template for accessing a bucket [%(bucket)s.s3.amazonaws.com]: %(bucket).s3.ir-thr-at1.arvanstorage.com
Encryption password: # NOTHING
Path to GPG program [/usr/bin/gpg]: # NOTHING
Use HTTPS protocol [Yes]: Yes
HTTP Proxy server name: # NOTHING
...
Test access with supplied credentials? [Y/n] Y
Please wait, attempting to list all buckets...
Success. Your access key and secret key worked fine :-)

Now verifying that encryption works...
Success. Encryption and decryption worked fine :-)

Save settings? [y/N] y
Configuration saved to '/root/.s3cfg'
```

<div dir="rtl">

تا اینجا تنظیمات اتصال انجام شد. کامند را جهت تست میزنیم:

</div>

```bash
s3cmd -c /root/.s3cfg sync /opt/db-backup/ --preserve --delete-removed s3://prj1-db-backup
```
<div dir="rtl">

توضیح: 

- با سوییچ c، کانفیگ فایل را به آن معرفی میکنیم.

- با ساب کامند sync میخواهیم دیتای استوریج را با دیتای لوکال سینک کنیم.

- از سوییچ `--delete-removed` استفاده میکنیم برای اینکه اگر فایلی روی لوکال پاک شده، از روی استوریج هم پاک شود.

- از سوییچ `--preserve` هم برای حفظ تاریخ ساخت فایلها استفاده میکنیم.

- در آخر هم آدرس باکت را میدهیم (که در اینجا، prj1-db-backup است).

این روش خوب است. اما کافی نیست. نیاز داریم تا اسکریپتی نوشته شود و برای شروع و اتمام پروسه، لاگ نوشته شود:

اسکریپت مدنظر من:

</div>

```bash
touch /root/s3-syncer.sh
chmod 744 /root/s3-syncer.sh
```

<div dir="rtl">

به اسکریپت، پرمیشن اجرا فقط برای سازنده میدهیم.

</div>

```bash
#!/bin/bash

CONFIG_PATH=/root/.s3cfg
MOUNT_POINT=/opt/db-backup/
BUCKET_NAME=prj1-db-backup

echo "$(date +"%Y-%m-%d__%H-%M-%S") ... Start Removing Old Files From $MOUNT_POINT" >> /var/log/sync_storage.log

find $MOUNT_POINT -type f -mtime +5 -delete

echo "$(date +"%Y-%m-%d__%H-%M-%S") ... End Removing Old Files From $MOUNT_POINT" >> /var/log/sync_storage.log

echo "$(date +"%Y-%m-%d__%H-%M-%S") ... Start Syncing With S3" >> /var/log/sync_storage.log

s3cmd -c $CONFIG_PATH sync $MOUNT_POINT --preserve --delete-removed s3://$BUCKET_NAME

RESULT=$?
if [ $RESULT -eq 0 ]; then
    echo "$(date +"%Y-%m-%d__%H-%M-%S") ... Success Syncing With S3" >> /var/log/sync_storage.log
else
    echo "$(date +"%Y-%m-%d__%H-%M-%S") ... ERROR Syncing With S3" >> /var/log/sync_storage.log
fi

echo "$(date +"%Y-%m-%d__%H-%M-%S") ... End Syncing With S3" >> /var/log/sync_storage.log
```

<div dir="rtl">

توضیح:

- ابتدا چک میکنیم که اگر فایلی قدیمی‌تر از ۵ روز در میان بک آپها قرار داشته باشد حذف شود.
- تلاش میکنیم که با استوریج sync شویم. اگر موفقیت آمیز بود، لاگ آن ذخیره میشود. و اگر نبود باز هم لاگ آن ذخیره میشود.
- لاگ آن نیز در آدرس زیر قرارداده میشود:

</div>

`/var/log/sync_storage.log`

<div dir="rtl">

نمونه لاگ:

</div>

```
2022-02-16__23-38-39 ... Start Removing Old Files From /opt/db-backup/
2022-02-16__23-38-39 ... End Removing Old Files From /opt/db-backup/
2022-02-16__23-38-39 ... Start Syncing With S3
2022-02-16__23-38-40 ... Success Syncing With S3
2022-02-16__23-38-40 ... End Syncing With S3
```

<div dir="rtl">

یکبار اسکریپت را به صورت دستی اجرا کنید و لاگ آن را چک کنید. در صورت موفقیت آمیز بودن، به مرحله بعد (نوشتن کرون جاب) بروید

### نوشتن cronjob

به دلایل مختلف، بهتر است که کرون جاب خود را در فایل `etc/crontab/` قرار ندهید. بلکه شما باید کرون خود را در آدرس زیر درون فایلی جدا قرار دهید:

</div>

`/etc/cron.d/`

<div dir="rtl">

ما نیز یک فایل به این منظور میسازیم:

</div>

```bash
touch /etc/cron.d/arvan-syncer
```

<div dir="rtl">

و محتوای زیر را درون آن قرار میدهیم:

</div>

```cron
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin
# Added By Sistan Team
# This Cron for syncing with Cloud Storage
*/20 *  * * *   root    /root/s3-syncer.sh
```

<div dir="rtl">

توضیح:

- شل اجرا کننده‌ی اسکریپت را مشخص میکنیم.
- متغیر PATH را ست میکنیم تا به برنامه های باینری دسترسی داشته باشد.
- در نهایت هم زمانبندی را مشخص میکنیم. معنای آن این است که هر 20 دقیقه یکبار، این دستور اجرا شود.

در صورت نیاز به تفسیر، از لینک زیر استفاده کنید:

</div>

https://crontab.guru/

<div dir="rtl">

و در آخر هم با کامند زیر،‌ سرویس کرون را restart میکنیم تا اطمینان حاصل کنیم از اینکه کرون ما رجیستر شده است.

</div>

```bash
service cron reload
service cron restart
```

<hr>

- https://linux.die.net/man/1/s3cmd
- https://upcloud.com/community/tutorials/s3cmd-object-storage/
- https://tecadmin.net/s3cmd-file-sync-with-s3bucket/
- https://linoxide.com/sync-aws-s3cmd/