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
 [اینجا](https://github.com/arvan-sistan/prj1-rest-api/wiki/Gateway-Server-Configuration#2-%D9%86%D8%B5%D8%A8-ntp-%D9%88-%D8%AA%D9%86%D8%B8%DB%8C%D9%85-timezone-%D8%B3%DB%8C%D8%B3%D8%AA%D9%85) 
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

توضیحات روندهای طی شده روی این فایل را می‌توانید از
[اینجا](https://github.com/arvan-sistan/prj1-rest-api/wiki/Nginx-Server-Setup#%D8%B3%D8%AA-%DA%A9%D8%B1%D8%AF%D9%86-%D8%A2%DB%8C%D9%BE%DB%8C-%D8%AF%D8%A7%D8%AE%D9%84%DB%8C)
بخوانید.

<hr>


</div>

