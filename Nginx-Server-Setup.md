
<div dir="rtl">

مواردی که به ترتیب در مورد آنها صحبت خواهیم کرد:

- آپدیت اولیه و تغییر رمزعبور
- نصب nginx
- نصب ntp و تنظیم timezone سیستم
- نوشتن config برای nginx
- ساخت SSL certificate
- نصب و تنظیمات لازم برای فایروال IPTABLES
- SSH hardening

<hr>

### 1. آپدیت اولیه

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

### 2. نصب Nginx
نسخه نرم افزار nginx که در ریپوزیتوری رسمی دیستروی ubuntu قرار دارد، `1.14` است که برای کار ما مفید نیست. لذا باید ابتدا ریپوزیتوری رسمی nginx را به `apt` اضافه کنیم تا بتوانیم نسخه جدیدتری را بگیریم. 

با توجه به [گفته خود سایت](https://www.nginx.com/resources/wiki/start/topics/tutorials/install/) سازنده، ریپوزیتوری را اینگونه اضافه میکنیم:
</div>


```bash
sudo echo "deb https://nginx.org/packages/ubuntu/ $(cat /etc/os-release  | grep UBUNTU_CODENAME | cut -d '=' -f2) nginx" > /etc/apt/sources.list.d/nginx.list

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

<hr>

### 3. نصب ntp و تنظیم timezone سیستم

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