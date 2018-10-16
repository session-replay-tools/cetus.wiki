#### 1 相关文档的正确打开方式？

readme.md中对Cetus进行了初步的介绍，让大家了解Cetus是做什么的、它主要具备哪些功能特性，以及关于它的一些详细说明的链接和如何反馈给我们问题。

针对详细说明

a 如果是想快速了解Cetus的使用方法，可以参考“Cetus安装与使用”中

- 1.Cetus快速入门
- 2.Cetus安装说明
- 3.Cetus读写分离版配置文件说明
- 4.Cetus分库(sharding)版配置文件说明
- 5.Cetus启动配置选项说明
- 6.Cetus使用约束说明

b 如果是想进阶地学习如何使用Cetus，可以针对不同的版本，查看“Cetus安装与使用”中5-8的使用和管理手册

1) 针对读写分离版本可参考

- 7.Cetus读写分离版使用指南
- 8.Cetus读写分离版管理手册

2) 针对分库版本可参考

- 9.Cetus分库(sharding)版使用指南
- 10.Cetus分库(sharding)版管理手册

其中在使用指南中会详细介绍Cetus的安装部署步骤、可实现的功能、使用注意事项和应用示例，管理手册中会详细介绍Cetus管理插件的具体使用方法，更好地帮助大家了解Cetus

c 如果想了解Cetus架构与设计，可参考“Cetus架构与设计”中的“Cetus架构和实现”

d “Cetus发现的MySQL xa事务问题”中的“MySQL xa事务问题说明”介绍了在cetus测试过程中发现的MySQL的xa事务的bug，针对该问题，可参考“Cetus辅助”中的“Cetus xa悬挂处理工具”进行处理

e “Cetus辅助”中还有一些其他辅助说明，如果想了解Cetus如何使用改进过的mha实现高可用可参考“Cetus+mha高可用方案”，如果想打Cetus的rpm包可参考“Cetus rpm说明”

f “Cetus测试”提供了我们对Cetus的测试报告

Cetus的文档会不断完善，更方便大家快速的学习、部署、维护。

#### 2 Lvs集群部署下如何切换/维护Cetus？

当利用Lvs集群部署Cetus的情况下需要对Cetus进行维护时，需要在集群中先下掉要维护的Cetus，维护后再将其加入到集群中，步骤如下：

1 利用keepalived将需要维护的Cetus在Lvs集群中的权重改为0

2 确认Lvs集群中需要维护的Cetus权重变为0后，通过管理端口将该Cetus设为维护状态（执行指令：set maintain true）

3 在管理端口查看该Cetus的连接是否还处于事务中（执行指令：show connectionlist），确定并无处于事务中的操作(Trans字段为N)才可将其kill掉进行版本升级等维护操作

4 维护完成后，将新的Cetus起起来

5 利用keepalived将维护完成的Cetus在Lvs集群中的权重改回原来的权重

#### 3 Cetus自身的高可用方案，乐得目前使用的是什么？
Cetus自身的高可用，目前线上主要使用的是LVS。

#### 4 如果有无法识别的SQL，Cetus直接转发还是报错？
读写分离版本，无法识别的SQL直接发到主库；分库版本，直接报错。

#### 5 Cetus支持其他的数据库么？
Cetus与后端数据库的交互，使用的是MySQL协议，凡是支持MySQL协议的数据库，理论上Cetus都支持。

#### 6 Cetus读一致性是如何保障的？
同一个session，如果前一条SQL是DML且对数据产生了更新（effect_rows>0）,则随后的第一条SQL会自动路由主库，保证同一session写后立即读的数据一致。不同session，Cetus后续会开发一致性读方案，支持多session间的一致性读。

#### 7 乐得线上数据库sql_mode包含only\_full\_group\_by么？
MySQL实例的sql\_mode有设置only\_full\_group\_by；Cetus分库版本不支持sql_mode为only\_full\_group\_by。

#### 8 Cetus支持通过navicat访问proxy端口么？
支持。

