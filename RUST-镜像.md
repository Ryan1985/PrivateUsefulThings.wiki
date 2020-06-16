Rust───crates 国内镜像源配置


最近发现拉取 crates.io 仓库代码尤其慢，很多次超时导致引用库没法编译。这里可以切到国内镜像，配置如下：


找到当前用户目录下 /Users/baoyachi/.cargo/ 的.cargo 文件夹，进入.cargo 当前目录，在当前目下创建 config 文件 ，见下图，打开 config 文件，编写以下内容：


`[http]`


`# 代理设置`


`proxy = "127.0.0.1:1080"`


`check-revoke = false`



`[https]`


`# 代理设置`


`proxy = "127.0.0.1:1080"`


`check-revoke = false`



`[source.crates-io]`


`registry = "https://github.com/rust-lang/crates.io-index"`



`# 指定镜像(下面几个里选一个)`


`replace-with = 'rustcc2'`



`# 清华大学`


`[source.tuna]`


`registry = "https://mirrors.tuna.tsinghua.edu.cn/git/crates.io-index.git"`



`# 中国科学技术大学`


`[source.ustc]`


`registry = "git://mirrors.ustc.edu.cn/crates.io-index"`



`# 上海交通大学`


`[source.sjtu]`


`registry = "https://mirrors.sjtug.sjtu.edu.cn/git/crates.io-index"`



`# rustcc社区`


`[source.rustcc0]`


`registry = "https://code.aliyun.com/rustcc/crates.io-index.git"`



`[source.rustcc1]`


`registry="git://crates.rustcc.cn/crates.io-index"`



`[source.rustcc2]`


`registry="git://crates.rustcc.com/crates.io-index"`





[原文链接](https://www.jianshu.com/p/652643aa13a9)