<div dir="rtl">

###  نصب ntp و تنظیم timezone سیستم

ابتدا باید timezone سیستم را از UTC به Asia/Tehran تغییر دهیم:

</div>

```bash
sudo echo "Asia/Tehran" > /etc/timezone
sudo unlink /etc/localtime
sudo ln -s /usr/share/zoneinfo/Asia/Tehran /etc/localtime
```
<div dir="rtl">

توضیح دستورات بالا:

خط اول: ما منظقه زمانی خود را به فایل `/etc/timezone` اضافه کردیم.

خط دوم: فایل مرتبط با منطقه زمانی UTC را نیز unlink کردیم.

خط سوم: فایل مرتبط با منطقه زمانی ایران را به آدرس `/etc/localtime` لینک کردیم تا ساعت سیستم تثبیت شود.

اکنون با زدن دستور `date` باید بتوانیم ساعت درست را مشاهده کنیم.

اما این کار کافی نیست. ممکن است ساعت ما عقبتر، یا جلوتر از ساعت دقیق و درست باشد. لذا از NTP استفاده میکنیم تا ساعت ما با ساعت جهانی هماهنگ باشد. برای نصب نرم افزار، دستورات زیر را انجام میدهیم:

</div>

```bash
sudo apt update
sudo apt install ntp
sudo systemctl start ntp
sudo systemctl enable ntp
```

<div dir="rtl">

توضیح دستورات بالا:

خط اول: آپدیت کش ریپو

خط دوم: نصب نرم افزار ntp

خط سوم: استارت کردن سرویس

خط چهارم: فعالسازی سرویس (برای اتوماتیک اجرا شدن).

کار هنوز تمام نشده. فایل `/etc/ntp.conf` را باید تغییر دهیم.

در خط شماره 29 عبارت زیر را قرار دهید:

</div>

```
# Added By Noorbala7418 (Sistan Team)
pool pool.ntp.org
```

<div dir="rtl">

پس از ذخیره فایل، سرویس ntp را restart کنید تا تنظیمات اعمال شود:

</div>

```bash
systemctl restart ntp
```

<div dir="rtl">

با زدن دستور `ntpq -p` میتوانید ارتباط سیستم با سرورهای ntp را مشاهده کنید (که ساعت خود را با آنها سینک میکند):

</div>

```
root@prj1-nginx:~# ntpq -p
     remote           refid      st t when poll reach   delay   offset  jitter
==============================================================================
 0.ubuntu.pool.n .POOL.          16 p    -   64    0    0.000    0.000   0.000
 1.ubuntu.pool.n .POOL.          16 p    -   64    0    0.000    0.000   0.000
 2.ubuntu.pool.n .POOL.          16 p    -   64    0    0.000    0.000   0.000
 3.ubuntu.pool.n .POOL.          16 p    -   64    0    0.000    0.000   0.000
 ntp.ubuntu.com  .POOL.          16 p    -   64    0    0.000    0.000   0.000
 pool.ntp.org    .POOL.          16 p    -   64    0    0.000    0.000   0.000
+ntp.iranet.ir   194.190.168.1    2 u  103  128  377    1.346   -1.545   0.601
+ntp.tums.ac.ir  80.153.195.191   3 u  114  128  377    1.917   -2.042   1.000
*93.126.3.22 (as .PPS.            1 u   31  128  377   10.632   -3.719   0.900
-fastmirror.pp.u 31.28.161.68     2 u  262  256  377   99.879  -10.835   3.081
```
<div dir="rtl">

سروری که * دارد، همان سروری است که تایم ما با آن در حال ست شدن است.

</div>