#### 9 Cetus的admin接口支持Python么？
Cetus的admin接口目前已经适配了python的MySQLdb模块和pymysql模块。具体使用例子，可以参考[Cetus快速入门](https://github.com/Lede-Inc/cetus/blob/master/doc/cetus-quick-try.md) 。

#### 10 Cetus分库版本中如下配置为什么不行？
> proxy-backend-addresses=A:3306@data1,B:3306@data2,A:3306@data3,B:3306@data4

Cetus不支持一个后端同时属于两个组。假如只有两个后端，就分两个组即可。

#### 11 tb\_heartbeat是什么表？下面报错是什么原因？
 >2018-06-08 12:04:32: (message) Update heartbeat error: 1142, text: INSERT, UPDATE command denied to user 'xxx'@'1xxx.250' for table 'tb_heartbeat', backend: 1111:3306
 
 tb\_heartbeat是心跳表，主要用于监控主从延迟。上述报错是由于配置的default-username没有tb\_heartbeat表的权限，需要grant权限。详细例子可以参考[Cetus MySQL准备说明](https://github.com/Lede-Inc/cetus/blob/master/doc/cetus-mysql-prepare.md) 。
 
 
#### 12 下述报错是什么原因引起的？
 > 2018-06-08 11:10:21: (warning) no password for cetus_app, monitor will not work
 
 该报错主要是由于在users.json文件中没有配置default-username的密码信息。在users.json中配置对应的账号密码即可。
 
#### 13 下述报错是什么原因引起的？
 > 2018-06-08 11:22:39: (critical) proxy needs default username
 
 该报错是由于在proxy.cnf文件中没有配置default-username。在proxy.cnf中配置好对应的该参数，重启Cetus即可。
 
#### 14 Cetus有没有web界面来查看后端状态或是Cetus系统参数、状态？
 
 目前没有，但是Cetus提供了丰富的admin端口API，大家可以自行实现、接入运维平台。
 
#### 15 Cetus目前支持MySQL的版本有哪些？
 
 在使用Cetus分库版本时，由于需要分布式事务支持，因此建议使用5.7及其以上版本；读写分离版本5.6及其以上都可以。
 
#### 16 Cetus如何支持MGR？
 
将参数`group-replication-mode=1`即可。具体可以参考[启动配置选项](https://github.com/Lede-Inc/cetus/blob/master/doc/cetus-configuration.md)相关说明。

#### 17 增加了cetus的default-pool-size连接数，要不要修改mysql的连接数配置？
MySQL端的 max_connections 和 max_user_connections 需要根据 业务最大量 预估。Cetus的默认创建的连接数default-pool-size，只是该backend提供线上服务时，Cetus 预加载 的 默认连接数 。

#### 18 启动Cetus遇到如下问题，如何解决？
> [root@node3 cetus]# /opt/app/cetus/libexec/cetus --defaults-file=/opt/app/cetus/conf/proxy.conf --conf-dir=/opt/app/cetus/conf 
> 
> /opt/app/cetus/libexec/cetus: error while loading shared libraries: libmysql-chassis.so: cannot open shared object file: No such file or directory

启动Cetus时候，需要使用`bin/cetus`脚本来启动，正确启动命令如下：
> /opt/app/cetus/bin/cetus --defaults-file=/opt/app/cetus/conf/proxy.conf --conf-dir=/opt/app/cetus/conf

#### 19 proxy端口的用户如何配置？
proxy的登录账号配置方法两种：1 Cetus 启动前，配置在users.json中； 2 已经启动Cetus后，可以通过admin端口动态新增账号。

#### 20 启动Cetus，连接proxy端口报错`service unavailable`，如何自查？
首先，登录admin端口，执行命令`select * from backends`查看后端DB的状态是否是UP状态。这种报错情况下，DB状态应该不是UP状态。

然后查看Cetus启动日志，关注日志中的`critical`或`warning`日志信息。大多数该问题主要是由于默认账号default-username没有配置好。日志中报错信息：
> (critical) src/network-backend.c:388: no required password here for user:test

如果出现上述信息，需要在users.json中对test账号配置相关的密码，重启Cetus；或是admin端口动态配置账号信息。

#### 21 参数`master-preferred`作用是什么？
该参数设置为true时，仅路由到后端主库，除非利用注释强制走从库。

#### 22 视图的增删改查是否支持？
视图基本操作Cetus是支持的。

#### 23 一般Cetus的读写分离版本用的多还是分库版本用的多？
都有用，读写分离略多一些。

#### 24 `disable-sharding-mode`参数文档里没有说明，有什么作用？
该参数已经去掉了，请忽略。

#### 25 Cetus中有参数控制连接回收么？
默认多余的连接，只要不超过最大连接数，都会放入连接池中，连接池中的连接会有生存周期；如果设置了reduce-conn参数，则会关闭多余连接。

#### 26 结果集聚合这块，Cetus有什么创新点么？
凡是不适合数据库中间件处理的SQL，一律拒绝；剩下的，结果集一般都可以线性汇合，而且利用tcp stream特性，可以尽量降低对内存的消耗。结果集如果很大，必须采用tcp stream来避免oom发生。结果集合并这一块，在开源数据库中间件领域还是很领先的。

#### 27 Cetus启动时，默认创建的连接数，可以配置么？
可以，通过default-pool-size配置。

#### 28 Cetus连接池做了哪些优化呢？
Cetus在连接池这块做了很多优化，为MySQL和Cetus本身的角度考虑。

- 例如：减少后端并发连接数量
>比如分库版本：
>
>用户发送set autocommit = 0，事务1，commit，等待，事务2，commit，等待，事务3，commit

>cetus映射为：
>
>start transation，事务1，commit，等待，start transation 事务2，commit，等待，start transation 事务3 commit

当执行事务1的时候，一旦commit完成，就把后端连接放入连接池，方便复用。

- 例如：利用MySQL的local cache服务

在Cetus中，用户访问后端尽量避免切换连接。

#### 29 多个Cetus实例是如何区分的？用端口区分的么？
Cetus实例都是独立的服务（进程），每个Cetus进程实例，都是靠 IP+PORT来区分的。Cetus可以部署在同一台宿主机上，也可以部署到不同宿主机上（如容灾）。Cetus开放了admin端口和proxy端口。admin端口用来对Cetus进行配置、管理、监控；proxy端口用于业务连接进行正常的SQL存取。

#### 30 Cetus的keeplive是什么？
keeplive是Cetus的一个配置参数，配置该参数为true时候，Cetus崩溃的时，会将Cetus重新启动。

#### 31 Cetus中`default-pool-size`和`max-pool-size`的关系是什么？

default-pool-size是Cetus启动时，默认的预加载的线程池线程数量；max-pool-size是线程池最大允许的线程数量。默认情况下max-pool-size是default-pool-size 的两倍大小。

#### 32 mha只需要在master安装么？还是每台机器都要安装？
在master和node主机节点分别安装，可以参考文档[cetus + mha高可用方案](https://github.com/Lede-Inc/cetus/blob/master/doc/cetus-mha.md)。

#### 33 Cetus的xa悬挂处理工具，什么时候用？
如果只用到了 读写分离版本的话，不需要这个工具；如果使用了sharding版本的分库功能，需要使用这个工具。

#### 34 tcpdump如何抓包辅助定位Cetus问题？
可以参考[Tcpdump在数据库中的使用实践](https://mp.weixin.qq.com/s/b1XAtTYXs3ZjDpf_yy2ORw)。

#### 35 Cetus的内存管理有什么优化么？
Cetus内存管理建议使用tcmalloc，稳定且使用完的内存会自动释放。

#### 36 关于事务失败回滚 cetus 是怎么操作的？
假如有3个 mysql（不考虑主从）。这3台mysql承载均等数据，比如每台mysql 都承载500W数据，这个时候update、delete的操作范围比较大，会跨越的这3台mysql上操作。假如其中一台MySQL的操作失败了，这台失败的mysql事务理应会回滚，那么其他2台mysql如何处理事务？

如果都在一个事务内，有一台MySQL的操作失败了，所有参与分布式事务的操作都会回滚。

#### 37 Cetus运行时候top发现sy较高，是什么原因？
我们利用release版本，采用tcmalloc，性能跟oneproxy单线程对比了一下，性能差不多
性能越高，sy越高。sy较高多数是由于网络IO开销。

#### 38 cetus读写分离版连接池限制是总限制，还是单个实例的限制？
单个实例的限制。

#### 39 Cetus关闭除了kill，还有其他命令么？
目前暂时只是这样的，后面也许会考虑类似MySQL这种，加到service里。service mysql stop 其实也是通过kill pid做的，所以目前这中方式也没有问题，大家放心使用。

#### 40 如何确定Cetus链接的是不是tcmalloc库？
使用ldd命令查看Cetus链接的库中有没有tcmalloc，例如：

> ldd  /home/gaohaitao/cetus_install/libexec/cetus

#### 41 Cetus的读写分离版本和分库版本，计划合并一起么？
由于架构不太一样，短期没有考虑。

#### 42 Cetus分库版本如何进行扩容？
Cetus的扩容有专门的配套脚本工具，方案可以参考文章 [网易分片中间件cetus扩容方案](https://mp.weixin.qq.com/s/b_O3R1jKLz5KN0Xt3GXZYA)。

#### 43 Cetus是否支持分表，未来是否有支持计划？
Cetus目前不支持分表，近期也不会支持。

#### 44 目前Cetus扩容方案中，需要停掉线上业务么？
现在是需要短暂的停一段时间线上业务；完全不停机的迁移，有点复杂，而且风险不好控制。

#### 45 Cetus目前是单线程的么？有支持多线程的计划么？
Cetus目前是单进程的。目前在开发多进程版本，而非多线程。多线程版本开发参考Nginx，使用内核3.9的SO_REUSEPORT机制，完美解决短连接性能瓶颈问题。

#### 46 Cetus支持域名访问么？
域名应该是支持的。

#### 47 MySQL集群的主库高可用是怎么保证的？

目前MySQL高可用是通过MHA保障的，相关的脚本也已经开源。目前Cetus也支持MGR单主模式，后端集群是MGR时，不再需要MHA保证主库包可用。

#### 48 后端MySQL集群主从变更，Cetus可以动态变更IP指向么？
支持的，可以通过admin端口对Cetus主从IP进行变更。

#### 49 golang语言Cetus支持么？
Cetus与客户端交互通过MySQL协议，所以支持任何使用MySQL协议的客户端语言进行访问。

#### 50 Cetus分库配置中的“MySQL组”是什么意思？例如groupA/groupB?
一个mysql组代表一个分片。如果只有一个mysql主库，那么这个组就代表这个主库；如果是一主多从，那么这个组代表的是一主多从。每个组里面1个或多个实例，数据是一样的。

#### 51 Cetus使用sysbench等工具压测过么？
可以看下我们的测试报告：[Cetus 测试报告](https://github.com/Lede-Inc/cetus/blob/master/doc/cetus-test.md)。

#### 52 Cetus中的白名单和黑名单逻辑是怎样的？为什么我设置了一个白名单，但是用其他IP登录，仍然可以登录？
关于Cetus的IP白名单和黑名单的逻辑大概是这样： 客户端的IP，首先检测是否在白名单，如果在，则允许连接；若不在，则检测是否在黑名单，如果在黑名单，则被拒绝。如果既不在黑名单又不在白名单，则**默认允许**。 

可以尝试在设置白名单基础上，设置黑名单如下：
>  add deny_ip proxy *;

#### 53 MySQL中账号授权的时候，IP需要授权Cetus的IP？

是的。因为app连接Cetus，Cetus再连接DB，所以DB中的授权IP需要设置Cetus的IP，如果多个Cetus，需要设置多个。Cetus不支持IP透传。

#### 54 我现在要创建用户通过读写分离访问后端数据库，授权的白名单和授权该怎么做？

在Cetus中，账号大体可以分两类：1 监控后端DB状态的账号(default-username) 2 业务端访问DB存取数据的账号。这两类账号都需要：1 在Cetus的users.json中配置 2 在MySQL中进行授权。 第2类账号的MySQL端授权根据业务访问的库表进行授权就行，注意授权时，IP授予Cetus的IP（user@'cetus-ip'）。MySQL目前支持IP白名单(show allow_ip proxy;)用来限制客户端连接Cetus，目前已经支持IP段的设置。IP白名单不设置，则对客户端IP无限制，如果设置了，则只允许在IP白名单中的客户端IP访问。

#### 55 每次增加新用户，授权都需要修改users.json配置文件，而后重启？
可以不用重启，直接登录Cetus的admin端口执行命令： update user\_pwd set password='xx' where user='<name>' 和 update app\_user\_pwd set password='xx' where user='<name>' 动态的增加账号信息就可以，实时生效，且自动保存到users.json中。

#### 56 Cetus新添加用户的时候，发现只有update命令，没有insert命令，如何新添加用户？
这里的 update 命令虽然是“update”，但是当没哟匹配的条件时，功能类似“insert”。

#### 57 配置如下，为啥配置了2个只读从库，Cetus的admin端口查看时却只有一个从库？
配置如下：
> proxy-read-only-backend-addresses=10.10.240.203:3306
> 
> proxy-read-only-backend-addresses=10.10.240.146:3306

Cetus读取配置文件*.conf时，如果有相同的配置项（例如proxy-read-only-backend-addresses），会以后面的配置项的值为准，因此只会显示最后一条配置信息。多个从库只需要用逗号隔开，这样配置从库：
> proxy-read-only-backend-addresses=10.10.240.203:3306,10.10.240.146:3306

#### 58 MySQL集群不是主从，也需要配置延迟检测库么？
不需要。如果MySQL集群不是主从，配置文件中不需要配置check-slave-delay。如果配置了该参数，就需要配置延迟检测库，不然日志中会循环报错。

#### 59 日志中报错monitor will not work，如何处理？
报错信息如下：
> 2018-05-19 21:19:30: (warning) no password for cetus_app, monitor will not work。

该问题主要是由于users.json文件中没有配置cetus_app的密码，需要在users.json中配置正确的账号信息，重启Cetus即可。

#### 60 Cetus目前支持PXC或Galera么？
没有适配过，后续会考虑。

#### 61 Cetus能够在Windows上安装么？
目前没有适配Windows，可以装一个虚拟机玩玩。

#### 62 Cetus支持/\*master\*/sql 这种注释方式么？
cetus支持的注释比较多，有主从选择、分库路由、单机事务等，所以用了统一的键值形式，便于使用也便于解析，避免出错，master这种形式现在不考虑支持。前Cetus 强制读路由 主库，可以 SELECT /\*#mode=READWRITE\*/ XXX;

#### 63 cetus的连接池，执行过事务的连接，会在client端断开连接的时候被关掉，不会放回连接池里复用，现在是这样的吗?
正常情况还是复用的，如果事务出错了，会关掉后端连接。

#### 64 为什么Cetus分库版本建议使用MySQL5.7版本？
MySQL 5.7对于分布式事务的支持变得完美了，而且修复了需要相关的bug。可以参考该文章： [MySQL 5.7 完美的分布式事务支持](https://blog.csdn.net/skiof007/article/details/52912062)。

#### 65 读写分离模式下，客户端连接cetus proxy端，开多个连接。这种情况下，只读操作，会在多个read-only backend实例之间循环吗。我测试了下，好像只能固定连接某个read-only backend。反过来问，有办法实现多个read-only backend的轮训读取吗？

单个前端使用，会保持后端连接，也就是（前端连接 + 后端连接）这个pair尽量不切换，减少切换带来的开销。但整体上，前端的众多请求到后端的配对过程是有轮询的，以保证后端只读库均匀使用。

#### 66 主从延迟过大，对Cetus有什么影响么？

主从延迟影响有几个：1）如果读请求发到从库，查到的数据不是最新的。2)如果cetus配置了主从延迟达到阈值，读请求就发到主库，那么主库会承担所有的读流量。3）如果延迟的时候主库挂了，mha做切换前需要先把数据追平。

#### 67 Cetus用什么语言开发的，Python？
Cetus使用C开发的，辅助脚本有些是Python。

#### 68 plugins/proxy/proxy-plugin.c:160, con:0x17faa00 read query result timeout, sql:SELECT   这个需要延长哪个超时？
尝试修改下proxy-read-timeout参数。

#### 69 一个cetus就可以把读写分离，为什么还要多个cetus客户端呢？是为了高可用吗？
Cetus本身的高可用。

#### 70 如何连接Cetus的proxy端口？需要特殊配置么？
怎么连接原生MySQL，就怎么连接Cetus。


#### 71 tcmalloc如何安装？

centos上一般如下安装：
> yum install google-perftools.x86_64

#### 72 Cetus支持没有where条件的delete、update阻断么？
目前不支持，以后会考虑。

#### 73 sql注入的问题有没有方案？
这个功能也会加入的，安全防御这方面，凡是大家提的需求，我们会认真考虑的。

#### 74 我们现在还是用的比较传统的那种读写分离，一主多从，如果写的压力比较大，不知道中间件能不能解决？
cetus有读写分离和分片版本，分片版本能解决写压力大的问题。

#### 75 现在是否已经支持admin动态修改的配置，保存到配置文件中？
Cetus目前已经支持admin端命令：save settings;用于将动态修改的参数保存到配置文件。

#### 76 我通过参数开启tcp stream，结果就是 Cetus CPU 为100，后端 DB CPU 为 230 左右，想问下这个现象是因为 tcp stream 吗？
现象正常。一个sql请求，主要的查询压力在数据库端，数据库的cpu使用率高是正常的。

#### 77 如果默认访问一个节点， 是用普通的事物 还是 还是用分布式事物？
介于普通事务和分布式事务之间，开销会大大小于分布式事务。单个节点为啥不用 普通事物呢？因为当你看到第一条语句的时候，你并不知道后面的sql语句是否会访问其它的节点，只有commit的时候，才能确认。

#### 78 mgr不是支持多节点写吗或者单节点写， 那加cetus 是什么作用？
single-primary mode 下，整个mgr集群也是一主多从的结构。只不过之前主库高可用，使用mha做保障；开启mgr后，mgr自己内部保证主高可用。因此，single-primary mode 下，cetus同样可以提供读写分离，数据分片等各种功能。

#### 79 Cetus分布式事务做了哪些优化呢？
如果仅仅访问一个node，那么就会利用这个one phase来优化性能，一阶段提交。

#### 80 我们公司流量也非常大，能用cetus么？
大流量场景下，Cetus可以部署多个实例。

#### 81 你们开发人员都是在网易工作么，这个有在网易内部系统中使用吗？
都是网易开发人员，全职开发，网易乐得大量项目使用，分库版本，目前据我所知，4个项目在使用，后续还会应用于更多的系统中。

#### 82 我这样部署，总是提示(critical) vdb partition count not equal to number of groups，什么原因呢？
配置文件如下：
> proxy-address=IP:1234
> proxy-backend-address=IP:3306@data1

这个选项是个复数形式：proxy-backend-addresses，就算你只配一个，它还是复数形式。

#### 83 请教下，make install的时候提示下面的错误信息，怎么解决啊？
报错信息如下：
> 在包含自 /data/cetus-master/src/chassis-mainloop.c：45 的文件中:
> 
>/data/cetus-master/src/network-mysqld.h:39:19: 错误：mysql.h：没有那个文件或目录
>
In file included from /data/cetus-master/src/chassis-mainloop.c:45:
/data/cetus-master/src/network-mysqld.h:195: 错误：字段‘command’的类型不完全

> /data/cetus-master/src/network-mysqld.h:619: 错误：字段‘cur_command’的类型不完全
> 
> make[2]: *** [src/CMakeFiles/mysql-chassis.dir/chassis-mainloop.c.o] 错误 1
> 
> make[1]: *** [src/CMakeFiles/mysql-chassis.dir/all] 错误 2
> 
> make: *** [all] 错误 2

可能没有安装mysql-devel。

#### 84 启动Cetus时，报错json格式不对，什么原因？
报错信息：
> 2018-03-30 19:51:45: (critical) JSON format is not correct!
> 2018-03-30 19:51:45: (critical) sharding configuration load error. exit program

users.json使用的cJSON库，不支持注释。上述问题应该是注释导致的。

#### 85 启动Cetus时候报错，无法加载共享库，是什么问题？
报错信息：
> /data/home/kidzhang/cetus-master/libexec/cetus: error while loading shared libraries: libmysqlclient.so.20: cannot open shared object file: No such file or directory

使用下面命令，看一下链接的库的实际路径，然后建立软链。

> ldd  libexec/cetus | grep mysql 

#### 86 mysql集群配合mha，当主库挂了，mha自动切换后，cetus能自动识别新主库吗？
cetus这个方案 可以，详见文档：[cetus + mha高可用方案
](https://github.com/Lede-Inc/cetus/blob/master/doc/cetus-mha.md)。

#### 87 连接不上Cetus的proxy端口，原因是什么？
报错信息：
> ERROR 1045 (28000): Access denied for user jack@192.168.1.162:35661 (using password: YES)

排查时，在Cetus所在机器上，使用相同的账号直连MySQL，确保该账号已经在MySQL端授权。授权没问题，检查下users.json文件中是否配置正确。

#### 88 cetus存储过程支持好吗？
存储过程没有做大规模测试。因为我们这逻辑都是在应用端实现，mysql禁止使用存储过程的。

#### 89 Cetus分片规则只有hash 和range吗？
是的。

#### 90 cetus自带连接池吗？
连接池 肯定是标配，cetus是有的，而且做了一些优化。连接池目的主要有这几点：1 对DB屏蔽 客户端连接数的波动，使得DB连接数小于客户连接数（连接复用）且维稳在一定的数量上 ，保证DB性能稳定；2 减少与DB新建连接时TCP握手造成的耗时 等等。

#### 91 cetus稳定性怎么样啊？性能怎么样啊？
github上面有测试文档，稳定性如何，可以利用tcpcopy进行流量复制来检验：
https://github.com/session-replay-tools/mysql-replay-module。

#### 92 启动Cetus的时候已经配置了default_username，但是还提示没有配置，，什么原因？
报错信息：
> [root@mysql8 bin]# ./cetus --defaults-file=../conf/proxy.conf
> [root@mysql8 bin]# 2018-03-27 15:50:42: (critical) proxy needs defaults username.

配置文件中配置：
> default_username=admin



变量名字写错了，Cetus无法识别。配置文件中的变量名字中，一律是中划线!

#### 93 如果cetus 使用的不是分表的版本， 中间件还需要排序操作吗？
不需要，排序操作是由MySQL处理的。cetus自身除了做线性排序，其它对结果集的各种排序都是拒绝的。

#### 94 mha 和 cetus 如何结合使用呢？主库切换后cetus会自动切换么？相关是否已经开源？
这次一起全部开源，作为整体解决方案。如果不使用我们提供的，你也可以根据你自己的 高可用 环境，自己定制化开发也是可以的。

#### 95 Cetus目前支持多主么？
不支持。

#### 96 sharding模式，下面列出的语句支持么？
> select * from (select col1,col2 from shard_table where col3 = value and col4 =value order by col2 desc limit 100) as temp group by col1 order by col2 desc limit 20;

不支持，这种类似的语句，直接拒绝了。

#### 97 cetus 支持多表join么？
只要不跨多个库的join，都支持，如果实现跨多个库的join，这种就容易带来新的坑，性能抖动。

#### 98 扩容时，新恢复出的实例，包含不需要的冗余数据，这些冗余数据如何清除，手工？
嗯，荣誉数据需要手工删除。

#### 99 cetus支持mariadb等分支么？
Cetus与后端DB是通过MySQL协议交互的，协议一样，都支持。

#### 100 你们说的XA，是不是不需要代码干什么事情，在跨库的时候你们给自动加了分布式事务了，开发人员没有任何感知？
对，只要确保分布式事务比例不要太高，业务方面设计合理。

#### 101 Cetus的分布式事务，怎么实现的？
使用的是mysql的xa机制，用户发送普通的sql语句，我们转换成xa语句，对用户透明。

#### 102 Cetus中时间相关的变量的单位都是什么？
| 参数      |    含义 |    单位 |
| :--------: | :--------:| :--------:|
| max-alive-time  | 后端连接最大存活时间 | 秒 |
| slave-delay-down     |   从库延迟超过该值，状态将被设置为DOWN | 秒 |
| slave-delay-recover      |  从库延迟少于该值，状态将恢复为UP | 秒 |
| default-query-cache-timeout      |   设置query cache的默认超时时间 | 毫秒 |
| default-client-idle-timeout      |   客户端最大空闲时间 | 毫秒 |
| long-query-time      |   慢查询记录阈值 | 毫秒 |
| proxy-connect-timeout      |   连接超时 | 秒 |
| proxy-read-timeout      |   读超时 | 秒 |
| proxy-write-timeout      |   写超时 | 秒 |

各个参数的相关说明，可以详见[启动配置选项](https://github.com/Lede-Inc/cetus/blob/master/doc/cetus-configuration.md)文档。

#### 103 Cetus配置了`group-replication-mode=1`，但是MGR集群主节点故障，Cetus没有检测出来，日志没有特别报错，是什么原因？
日志如下：
> 2018-06-26 11:15:19: (message) starting cetus 1.0.0
>
> 2018-06-26 11:15:19: (message) glib version: 2.28.8
>
> 2018-06-26 11:15:19: (message) libevent version: 1.4.13-stable
>
> 2018-06-26 11:15:19: (message) config dir: /usr/local/cetus/conf
>
> 2018-06-26 11:15:19: (message) read 3 users
>
> 2018-06-26 11:15:19: (message) src/cetus-master/src/chassis-unix-daemon.c:127: [angel] we try to keep PID=11635 alive, nprocs:0
>
> 2018-06-26 11:15:19: (message) plugin proxy 1.0.0 started
>
> 2018-06-26 11:15:19: (message) plugin admin 1.0.0 started
>
> 2018-06-26 11:15:19: (message) set default pool size:20
>
> 2018-06-26 11:15:19: (message) set max pool size:300
>
> 2018-06-26 11:15:19: (message) set max resp len:2097152
>
> 2018-06-26 11:15:19: (message) set max alive time:3600
>
> 2018-06-26 11:15:19: (message) src/cetus-master/src/mysql-proxy-cli.c:572:set merged output size:8192
>
> 2018-06-26 11:15:19: (message) src/cetus-master/src/mysql-proxy-cli.c:575:set max header size:65536
>
> 2018-06-26 11:15:19: (message) set client_found_rows false
>
> 2018-06-26 11:15:19: (message) src/cetus-master/src/mysql-proxy-cli.c:589:xa_log_detailed false
>
> 2018-06-26 11:15:19: (message) monitor thread is disabled

日志中显示，监控线程被禁用了。如果监控线程被禁用，就不会监控MGR的node的变化。检查下，配置文件中是否配置了disable-threads=true。如果配置了该参数，去掉该参数，重启Cetus即可。

#### 104 单点全局表的作用是什么？
单点全局表，当时是为了规避有些表频繁修改，防止分布式事务过于频繁。

#### 105 能直接在cetus上建表吗？
可以的，cetus在各个分片都会执行建表语句

#### 106 没在sharding.json配置的是不是就是全局表？
是的。

#### 107 什么是全局表？
全局表的意思是指这个表在每一个group都有一份数据一样的表，全局表数据的插入和更新，是通过分布式事务保证的。

#### 108 只有少数的表需要join,建表默认为single_table，会不会更好？建表都默认为全局表，数据会不会太冗余了？
这个要看具体的业务场景。有些业务是join需求比较多，或者是无法确定某些表是否以后都不需要join，那么默认全局表比较好。如果表插入，更新不频繁，做成全局表也无妨。

#### 109 分片版数据导入必须指定字段名吗？
是的，否则cetus不方便判断。

#### 110 对表的分片规则，pkey是INT类型，如果是hash方式,  是取模的方式吗，比如ID%NUM?
是的，取模。分片键的类型如果是string类型的话，会有相应的方法，转换成int64，再取模。

#### 111 set global sql_mode 会对所有分片有效吗？
set global指令对于中间件，目前是不支持的，如果cetus访问的后端连接切换到其它后端连接，就需要补充上set指令，对连接高效共享使用是不利的。

#### 112 tcpdump抓包命令一般是什么？
> tcpdump -i any tcp and port cetus端口号 or mysql端口号 -s 0 -w mysql.pcap

#### 113 cetus+MGR时，发现MGR集群状态都正确，但是cetus上DB的状态均是deleted，大概率什么原因？

cetus机器上，无法解析MGR集群中的各个节点的域名。

#### 114 cetus+MGR部署时，需要注意哪些？

1 default-username要有performance_schema表的权限;

2 cetus中药配置好MGR各个节点的域名解析。

#### 115 cetus分库版能支持多层架构不？ cetus后端依然是cetus？

都是标准的MySQL协议，应该是支持的

#### 116 什么情况会导致cetus：network-conn-pool-wrap.c:82:the server decided to close the connection

这个日志说明，是DB主动断开了连接。

#### 117 default-pool-size最小值可以配置成多少？
该值最小只能配置成10，如果配置小于10，则实际默认成10。

