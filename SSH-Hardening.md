<div dir="rtl">

### کانفیگ sshd
برای اینکه سرویس ssh در سرور امن باشد فایل sshd_config را در مسیر مورد نظر کانفیگ می‌کنیم.

برخی از آنها باید تغییر کنند و برخی را باید uncomment کنیم.

</div>

```bash
sudo su - # change user to root
cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak # Good System -> Good Backups
vim /etc/ssh/sshd_config
```

<div dir="rtl">

مواردی که باید تغییر کنند را در اینجا قرار داده ایم و بقیه را به حالت پیش فرض قرار دهید.

</div>

```bash
Port 22  # پورتی که سرویس به آن گوش کند
SyslogFacility AUTH  # این تنظیم بعدا در سرویس fail2ban مورد استفاده قرار میگیرد.
LogLevel INFO # برای بررسی بهتر و لاگ های مشخص‌تر در سیستم
LoginGraceTime 2m # مدت زمانی که که یک لاگین موفق میتواند طول بکشد
PermitRootLogin without-password # لاگین با روت بدون پسورد امکان پذیر نیست
MaxAuthTries 4 # تعداد دفعاتی که برای لاگین میتواند تلاش کند
MaxSessions 4 # تعداد سشن هایی که یک یوزر میتواند باز کند

PubkeyAuthentication yes # اعتبارسنجی کلیدهای عمومی انجام شود


PasswordAuthentication no # ورود با پسورد غیرفعال شود
PermitEmptyPasswords no # اجازه ورود با یوزرهای بدون پسورد ممنوع شود

# Kerberos options
KerberosAuthentication no # خاموش میکنیم چون نیازی به این نوع از لاگین نداریم


# GSSAPI options
GSSAPIAuthentication no # خاموش میکنیم چون نیازی به این نوع از لاگین نداریم

AllowAgentForwarding no # جلوگیری از ذخیره کردن کلید رمزگشایی شده یوزر در مموری
AllowTcpForwarding no # برای پیچیده کردن فرایند تونل زدن
X11Forwarding yes # جلوگیری از اجرای برنامه های گرافیکی در سرور

```

<hr>

_What is AllowAgentForwarding?_

- https://www.cloudsavvyit.com/25/what-is-ssh-agent-forwarding-and-how-do-you-use-it/

<hr>

<div dir="rtl">

در آخر پس از ذخیره فایل، سرویس sshd را reload میکنیم تا تنظیمات اعمال شود:

</div>

```bash
systemctl reload ssh
systemctl restart ssh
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