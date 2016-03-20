## 介绍
Stagefright是Android系统自2.2版本开始引入的一个多媒体库，用来处理系统中的音频、视频等信息，包括播放和提取多媒体文件中的metadata。该库运行在mediaserver进程中。
在系统开机时或扫描系统中的多媒体文件、提取metadata等，所以这系列漏洞形成无需用户交互即可触发漏洞代码的效果。

涉及的cve：`CVE-2015-1539`, `CVE-2015-3824`, `CVE-2015-3826`, `CVE-2015-3827`, `CVE-2015-3828`, `CVE-2015-3829`,`CVE-2015-3864`


### 参考：

1. [一步一步调通stagefright exploit](http://huntcve.github.io/2015/12/16/debug-stagefright-exploit/)
2. [Stagefright漏洞公告](http://drops.wooyun.org/papers/7558)
1. http://www.xda-developers.com/stagefright-explained-the-exploit-that-changed-android/
1. http://www.androidcentral.com/stagefright
1. [The Latest on Stagefright: CVE-2015-1538 Exploit is Now Available for Testing Purposes - See more at: https://blog.zimperium.com/the-latest-on-stagefright-cve-2015-1538-exploit-is-now-available-for-testing-purposes/#sthash.unO3ur0E.dpuf](https://blog.zimperium.com/the-latest-on-stagefright-cve-2015-1538-exploit-is-now-available-for-testing-purposes)
4. [The 'Stagefright' exploit: What you need to know](http://www.androidcentral.com/stagefright)
5. 

---
### PoC

- CVE-2015-1538:[An exploit for CVE-2015-1538-1--Google Stagefright ‘stsc’ MP4 Atom Integer Overflow Remote Code Execution](https://github.com/jduck/cve-2015-1538-1)
- CVE-2015-3864:[Integer Overflow Remote Code Execution source cod](https://www.exploit-db.com/exploits/38226/)