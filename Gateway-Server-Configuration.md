<div dir="rtl">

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

### 2. نصب ntp و تنظیم timezone سیستم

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
# Added By Sistan Team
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


<hr>
<div dir="rtl">

### 3. تنظیم DNS دائمی

پکیج resolvconf را نصب می‌کنیم.

</div>

```bash
$ sudo apt update
$ sudo apt install resolvconf
```
<div dir="rtl">

پس اتمام نصب این پکیج
systemd
سرویس
resolvconf.service
را به صورت خودکار فعال ‌می‌کند ما برای اطمینان از اینکه پس از ریبوت سرور از کانفیگ مورد نظر ما را تنظیم کند
کامند‌های زیر را اجرا می‌کنم.
</div>

```bash

$ sudo systemctl start resolvconf.service
$ sudo systemctl enable resolvconf.service

```

<div dir="rtl">
اکنون در مسیر زیر 
DNS
های مورد نظر را قرار می‌دهیم.

</div>

```bash

$ vi /etc/resolvconf/resolv.conf.d/head

nameserver 1.1.1.1
nameserver 8.8.8.8
nameserver 3.3.3.3
nameserver 4.2.2.4

```

<div dir="rtl">

پس از ذخیره تغییرات و ری‌استارت کردن سرویس‌ مورد نظر
DNS
ها در فایل
/etc/resolv.conf
به صورت دائمی قرار می‌گیرند و پس از 
reboot
نیز پابرجا هستند

</div>

```bash

$ sudo systemctl restart resolvconf.service
$ sudo systemctl restart systemd-resolved.service
```


<hr>
<div dir="rtl">

### 4. تنظیمات شبکه داخلی 

برای تنظیم IP استاتیک بر روی interface های این سرور باید داخل مسیر  /etc/netplan
قرار بگیریم و فایل  50-cloud-init.yaml را تغییر دهیم
برای اطمینان از این فایل بک آپ می‌گیریم 
</div>

```bash
cd /etc/netplan
cp 10-cloud-init.yaml 10-cloud-init.yaml.bak
vim 50-cloud-init.yaml
```

<div dir="rtl">

فایل مورد نظر ابتدا به شکل زیر است:

</div>


```bash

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
                macaddress: fa:16:3e:92:bf:b6
            mtu: 1500
            set-name: eth0
        eth1:
            dhcp4: true
            match:
                macaddress: fa:16:3e:55:62:20
            mtu: 1442
            set-name: eth1
        eth2:
            dhcp4: true
            match:
                macaddress: fa:16:3e:fb:20:71
            mtu: 1442
            set-name: eth2

```
<div dir="rtl">

فایل مورد نظر را باید طوری تغییر دهیم که با شبکه‌های خصوصی مورد نظر که در پنل آروان ساختیم مطابقت داشته باشد
با توجه به مک آدرس آن‌ها متوجه می‌شویم که کدام
interface
به کدام شبکه مربوط است

</div>

| Network | Interface | MAC Adress        | Gateway IP   | Subnet         |
|---------|-----------|-------------------|--------------|----------------|
| MySQL   | eth1      | fa:16:3e:55:62:20 | 192.168.1.12 | 192.168.1.0/24 |
| REST    | eth2      | fa:16:3e:ad:1a:67 | 192.168.0.12 | 192.168.0.0/24 |

<div dir="rtl">
پس نیاز داریم تا برای این 
interface
ها
IP
استاتیک مورد نظر را مشخص کنیم. 
برای این کار این فایل را به صورت زیر تغییر می‌دهیم

از آنجا که به دنبال تنظیم آی‌پی استاتیک هستیم
dhcp4 را
false
قرار می‌دهیم

</div>

