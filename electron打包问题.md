[源内容下载目录](https://npm.taobao.org/mirrors/electron/11.1.1/)

*下载完后，需要挪动 `*.zip`文件和 `SHASUMS256.txt-11.1.1`文件到 `~/Library/Caches/electron` 内*
MAC 使用： 
```
electron-v11.1.1-darwin-x64.zip
```
win:
```
electron-v11.1.1-win32-x64.zip
```

下载问题：
1. 设置npm为华为云镜像
```
npm config set registry https://mirrors.huaweicloud.com/repository/npm/
npm cache clean -f
```
2. 设置浏览器引擎驱动镜像地址
```
npm config set chromedriver_cdnurl https://mirrors.huaweicloud.com/chromedriver
```
3. 设置Electron镜像地址
```
npm config set electron_mirror https://mirrors.huaweicloud.com/electron/
```
4. 设置electron_builder_binaries镜像地址
```
npm config set electron_builder_binaries_mirror https://mirrors.huaweicloud.com/electron-builder-binaries/
```

