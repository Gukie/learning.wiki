## refer
- https://www.cnblogs.com/molao-doing/articles/6379216.html

## SNAPSHOT vs RELEASE

- SNAPSHOT, 是不稳定版，开发板
- RELEASE，是稳定版，发布版

### Maven对这两个版本的支持
- SNAPSHOT版本，如果本地有的话，每一次编译打包的时候，都会从仓库中下载最新的jar，所以就不用担心使用的code不是最新的
- RELEASE版本，如果本地有的话，版本没有更新，则不会从仓库中下载，所以每一次有新的东西RELEASE，最好都升级一下version