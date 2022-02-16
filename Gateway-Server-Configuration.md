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

<div dir="rtl">

### 3. کانفیگ sshd
برای اینکه سرویس ssh در سرور امن باش فایل sshd_config را در مسیر مورد نظر کانفیگ می‌کنیم

برخی از آنها باید تغییر کنند و برخی را باید uncomment کنیم.

</div>

```bash
sudo su - # change user to root
vi /etc/ssh/sshd_config

```
```bash
# This is the sshd server system-wide configuration file.  See
# sshd_config(5) for more information.

# This sshd was compiled with PATH=/usr/bin:/bin:/usr/sbin:/sbin

# The strategy used for options in the default sshd_config shipped with
# OpenSSH is to specify options with their default value where
# possible, but leave them commented.  Uncommented options override the
# default value.


Include /etc/ssh/sshd_config.d/*.conf
Port 22
SyslogFacility AUTH
LogLevel INFO
LoginGraceTime 2m
PermitRootLogin without-password
MaxAuthTries 4
MaxSessions 4
PasswordAuthentication no
PermitEmptyPasswords no

# Change to yes to enable challenge-response passwords (beware issues with
# some PAM modules and threads)
ChallengeResponseAuthentication no

# Kerberos options
KerberosAuthentication no


# GSSAPI options
GSSAPIAuthentication no

UsePAM yes

AllowAgentForwarding no
AllowTcpForwarding no
GatewayPorts no
X11Forwarding yes
PrintMotd no

UseDNS no
AcceptEnv LANG LC_*
Subsystem sftp  /usr/lib/openssh/sftp-server

```

<div dir="rtl">
برای اینکه کاربرها اجازه دسترسی به سرور از طریق ssh را داشته باشند باید کلید‌های آنها را در فایل زیر قرار دهیم:

در دستور آخر فایل مورد نظر را readable و writable می‌کنیم.
</div>

```bash
cd /home/ubuntu/
cd .ssh/
vim authorized_keys 
chmod 600 authorized_keys
```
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
