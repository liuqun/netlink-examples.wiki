最初的样例代码来自英文博客:
- http://iijean.blogspot.com/2010/03/howto-get-list-of-network-interfaces-in.html
- https://gist.github.com/cl4u2/5204374

# Netlink 简介
Netlink socket 是一种 Linux 特有的套接字，用于实现用户进程与内核之间通信的一种特殊的进程间通信（IPC）方式，也是网络应用程序与内核通信的最常用的接口。
# 对比其他三种 API（系统调用、ioctl 及 proc 文件系统 API）Netlink 套接字 API 具有哪些优点？
- 为了使用 Netlink，用户仅需要在 include/linux/netlink.h 中增加一个新类型的 netlink 协议定义即可。
比如 `#define NETLINK_MYTEST 17` 然后，内核和用户态应用就能即时通过 socket API 使用该 Netlink 协议类型进行数据交换。但系统调用需要增加新的系统调用；ioctl 则需要增加设备或文件， 那需要不少代码；proc文件系统则需要在 proc 下添加新的文件或目录，那将使本来就混乱的 proc 更加混乱。
- Netlink 是一种异步通信机制，在内核和用户态应用之间传递的消息保存在 socket 缓存队列中，发送消息只是把消息保存在接收者的 socket 的接收队列，而不必等待接收者收到消息，但系统调用和 ioctl 则是同步通信机制，如果传递的数据太长，将影响调度粒度。
- 使用 Netlink 的内核部分能采用模块的方式实现，使用 Netlink 的应用部分和内核部分没有编译时依赖，但系统调用就有依赖，而且新的系统调用的实现必须静态地连接到内核中，他无法在模块中实现，使用新系统调用的应用在编译时需要依赖内核。
- Netlink 支持多播，内核模块或应用能把消息多播给一个 Netlink 组，属于该 Netlink 组的所有内核模块或应用都能接收到该消息，内核事件向用户态的通知机制就使用了这一特性，所有对内核事件感兴趣的应用都能收到该子系统发送的内核事件，在后面的文章中将介绍这一机制的使用。
- 内核能使用 Netlink 主动发起会话，但系统调用和 ioctl 只能由用户应用发起调用。
- Netlink 使用标准的 socket API，因此非常容易使用，但系统调用和 ioctl则需要更多教程和培训才能正确被使用。

# Netlink 相关中文博客
- Linux Netlink 编程 https://www.jianshu.com/p/073bcd9c3b08
- Netlink的简介及使用方法 http://blog.csdn.net/ganshuyu/article/details/30241313

# 英文参考教程
- Communicating between the kernel and user-space in Linux using Netlink Sockets: Source code reference
作者 Pablo Neira Ayuso
英文PDF教程 https://people.netfilter.org/pablo/netlink/netlink-libmnl-manual.pdf
配套源码 https://github.com/liuqun/networking-kernel-practice
