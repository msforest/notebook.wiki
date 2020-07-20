<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [DNS loopup](#dns-loopup)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

> 域名系统：把人类可读的域名解析成计算可读的 ip 地址，属于应用层协议。ARPA 协议：反向 dns 查询

**域名（Domain Names)**

域名是便于人类记忆的名词，像 `www.github.com`.由 ICANN 负责管理全球域名

**顶级域名（Top Level Domain)**

域名最后一部分是顶级域名，`.cn`是顶级域名；常见顶级域名有：

- com - 商业网站
- gov - 政府网站
- edu - 教育网站
- org - 非营利机构组织
- mil - 军事网站
- cn - 国家域名缩写

**二级域名（Second Level Domain)**

**子域名（Sub Domain)**

见名知义

**域名服务器（Name Server)**

存储着域名和 ip 之间的映射

**A Record**

Address record. IPv4 地址映射到域名的关系

**AAAA Record**

IPv6 与域名之间的映射

**CNAME**

Canonical Name record. CNAME 记录将一个域建立为另一个域的别名

**Alias Record**

**MX Record**

Mail Exchange Record

### DNS loopup

![dns lookup](dist/dns.png)

**PS**

- [how dns works](https://howdns.works)
- [dns simple](https://support.dnsimple.com/categories/dns/)
