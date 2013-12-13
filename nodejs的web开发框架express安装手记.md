在Windows7下安装了nodejs，然后就可以安装express了，命令行里运行命令：

```
npm install -g express
```

命令行一直卡着不动。原来是被伟光正的大墙挡住了，设置一个npm镜像，运行命令：

```
npm config set registry http://registry.cnpmjs.org
```

如果这个镜像不可以(我遇到过```npm ERR! registry error parsing json```错误)，那试试[清华大学提供的npm镜像](http://npm.tuna.tsinghua.edu.cn/)：

```
http://npm.tuna.tsinghua.edu.cn/registry
```

设置完后再运行上面的```npm install -g express```就可以了。

另外《windows下NodeJs npm安装express及安装失败的问题：http://www.2fz1.com/?p=150》还介绍了如何在本地安装npm的方法。

在一个目录下创建express工程：

```
express expresstest
```
cd express

这时候运行：

```
node app.js
```

会报错:

```
module.js:340
    throw err;
          ^
Error: Cannot find module 'express'
    at Function.Module._resolveFilename (module.js:338:1
    at Function.Module._load (module.js:280:25)
    at Module.require (module.js:364:17)
    at require (module.js:380:17)

```

原来是找不到依赖，运行命令：

```
npm install -d
```

这样可以自动安装所有的依赖，再运行：

```
 node app.js
```

在浏览器里访问： http://localhost:3000/ 就可以了。

> 如果不成功，重头开始建立一个新的工程试一下