```bash
        eth1:
            dhcp4: false
            addresses:
                - 192.168.1.12/24
            nameservers:
                addresses: [8.8.8.8,3.3.3.3]
            match:
                macaddress: fa:16:3e:55:62:20
            mtu: 1600
            set-name: eth1
        eth2:
            dhcp4: false
            addresses:
                - 192.168.0.12/24
            nameservers:
                addresses: [3.3.3.3]
            match:
                macaddress: fa:16:3e:ad:1a:67 
            mtu: 1600 
            set-name: eth2

```

<div dir="rtl">

پس از ذخیره تغیرات انجام شده دستور زیر را اجرا کرده تا تغییرات اعمال شود.

</div>


```bash
netplan apply
```

<hr>
<div dir="rtl">

### 5. مدیریت ترافیک Gateway
از آنجا که دو سرور rest و MySQL
تنها دارای IP
استاتیک هستند
و به اینترنت دسترسی ندارند
به کمک iptables
مسیری را برای ssh  زدن به این سرور‌ها فراهم می‌کنیم
از طرفی اگر این دو سرور درخواستی به شبکه‌‌ای غیر از شبکه‌های داخلی داشته باشند
باید آن‌ها را از طریق  gateway به بیرون از شبکه داخلی هدایت کنیم.

- ####  هدایت SSH

اگر کاربر به پورت 3022 سرور 
gateway درخواست ssh بزند
او را به پورت 22 سرور 
rest
با آی‌پی
192.168.0.11
هدایت می‌کنیم

و همچنین پورت 3122 را به پورت 22 آی پی 192.168.1.11 که در شبکه خصوصی  MySQL قرار دارد
هدایت می کنیم.

برای این کار به کمک iptables 
rule 
های زیر را نتظیم می کنیم.

</div>

```bash
iptables -t nat -I PREROUTING -p tcp -d 188.121.121.148 --dport 3022 -j DNAT --to-destination 192.168.0.11:22
iptables -t nat -I POSTROUTING -p tcp -d 192.168.0.0/24 -j SNAT --to-source 192.168.0.12

iptables -t nat -I PREROUTING -p tcp -d 188.121.121.148 --dport 3122 -j DNAT --to-destination 192.168.1.11:22 \ 
iptables -t nat -I POSTROUTING -p tcp -d 192.168.1.0/24 -j SNAT --to-source 192.168.1.12

```

<div dir="rtl">

- ###  هدایت ترافیک‌ها




### فعال کردن Packet forwarding برای IPv4

برای فعال کردن پکت فورواردینگ چند روش وجود دارد، از آنجا که ما‌ می‌خواهیم تغییرات به صورت پایدار باشد فایل مورد نظر را تغییر می‌دهیم:


</div>

```bash
$ vim /etc/sysctl.conf 

```

<div dir="rtl">

در این فایل 
net.ipv4.ip_forward را
برابر با 1  قرار می دهیم.


</div>

```bash
...
# Uncomment the next line to enable packet forwarding for IPv4
net.ipv4.ip_forward=1
...

```
<div dir="rtl">

---
گروهی از دستورات iptables در 
home
کابر
root درون یک فایل bash 
قرار گرفته است.
پس از تنظیم این rule ها
ارتباط دو طرفه بین سرور 
REST
و 
MySQL 
قرار می‌شود
همچنین هر دو سرور دسترسی به اینترنت دارند.

این دستورات را بررسی می‌کنیم

برای یاد آوری ابتدا جدول interface و شبکه‌ ها را مرور ‌میکنیم.
</div>

| Network | Interface | MAC Adress        | Gateway IP   | Subnet         |
|---------|-----------|-------------------|--------------|----------------|
| MySQL   | eth1      | fa:16:3e:55:62:20 | 192.168.1.12 | 192.168.1.0/24 |
| REST    | eth2      | fa:16:3e:ad:1a:67 | 192.168.0.12 | 192.168.0.0/24 |


<div dir="rtl">

#### هدایت پکت‌ها از سرور REST به سرور MySQL
</div>


