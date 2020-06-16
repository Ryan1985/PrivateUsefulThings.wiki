Rust───crates 国内镜像源配置


最近发现拉取 crates.io 仓库代码尤其慢，很多次超时导致引用库没法编译。这里可以切到国内镜像，配置如下：


找到当前用户目录下 /Users/baoyachi/.cargo/ 的.cargo 文件夹，进入.cargo 当前目录，在当前目下创建 config 文件 ，见下图，打开 config 文件，编写以下内容：


[source.crates-io]<br/>
registry = "https://github.com/rust-lang/crates.io-index"<br/>
replace-with = 'ustc'<br/>
[source.ustc]<br/>
registry = "git://mirrors.ustc.edu.cn/crates.io-index"<br/>


[原文链接](https://www.jianshu.com/p/652643aa13a9)