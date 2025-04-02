vbox官网用静态网站引擎 [Hugo](https://gohugo.io/) 构建。

1.  安装 hugo

    Hugo 具有跨平台、易安装的特点。

    对于Linux & Windows 用户，直接到 [Release](https://github.com/gohugoio/hugo/releases) 页面下载平台对应的安装包，解压得到一个二进制文件，即可使用。

    Ubuntu 用户：

        sudo apt-get install hugo
    推荐[hugov0.97.3](https://github.com/gohugoio/hugo/releases/tag/v0.97.3)  Windows版本：[hugo_extended_0.97.3_Windows-64bit.zip](https://github.com/gohugoio/hugo/releases/download/v0.97.3/hugo_extended_0.97.3_Windows-64bit.zip)

2.  下载网站源码

    ```
    git clone https://github.com/geovbox/geovbox.com.git
    cd geovbox.com/
    ```

3.  执行 `git pull` 获取网站源码的更新
4.  终端执行 `hugo server`或者`hugo server --disableBrowserError` 然后浏览器打开 `localhost:1313` 即可在本地查看网页效果
5.  查看修改，加入提交并评论
    ```
    git status
    git add .
    git commit -m "第一次提交"
    ```
    
5.  将修改后的网页源码推送到 GitHub。
    

    能够推送到 GitHub 的前提是有本repo的写权限。
    ```
    git push
    ```

    网页会自动更新。

6. 打标签
   
   ```
   git tag -a V1.0 -m "version 1.0 released"
   git push origin V1.0
   #删除标签
   git tag -d V1.0
   git push origin :refs/tags/V1.0
   #查看标签
   git tag
   ```
   [学习更多标签操作](https://blog.csdn.net/lmj19851117/article/details/79670656)

**注意**：使用 `travis-ci` 需要设置好环境变量 `GH_TOKEN` ，`master` 存放网站源码， `ph-pages` 存放网站的 `html` 代码，由 `travis-ci` 自动构建提交到 `ph-pages` 分支。