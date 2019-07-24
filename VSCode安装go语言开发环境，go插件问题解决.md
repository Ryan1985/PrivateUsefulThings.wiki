win10 + GOLANG + VSCODE 
[新方法](https://studygolang.com/articles/22135#reply0)

***

在安装go插件时，会自动更新很多依赖库文件，都是从Github更新下来，但是因为Github的文件中，多有应用go官网中的文件，导致，因为网络缘故，不能直接下载，导致安装失败，如下：
<br/>
<br/>Installing github.com/nsf/gocode SUCCEEDED
<br/>Installing github.com/uudashr/gopkgs/cmd/gopkgs SUCCEEDED
<br/>Installing github.com/ramya-rao-a/go-outline FAILED
<br/>Installing github.com/acroca/go-symbols FAILED
<br/>Installing golang.org/x/tools/cmd/guru FAILED
<br/>Installing golang.org/x/tools/cmd/gorename FAILED
<br/>Installing github.com/fatih/gomodifytags SUCCEEDED
<br/>Installing github.com/haya14busa/goplay/cmd/goplay SUCCEEDED
<br/>Installing github.com/josharian/impl FAILED
<br/>Installing github.com/rogpeppe/godef SUCCEEDED
<br/>Installing sourcegraph.com/sqs/goreturns FAILED
<br/>Installing github.com/golang/lint/golint FAILED
<br/>Installing github.com/cweill/gotests/... FAILED
<br/>Installing github.com/derekparker/delve/cmd/dlv SUCCEEDED
<br/> 
<br/>8 tools failed to install.
<br/>这些失败的库，不是没有下载下来，而是以来的文件在go官网上，导致失败。以下为解决办法，
<br/>1、在%GOPATH%\src\ 目录下，建立golang.org 文件夹，并再新建x文件夹。  目录为 "%GOPATH\src\golang.org\x\"
<br/>2、完成目录切换后，开始下载插件包：
<br/>git clone https://github.com/golang/tools.git tools
<br/>3、执行完以后，会多一个tools文件夹。
<br/>4、打开vsCode终端，切换到 终端，进入“%GOPATH”目录,执行 
<br/>go install github.com/ramya-rao-a/go-outline
<br/>
<br/>go install github.com/acroca/go-symbols
<br/>
<br/>go install golang.org/x/tools/cmd/guru
<br/>
<br/>go install golang.org/x/tools/cmd/gorename
<br/>
<br/>go install github.com/josharian/impl
<br/>
<br/>go install github.com/rogpeppe/godef
<br/>
<br/>go install github.com/sqs/goreturns
<br/>
<br/>go install github.com/golang/lint/golint
<br/>
<br/>go install github.com/cweill/gotests/gotests
<br/>
<br/>go install github.com/ramya-rao-a/go-outline
<br/>
<br/>go install github.com/acroca/go-symbols
<br/>
<br/>go install golang.org/x/tools/cmd/guru
<br/>
<br/>go install golang.org/x/tools/cmd/gorename
<br/>
<br/>go install github.com/josharian/impl
<br/>
<br/>go install github.com/rogpeppe/godef
<br/>
<br/>go install github.com/sqs/goreturns
<br/>
<br/>go install github.com/golang/lint/golint
<br/>
<br/>go install github.com/cweill/gotests/gotests
<br/>
<br/>按此方法，可以安装成功。
<br/>
<br/>参考博文：
<br/>
<br/>http://www.pythonsite.com/?p=429
<br/>
<br/>http://blog.csdn.net/langzi7758521/article/details/51313521
<br/>
[原文地址](https://blog.csdn.net/yo_oygo/article/details/79065966)