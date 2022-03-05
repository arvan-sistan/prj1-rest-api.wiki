<div dir="rtl">

### 1. انجام به روزرسانی اولیه

پس از راه اندازی ابرک برای این که پکیج‌ها به روز باشند مطابق
 [اینجا](https://github.com/arvan-sistan/prj1-rest-api/wiki/Gateway-Server-Configuration#1-%D8%A2%D9%BE%D8%AF%DB%8C%D8%AA-%D8%A7%D9%88%D9%84%DB%8C%D9%87) 
عمل کردیم.  
همچنین مشابها برای تمام یوزرها (در این قسمت root و ubuntu) پسورد جدیدی قرار دادیم.

<hr>

### 2. تغییر آیپی در شبکه خصوصی

برای این کار اولین راهکار استفاده از ifconfig بود.
مشکل این راهکار این است که ip داده شده به eth1 پس از ریبوت سرور به حالت قبل برخواهد گشت. پس باید از راهکار دیگری استفاده می‌کردیم.  

راهکار دوم استفاده از dhclient بود.
در استفاده از این راهکار به مشکلی برخوردیم. پس از آزاد کردن آیپی فعلی، و درخواست برای آیپی جدید نمی‌توانستیم آیپی جدیدی را بگیریم.
<div dir="ltr">

```
sudo dhclient -r eth1
sudo dhclient eth1
``` 

</div>

یک حدس احتمالی برای دلیل وقوع این مشکل درست نبودن ساعت سیستم بود. برای حل این موضوع مطابق
 [اینجا](https://github.com/arvan-sistan/prj1-rest-api/wiki/NTP-Configuration#%D9%86%D8%B5%D8%A8-ntp-%D9%88-%D8%AA%D9%86%D8%B8%DB%8C%D9%85-timezone-%D8%B3%DB%8C%D8%B3%D8%AA%D9%85) 
عمل کردیم.  

راهکار سوم استفاده از netplan بود. برای این کار باید فایل 50-cloud-init.yaml را تغییر دهیم.
در نهایت فایل نهایی این سرور پس از تغییرات به صورت زیر است.
<div dir="ltr">

```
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
                macaddress: fa:16:3e:ca:f8:b8
            mtu: 1500
            set-name: eth0

        eth1:
            dhcp4: no
            addresses:
                - 192.168.1.11/24
            gateway4: 192.168.1.12
            match:
                macaddress: fa:16:3e:77:fd:09
            mtu: 1500
            set-name: eth1
```
</div>

از آن جا که می‌خواهیم آیپی آن را در شبکه‌ی خصوصی بصورت استاتیک تنظیم کنیم پس با eth1 کار خواهیم داشت که مربوط به شبکه‌ی خصوصی database است.

از آن جایی که ابرک پس از ساخته شدن شبکه خصوصی بصورتی دستی به آن اضافه شده است نیاز است تا مک آدرس آن بصورت دستی در قسمت match قرار داده شود.

از آن جا که آیپی قرار است بصورت استاتیک داده شود گزینه dhcp را به no تغییر می‌دهیم. آیپی مورد نظر را در قسمت addresses قرار می‌دهیم که در مورد سرور mysql طبق داکیومنت پروژه باید
 192.168.1.11/24
 باشد.

همچنین gateway برای این سرور، سرور گیت وی خودمان خواهد بود پس باید این مورد را نیز بصورت دستی برابر آیپی gateway در ساب نت database بگذاریم.

پس از ایجاد این تغییرات در این فایل و سیو کردن آن لازم است تا این تغییرات اعمال شوند. برای این کار از دستور: 

<div dir="ltr">

```
sudo netplan apply
```
</div>

استفاده می‌کنیم.

<hr>

### 3. راه‌اندازی دیتابیس‌های مورد نیاز

در ابتدای امر برای نصب mysql به این صورت عمل می‌کنیم:
<div dir="ltr">

```
sudo apt install mysql-server
```
</div>
برای دسترسی flask و wordpress از سرور رست به دیتابیس، دو یوزر متفاوت به همین نام‌ها می‌سازیم و به ترتیب به هر کدام دسترسی کامل به به ترتیب دیتابیس phase1 و wp می‌دهیم.  
برای این کار برای flask به این صورت عمل می‌کنیم:


<div dir="ltr">

```
mysql> CREATE DATABASE phase1;
mysql> CREATE USER flask@'192.168.0.%' IDENTIFIED BY 'flask_password';
mysql> GRANT ALL PRIVILEGES ON phase1.* TO flask@'%';
mysql> FLUSH PRIVILEGES;

```

</div>
این به این معناست که هر کسی با هر آیپی‌ای (به خاطر % که در قسمت آخر آیپی گذاشتیم) با یوزرنیمِ  flask و با پسورد این یوزر می‌تواند به دیتابیس phase1 دسترسی داشته باشد.  

برای wordpress هم می‌توان مشابها این روندها را طی کرد.

حال لازم است mysql bind address را از لوکال هاست تغییر بدهیم تا بتواند وصل شدن از شبکه‌های دیگر را نیز بپذیرد.  

برای این کار فیلد bind address در فایل etc/mysql/mysql.conf.d/mysqld.cnf/ را به شکل زیر تغییر می‌دهیم:  



<div dir="ltr">

```
# Instead of skip-networking the default is now to listen only on
# localhost which is more compatible and is not less secure.
bind-address		= 0.0.0.0
mysqlx-bind-address	= 127.0.0.1
#
```

</div>

مقدار پیشفرض این فیلد 127.0.0.1 یا لوکال هاست است. با این کار هر کامپیوتری که بتواند به این سرور از طریق پورت مربوط راه پیدا کند، امکان این را دارد که به mysql وصل شود.

#### امن کردن mysql

برای امن کردن mysql server  می‌توان از اسکریپتی که به همراه آن ارائه می‌شود یعنی
mysql_secure_installation
استفاده کرد.  
برای این کار به صورت زیر عمل می‌کنیم:


<div dir="ltr">

```
sudo mysql_secure_installation
```
</div>
پس از این کار از شما تعدادی سوال پرسیده خواهد شد از جمله انتخاب پسوردی برای روت یا گرفتن اجازه‌ی دسترسی به دیتابیس test به یوزرهای ناشناس و ...


ولی کار ما در این قسمت تمام نمی‌شود. همچنان برای لاگین شدن یوزر روت به mysql server، از ما پسوردی خواسته نمی‌شود زیرا یوزر روت در سیستم‌عامل اوبونتو توسط پلاگین **auth_socket** شناسایی می‌شود و پس از آن برای دسترسی به mysql از او تصدیق‌های بیشتری خواسته نمی‌شود در نتیجه در این حالت شما با:

<div dir="ltr">

```
sudo mysql
```
</div>
همچنان می‌توانید به عنوان یوزر روت در mysql لاگین کنید.

برای عوض کردن این وضعیت به عنوان یوزر روت در mysql از این دستور استفاده کردیم:

<div dir="ltr">

```
mysql> ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'very_strong_password';
mysql> FLUSH PRIVILEGES;
```
</div>

https://stackoverflow.com/questions/43094726/your-password-does-not-satisfy-the-current-policy-requirements

#### اضافه کردن جدول phonebook با ویژگی‌های خواسته شده

<div dir="ltr">

```
CREATE TABLE phonebook(
	id int NOT NULL AUTO_INCREMENT PRIMARY KEY,
	name varchar(50) NOT NULL,
	phonenumber varchar(30) NOT NULL,
	description varchar(100)
);
```
</div>

#### بالا بودن سرویس mysql بعد از ریبوت

<div dir="ltr">

```
sudo update-rc.d mysql defaults 
```
</div>
با اینکار باعث می‌شویم تا سرویس mysql هنگام بالا آمدن سیستم start شود.

با توجه به runlevel های مختلف سرویس رفتار متفاوتی (شامل start یا stop شدن) خواهد داشت.

با استفاده از گزینه‌ی defaults 
ذکر می‌کنیم که برای مشخص شدن رفتار این سرویس از هدر فایل 
etc/init.d/mysql/ 
استفاده کند.

<div dir="ltr">

```
### BEGIN INIT INFO
# Provides:          mysql
# Required-Start:    $remote_fs $syslog
# Required-Stop:     $remote_fs $syslog
# Should-Start:      $network $time
# Should-Stop:       $network $time
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: Start and stop the mysql database server daemon
# Description:       Controls the main MySQL database server daemon "mysqld"
#                    and its wrapper script "mysqld_safe".
### END INIT INFO
#
```
</div>


<div dir="ltr">

> When  run  with  the  defaults  option,  update-rc.d  makes links named
       /etc/rcrunlevel.d/[SK]NNname that point to the script /etc/init.d/name,
       using  runlevel  and  dependency information from the init.d script LSB
       comment header.
</div>


همچنین با توجه به وضعیتی که در runlevel های مختلف خواهد داشت، سافت لینکی از اسکریپت مربوط به آن در فایل /etc/rc[runlevel].d/ به وجود خواهد آمد.

<div dir="ltr">

> update-rc.d  updates  the  System V style init script links /etc/rcrun‐
       level.d/NNname whose target  is  the  script  /etc/init.d/name.   These
       links  are  run  by  init when it changes runlevels; they are generally
       used to start and stop system services such as  daemons. 

</div>

**اما روش بهتر برای این کار**

روش بالا روش درستی است و جواب می‌دهد اما از آنجا که کمی قدیمی است، استفاده از systemctl و روش پایین بیشتر توصیه می‌شود.

<div dir="ltr">

```
sudo systemctl start mysql.service
sudo systemctl enable mysql.service
```
</div>


<hr>

### 4. بک‌آپ گیری

لازم است از دو دیتابیس wp و phase1 هر سه ساعت یک بار بک‌آپ گرفته شود. برای این کار باید کرون جابی تعریف شود تا هر سه ساعت یک بار اسکریپتی که بک‌آپ می‌گیرد اجرا شود.

<div dir="ltr">

```
# backup-cron.sh file
#!/bin/bash

dir=/home/ubuntu/mysql-backups
num=$(ls -l $dir/bm-*.sql 2>/dev/null | wc -l)


if [ $num -ge 5 ]
then
	ls -t $dir/bm-*.sql | sed -e '1,4d' | xargs -d '\n' rm     # 1


fi

log_file=$dir/../log-backup-db.log
echo "" >> $log_file
echo "$(date +"%Y-%m-%d_%I-%M"): start backuping phase1 and wp" >> $log_file
name="bm-$(date +"%Y-%m-%d_%I-%M")"
mysqldump --defaults-file=/home/ubuntu/.my.cnf --databases phase1 wp > $dir/$name.sql 2>> $log_file     # 2

echo "file ${name} created" >> $log_file

echo "$(date +"%Y-%m-%d_%I-%M"): end backup" >> $log_file

echo "$(date +"%Y-%m-%d_%I-%M"): start syncing" >> $log_file
rsync -a --delete /home/ubuntu/mysql-backups/ ubuntu@192.168.1.12:/opt/db-backup 2>> $log_file       # 3
echo "$(date +"%Y-%m-%d_%I-%M"): end syncing" >> $log_file

date >> $dir/../log-backup-db.log

```
</div>

* **دستور 1**

<div dir="ltr">

```
ls -t $dir/bm-*.sql | sed -e '1,4d' | xargs -d '\n' rm
```
</div>

با این کار اگر بیشتر مساوی ۵ فایل بک‌آپ در فایل مورد نظر وجود داشته باشد، تنها ۴ فایل با mtime نزدیکتر را نگه می‌دارد و بقیه را دیلیت می‌کند.


* **دستور 2**

<div dir="ltr">

```
mysqldump --defaults-file=/home/ubuntu/.my.cnf --databases phase1 wp > $dir/$name.sql 2>> $log_file
```
</div>


از دستور mysqldump برای بک‌آپ گیری از دیتابیس‌های مورد نیازمان استفاده می‌کنیم. دیتابیس‌هایی که می‌خواهیم از آن‌ها بک‌آپ بگیریم با تگ --databases مشخص شده‌اند.  


 

همچنین فایلی که برای ذخیره‌ی یوزرنیم و پسورد استفاده کردیم را نیز توسط تگ --defaults-file مشخص می‌کنیم.

<div dir="ltr">

```
# .my.cnf file

[mysqldump]
user=root
password='root_password'
```
</div>

 جهت امنیت بیشتر پسورد و یوزرنیم یوزری که با آن از دیتابیس‌ها بک‌اپ می‌گیریم در فایل .my.cnf وجود دارد و دسترسی‌های آن محدود شده است تا کسی نتواند به آن دسترسی داشته باشد. 

<div dir="ltr">

```
sudo chmod 600 .my.cnf

```
</div>

* **دستور 3**

<div dir="ltr">

```
rsync -a --delete /home/ubuntu/mysql-backups/ ubuntu@192.168.1.12:/opt/db-backup 2>> $log_file
```
</div>

از دستور rsync برای هماهنگ کردن فایل‌های دو فولدر یکی در سرور ما و دیگری در سرور گیت‌وی استفاده کردیم. برای اینکه بتوانیم اینکار را بکنیم از آن جایی که سرور گیت‌وی توسط ssh key امن شده است باید یوزر اجرا کننده‌ی این اسکریپت کلید عمومی‌اش توسط یوزر سرور مقصد شناسایی شده باشد.

تگ --delete در این دستور باعث می‌شود که اگر فایلی از فولدر مبدا پاک شد اتفاق مشابه در فولدر مقصد نیز بیفتد.

لاگ اجرای این اسکریپت هم در فایل log-backup-db.log ریخته خواهد شد.

در نهایت دسترسی‌های این فایل را نیز جهت امنیت بیشتر محدود می‌کنیم.


<div dir="ltr">

```
sudo chmod 744 backup-cron.sh
```
</div>

#### تعریف کرون جاب مورد نیاز

برای این کار در پوشه‌ی /etc/cron.d/، فایلی با نام backup-db.sh می‌سازیم. محتویات این فایل در ادامه آمده است.

<div dir="ltr">

```
# backup-db.sh file
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin
9 */3 * * *   root source /home/ubuntu/backup-cron.sh

```
</div>
در نتیجه اسکریپت نوشته شده هر سه ساعت یکبار در دقیقه‌ی ۹ توسط یوزر روت اجرا می‌شود.

<hr>

### 5. امن کردن سرور توسط iptables

سروری که سرور mysql با آن در ارتباط است gateway است و دسترسی‌ها برای بقیه‌ی موارد باید بسته شود.

برای بستن دسترسی بقیه‌ی موارد به دیتابیس که بصورت دیفالت روی پورت 3306 گوش می‌کند به این صورت عمل می‌کنیم:


<div dir="ltr">

```
iptables -I INPUT -p tcp --dport 3306 -s 192.168.1.12 -j ACCEPT

```
</div>

قوانین تعریف شده در INPUT chain مربوط به مواقعی هستند که مقصد پکت‌ها سوکت‌های لوکال هستند که در مورد سرور mysql قوانین مورد نیاز همگی در این مورد هستند.

همچنین برای اعمال قوانین دیگر مورد نیاز هم از دستورات زیر استفاده می‌کنیم:

<div dir="ltr">

```
iptables -I INPUT -p tcp --dport 22 -j ACCEPT
iptables -I INPUT -p icmp -j ACCEPT
iptables -I INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -j DROP

```
</div>

* دستور اول:
تمام درخواست‌هایی که روی پورت 22 (پورت مربوط به ssh) می‌آیند را از این سد رد کن. توجه کنید که بدلیل استفاده از ssh-key دسترسی ssh از این طریق محدود شده است.
* دستور دوم:
پس از اعمال دستور چهارم در صورتی که این دستور وجود نداشته باشد نخواهیم توانست به خودمان پینگ داشته باشیم. با این دستور به پکت‌هایی که با پروتکل icmp جابه‌جا می‌شوند اجازه جابه‌جایی می‌دهیم.

<div dir="ltr">

> ICMP is used by network devices, including routers, to send error messages and operational information indicating success or failure when communicating with another IP address, for example, when an error is indicated when a requested service is not available or that a host or router could not be reached.

</div>

* دستور سوم:
با این دستور اجازه‌ی برقراری ارتباطاتی که خودمان شروع‌کننده‌اش بوده‌ایم مثل دسترسی به اینترنت را می‌دهیم.

<div dir="ltr">

> ESTABLISHED -- meaning that the packet is associated with a connection which has seen packets in both directions,
> 
> RELATED -- meaning that the packet is starting a new connection, but is associated with an existing connection, such as an FTP data transfer, or an ICMP error.

</div>

* دستور چهارم:
با این دستور تمام حالت‌هایی که توسط ۴ دستور بالایی آن پوشش داده نمی‌شوند محدود می‌شوند ( DROP می‌شوند).

و در انتها با دستور

<div dir="ltr">

```
iptables-save > /etc/iptables/rules.v4

```
</div>

تغییرات داده شده را در فایل etc/iptables/rules.v4/ اعمال می‌کنیم تا پس از ریبوت سرور هم باقی بمانند.

<hr>

</div>