```bash

$ iptables -t filter -I FORWARD -s 192.168.0.0/24 -d 192.168.1.0/24 -i eth2 -o eth1 -j ACCEPT
$ iptables -t filter -A FORWARD -s 192.168.1.0/24 -d 192.168.0.0/24 -i eth1 -o eth2 -m state --state ESTABLISHED,RELATED -j ACCEPT 
$ iptables -t nat -A POSTROUTING  -o eth1 -j MASQUERADE 

```
<div dir="rtl">

- خط اول: پکت‌هایی که از 
eth2
می‌آیند 
(
یعنی از از سرور
REST
)
از ساب نت  192.168.1.0/24
هستند و 
Destination
آنها ساب‌نت 192.168.0.0/24
است را به 
اینترفیس 
eth1
فوروارد می کند



- خط دوم:  پکت‌های که از سابنت  192.168.1.0/24 به  سابنت 192.168.0.0/24 از اینترفیس 
eth1 به eth2 می‌روند و 
وضعیت پکت به صورت 
ESTABLISHED
یا 
RELATED باشد را هدایت می‌کند و بلاک نمی‌کند.


- خط سوم: 
در جدول
NAT
به صورت خودکار مسیریابی پکت را برای رفت و برگشت آن از 
interface
مورد نظر یعنی eth1
خارج می شود را انجام می‌دهد.


</div>




<div dir="rtl">

#### هدایت پکت‌های سرور  REST به اینترنت
</div>



```bash

$ iptables -t filter -A FORWARD -i eth2 -o eth0 -j ACCEPT
$ iptables -t filter -A FORWARD -i eth0 -o eth2 -m state --state ESTABLISHED,RELATED -j ACCEPT
$ iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE

```


<div dir="rtl">

- هدایت بقیه پکت‌ها از اینترفیس 
eth2 
یعنی
سرور REST
به خارج از شبکه داخلی (اینترنت)

-  اجازه برگشت پاسخ پکت‌هایی که از اینترفیس
eth2 
ارسال شده اند و برقراری connection

- 
NAT
به صورت خودکار مسیریابی پکت را برای رفت و برگشت آن از 
interface
مورد نظر یعنی eth2
خارج می شود را انجام می‌دهد.




#### هدایت پکت‌ها از MySQL به سرور REST


</div>

```bash

$ iptables -t nat -A POSTROUTING -o eth2 -j MASQUERADE
$ iptables -t filter -A FORWARD -s 192.168.1.0/24 -d 192.168.0.0/24  -i eth1 -o eth2 -j ACCEPT
$ iptables -t filter -A FORWARD -s 192.168.0.0/24 -d 192.168.1.0/24  -i eth2 -o eth1 -m state --state ESTABLISHED,RELATED  -j ACCEPT


```


<div dir="rtl">
مانند بخش اول است اما مقصد و مبدا ها تغییر می‌کند.
<br>
</br>


####  هدایت پکت‌های سرور MySQL  به اینترنت
</div>



```bash

$ iptables -t filter -A FORWARD -i eth1 -o eth0 -j ACCEPT
$ iptables -t filter -A FORWARD -i eth0 -o eth1 -m state --state ESTABLISHED,RELATED -j ACCEPT
$ iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE 


```


<div dir="rtl">

همانند بخش دوم اما از اینترفیس eth1  که به شبکه داخلی MySQL مربوط است.



### لینک‌های مفید در طراحی Gateway

</div>

- [Configure Network Interface Cards](https://www.thomaslaurenson.com/blog/2018-07-05/building-an-ubuntu-linux-gateway/#configure-network-interface-cards)

- [Setting up a Linux gatewayrouter](https://monoinfinito.wordpress.com/series/setting-up-a-linux-gatewayrouter-a-guide-for-non-network-admins/) 

- [Installing and configuring a Linux gateway](https://www.techrepublic.com/article/installing-and-configuring-a-linux-gateway/)

- [How can I use Linux as a Gateway](https://unix.stackexchange.com/questions/222054/how-can-i-use-linux-as-a-gateway)

