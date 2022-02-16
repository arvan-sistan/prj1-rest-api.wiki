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

- s3cmd
- mc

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











</div>
<hr>

- https://upcloud.com/community/tutorials/s3cmd-object-storage/
- https://tecadmin.net/s3cmd-file-sync-with-s3bucket/
- https://linoxide.com/sync-aws-s3cmd/