https://doc.termux.com
Community:  https://community.termux.com

Working with packages:
 - Search:  pkg search <query>
 - Install: pkg install <package>
 - Upgrade: pkg upgrade

Report issues at https://bugs.termux.com
~ $ https://mhmwmmhkwm-bot.github.io/my-website/
bash: https://mhmwmmhkwm-bot.github.io/my-website/: No such file or directory
~ $ curl -L https://mhmwmmhkwm-bot.github.io/my-website/
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>سجل مختبر Termux - الأمن السيبراني</title>
  <style>
    * {
      box-sizing: border-box;
    }
    body {
      font-family: system-ui, -apple-system, sans-serif;
      background: #0f172a;
      color: #f8fafc;
      margin: 0;
      padding: 20px;
      line-height: 1.7;
    }
    .container {
      max-width: 850px;
      margin: 0 auto;
      background: #1e293b;
      padding: 24px;
      border-radius: 12px;
      border: 1px solid #334155;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.35);
    }
    h1 {
      margin-top: 0;
      color: #38bdf8;
      font-size: 1.5rem;
    }
    p {
      color: #cbd5e1;
      margin-bottom: 18px;
    }
    pre {
      direction: ltr;
      text-align: left;
      background: #020617;
      color: #e2e8f0;
      padding: 18px;
      border-radius: 8px;
      border: 1px solid #1e293b;
      overflow-x: auto;
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: 0.88rem;
      line-height: 1.5;
      white-space: pre-wrap;
      word-break: break-word;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>مختبر الأمن السيبراني على Termux</h1>
    <p>توثيق للتجارب العملية المحلية داخل مجلد <code>~/lab_test</code> حول التحقق من سلامة الملفات (<code>sha256sum</code>) والبحث في السجلات (<code>grep</code>).</p>
    <pre>Welcome to Termux

Docs:       https://doc.termux.com
Community:  https://community.termux.com

Working with packages:
 - Search:  pkg search &lt;query&gt;
 - Install: pkg install &lt;package&gt;
 - Upgrade: pkg upgrade

Report issues at https://bugs.termux.com
~ $ lab_test
No command lab_test found, did you mean:
 Command aatest in package aalib
 Command datetest in package dateutils
 Command linktest in package mesa-demos from the x11-repo repository
 Command nandtest in package mtd-utils
 Command bltest in package nss-utils
 Command slaptest in package openldap
 Command locktest in package samba
~ $ mkdir lab_test
~ $ cd lab_test
~/lab_test $ echo "hello security lab" &gt; notes.txt
~/lab_test $
~/lab_test $ cat notes.txt
hello security lab
~/lab_test $ sha256sum notes.txt &gt; hash.txt
~/lab_test $ cat hash.txt
1f74c5870ab35133645b05493b5bc7a334ac78cdc04a6f1b87f084a329bc694e  notes.txt
~/lab_test $ echo "second line added" &gt;&gt; notes.txt
~/lab_test $ sha256sum -c hash.txt
notes.txt: FAILED
sha256sum: WARNING: 1 computed checksum did NOT match
~/lab_test $ cat &lt;&lt; 'EOF' &gt; auth.log
&gt; 10:01:12 LOGIN SUCCESS user=ali ip=192.168.1.10
&gt; 10:02:45 LOGIN FAILED user=admin ip=10.0.0.55
&gt; 10:02:48 LOGIN FAILED user=admin ip=10.0.0.55
&gt; 10:02:51 LOGIN FAILED user=admin ip=10.0.0.55
&gt; 10:05:10 LOGIN SUCCESS user=sara ip=192.168.1.22
&gt; 10:08:02 LOGIN FAILED user=root ip=10.0.0.55
&gt; EOF
~/lab_test $ grep "FAILED" auth.log
10:02:45 LOGIN FAILED user=admin ip=10.0.0.55
10:02:48 LOGIN FAILED user=admin ip=10.0.0.55
10:02:51 LOGIN FAILED user=admin ip=10.0.0.55
10:08:02 LOGIN FAILED user=root ip=10.0.0.55
~/lab_test $ grep "10.0.0.55" auth.log
10:02:45 LOGIN FAILED user=admin ip=10.0.0.55
10:02:48 LOGIN FAILED user=admin ip=10.0.0.55
10:02:51 LOGIN FAILED user=admin ip=10.0.0.55
10:08:02 LOGIN FAILED user=root ip=10.0.0.55
~/lab_test $ grep -i "failed" auth.log
10:02:45 LOGIN FAILED user=admin ip=10.0.0.55
10:02:48 LOGIN FAILED user=admin ip=10.0.0.55
10:02:51 LOGIN FAILED user=admin ip=10.0.0.55
10:08:02 LOGIN FAILED user=root ip=10.0.0.55
~/lab_test $ grep "SUCCESS" auth.log
10:01:12 LOGIN SUCCESS user=ali ip=192.168.1.10
10:05:10 LOGIN SUCCESS user=sara ip=192.168.1.22
~/lab_test $ grep -v "FAILED" auth.log
10:01:12 LOGIN SUCCESS user=ali ip=192.168.1.10
10:05:10 LOGIN SUCCESS user=sara ip=192.168.1.22
~/lab_test $</pre>
  </div>
</body>
</html>
~ $ wget https://mhmwmmhkwm-bot.github.io/my-website/
The program wget is not installed. Install it by executing:
 pkg install wget
~ $ pkg install wget
date: /data/data/com.termux/cache/apt/pkgcache.bin: No such file or directory
Hit:1 https://termux.net stable InRelease
All packages are up to date.
Installing:
  wget

Installing dependencies:
  libidn2  libunistring  libuuid

Summary:
  Upgrading: 0, Installing: 4, Removing: 0, Not Upgrading: 0
  Download size: 960 kB
  Space needed: 4645 kB

Continue? [Y/n]
Get:1 https://termux.net stable/main aarch64 libunistring aarch64 1.3-1 [555 kB]
Get:2 https://termux.net stable/main aarch64 libidn2 aarch64 2.3.8-1 [105 kB]
Get:3 https://termux.net stable/main aarch64 libuuid aarch64 2.42.1-2 [14.8 kB]
Get:4 https://termux.net stable/main aarch64 wget aarch64 1.25.0-1 [285 kB]
Fetched 960 kB in 1s (654 kB/s)
Selecting previously unselected package libunistring.
(Reading database ... 19279 files and directories currently installed.)
Preparing to unpack .../libunistring_1.3-1_aarch64.deb ...
Unpacking libunistring (1.3-1) ...
Selecting previously unselected package libidn2.
Preparing to unpack .../libidn2_2.3.8-1_aarch64.deb ...
Unpacking libidn2 (2.3.8-1) ...
Selecting previously unselected package libuuid.
Preparing to unpack .../libuuid_2.42.1-2_aarch64.deb ...
Unpacking libuuid (2.42.1-2) ...
Selecting previously unselected package wget.
Preparing to unpack .../wget_1.25.0-1_aarch64.deb ...
Unpacking wget (1.25.0-1) ...
Setting up libuuid (2.42.1-2) ...
Setting up libunistring (1.3-1) ...
Setting up libidn2 (2.3.8-1) ...
Setting up wget (1.25.0-1) ...
~ $ wget https://mhmwmmhkwm-bot.github.io/my-website/
--2026-11-23 21:04:35--  https://mhmwmmhkwm-bot.github.io/my-website/
Resolving mhmwmmhkwm-bot.github.io (mhmwmmhkwm-bot.github.io)... 185.199.111.153, 185.199.109.153, 185.199.108.153, ...
Connecting to mhmwmmhkwm-bot.github.io (mhmwmmhkwm-bot.github.io)|185.199.111.153|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 4020 (3.9K) [text/html]
Saving to: ‘index.html.1’

index.html.1  100%   3.93K  --.-KB/s    in 0s

2026-11-23 21:04:36 (22.3 MB/s) - ‘index.html.1’ saved [4020/4020]

~ $ cat index.html.1
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>سجل مختبر Termux - الأمن السيبراني</title>
  <style>
    * {
      box-sizing: border-box;
    }
    body {
      font-family: system-ui, -apple-system, sans-serif;
      background: #0f172a;
      color: #f8fafc;
      margin: 0;
      padding: 20px;
      line-height: 1.7;
    }
    .container {
      max-width: 850px;
      margin: 0 auto;
      background: #1e293b;
      padding: 24px;
      border-radius: 12px;
      border: 1px solid #334155;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.35);
    }
    h1 {
      margin-top: 0;
      color: #38bdf8;
      font-size: 1.5rem;
    }
    p {
      color: #cbd5e1;
      margin-bottom: 18px;
    }
    pre {
      direction: ltr;
      text-align: left;
      background: #020617;
      color: #e2e8f0;
      padding: 18px;
      border-radius: 8px;
      border: 1px solid #1e293b;
      overflow-x: auto;
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: 0.88rem;
      line-height: 1.5;
      white-space: pre-wrap;
      word-break: break-word;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>مختبر الأمن السيبراني على Termux</h1>
    <p>توثيق للتجارب العملية المحلية داخل مجلد <code>~/lab_test</code> حول التحقق من سلامة الملفات (<code>sha256sum</code>) والبحث في السجلات (<code>grep</code>).</p>
    <pre>Welcome to Termux

Docs:       https://doc.termux.com
Community:  https://community.termux.com

Working with packages:
 - Search:  pkg search &lt;query&gt;
 - Install: pkg install &lt;package&gt;
 - Upgrade: pkg upgrade

Report issues at https://bugs.termux.com
~ $ lab_test
No command lab_test found, did you mean:
 Command aatest in package aalib
 Command datetest in package dateutils
 Command linktest in package mesa-demos from the x11-repo repository
 Command nandtest in package mtd-utils
 Command bltest in package nss-utils
 Command slaptest in package openldap
 Command locktest in package samba
~ $ mkdir lab_test
~ $ cd lab_test
~/lab_test $ echo "hello security lab" &gt; notes.txt
~/lab_test $
~/lab_test $ cat notes.txt
hello security lab
~/lab_test $ sha256sum notes.txt &gt; hash.txt
~/lab_test $ cat hash.txt
1f74c5870ab35133645b05493b5bc7a334ac78cdc04a6f1b87f084a329bc694e  notes.txt
~/lab_test $ echo "second line added" &gt;&gt; notes.txt
~/lab_test $ sha256sum -c hash.txt
notes.txt: FAILED
sha256sum: WARNING: 1 computed checksum did NOT match
~/lab_test $ cat &lt;&lt; 'EOF' &gt; auth.log
&gt; 10:01:12 LOGIN SUCCESS user=ali ip=192.168.1.10
&gt; 10:02:45 LOGIN FAILED user=admin ip=10.0.0.55
&gt; 10:02:48 LOGIN FAILED user=admin ip=10.0.0.55
&gt; 10:02:51 LOGIN FAILED user=admin ip=10.0.0.55
&gt; 10:05:10 LOGIN SUCCESS user=sara ip=192.168.1.22
&gt; 10:08:02 LOGIN FAILED user=root ip=10.0.0.55
&gt; EOF
~/lab_test $ grep "FAILED" auth.log
10:02:45 LOGIN FAILED user=admin ip=10.0.0.55
10:02:48 LOGIN FAILED user=admin ip=10.0.0.55
10:02:51 LOGIN FAILED user=admin ip=10.0.0.55
10:08:02 LOGIN FAILED user=root ip=10.0.0.55
~/lab_test $ grep "10.0.0.55" auth.log
10:02:45 LOGIN FAILED user=admin ip=10.0.0.55
10:02:48 LOGIN FAILED user=admin ip=10.0.0.55
10:02:51 LOGIN FAILED user=admin ip=10.0.0.55
10:08:02 LOGIN FAILED user=root ip=10.0.0.55
~/lab_test $ grep -i "failed" auth.log
10:02:45 LOGIN FAILED user=admin ip=10.0.0.55
10:02:48 LOGIN FAILED user=admin ip=10.0.0.55
10:02:51 LOGIN FAILED user=admin ip=10.0.0.55
10:08:02 LOGIN FAILED user=root ip=10.0.0.55
~/lab_test $ grep "SUCCESS" auth.log
10:01:12 LOGIN SUCCESS user=ali ip=192.168.1.10
10:05:10 LOGIN SUCCESS user=sara ip=192.168.1.22
~/lab_test $ grep -v "FAILED" auth.log
10:01:12 LOGIN SUCCESS user=ali ip=192.168.1.10
10:05:10 LOGIN SUCCESS user=sara ip=192.168.1.22
~/lab_test $</pre>
  </div>
</body>
</html>
~ $ sha256sum index.html.1
5111d2f60873a7660803478a314aedaed100f1cdaf6ca14c5322c425daa45fc1  index.html.1
~ $ ls -la
total 68
drwx------. 9 u0_a190 u0_a190 3452 Nov 23 21:04 .
drwxrwx--x. 4 u0_a190 u0_a190 3452 Nov 23 13:40 ..
-rw-------. 1 u0_a190 u0_a190 1442 Nov 23 20:55 .bash_history
-rw-------. 1 u0_a190 u0_a190  330 Nov 19 00:42 .bash_history.save
drwx------. 3 u0_a190 u0_a190 3452 Nov 23 00:05 .cache
drwx------. 2 u0_a190 u0_a190 3452 Nov 19 16:41 .cloudflared
drwx------. 3 u0_a190 u0_a190 3452 Nov 16 11:56 .config
-rw-------. 1 u0_a190 u0_a190   56 Nov 19 09:40 .gitconfig
drwx------. 2 u0_a190 u0_a190 3452 Nov 18 22:42 .ssh
-rw-------. 1 u0_a190 u0_a190  179 Nov 23 21:04 .wget-hsts
-rw-------. 1 u0_a190 u0_a190  100 Nov 16 13:02 ali.rb
-rw-------. 1 u0_a190 u0_a190  115 Nov 18 22:11 ali.rb.save
drwx------. 2 u0_a190 u0_a190 3452 Nov 22 15:24 downloads
-rw-------. 1 u0_a190 u0_a190 1922 Nov 23 00:45 facecheck.py.save
-rw-------. 1 u0_a190 u0_a190 1390 Nov 20 03:19 index.html
-rw-------. 1 u0_a190 u0_a190 4020 Nov 23 18:32 index.html.1
drwx------. 3 u0_a190 u0_a190 3452 Nov 23 19:53 lab_test
drwx------. 3 u0_a190 u0_a190 3452 Nov 19 09:40 mywebsite
~ $ ls -la
