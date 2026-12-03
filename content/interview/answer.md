


## 浏览器输入地址，到页面展示的详细细节（越详细越好

    1. 对输入地址的格式判断，以及补全
    2. DNS解析到真实ip
        浏览器DNS缓存-系统缓存以及host文件（优先级更高）- 本地DNS服务器（运营商DNS）
        都没查到开始迭代查询 根域名服务器-顶级域名服务器-权威域名服务器 
        逐层回传+缓存， 本地DNS服务器和浏览器会缓存这个域名解析记录

    3. 浏览器拿到ip地址，建立TCP连接，通过三次握手
        客户端发送SYN，服务端返回SYN+ACK，客户端返回ACK  三次握手，准备继续
    
    3.1 如果是https，还需要建立TLS连接
        客户端发送他自己支持的TLS版本，加密套件列表，以及生成的随机数client_random（加密用的数据）
        服务端接受后，选定 TLS 版本、加密套件、server_random，返回证书（含公钥、域名、CA 签名）
        客户端进行证书的校验，看有没有过期
        客户端生成**预主密钥 pre-master-secret**，用服务端公钥加密发给服务器
        服务端用私钥解密，得到预主密钥
        双方根据**server_random**、**client_random**、**pre-master-secret** 生成**master-secret**，后续通信用这个密钥进行对称加密

    4. 客户端组装http请求头，发送给服务器
        Cookie 会自动带上（同源策略）

        协议层的差异

        HTTP/1.1：每个域名浏览器最多约 6 条并发连接，请求排队；队头阻塞在应用层。
        HTTP/2：一条 TCP 连接上多路复用（stream），HPACK 头压缩；解决了应用层队头阻塞，但 TCP 层丢一个包，所有 stream 都得等重传。
        HTTP/3：QUIC 跑在 UDP 上，握手和 TLS 1.3 合并（1-RTT，恢复 0-RTT），stream 之间独立，丢包不再互相拖累——TCP + TLS 的两轮往返在这里合成了一轮。

    5. 服务器处理请求，组装相应头，返回响应
        状态码： 200、301、302、304、404、500
        响应头：Content-Type、Content-Length、Set-Cookie、Cache-Control、ETag、Last-Modified、Expires、Location
        响应体：HTML、JSON、图片、视频、音频
            
            典型链路：CDN/反向代理 → 负载均衡 → 应用 → 缓存/数据库。
            Nginx/CDN 边缘先查缓存，命中直接返回（此时 TTFB 可以低到 20ms 内）。
            未命中回源，Nginx 做.terminate TLS、限流、gzip/brotli 压缩，转发给 upstream。
            应用进程处理：session 校验、参数解析、查 Redis、查 DB、模板渲染或 API 组装。

            响应回来时的关键响应头：
                Content-Type: text/html; charset=utf-8 —— 浏览器靠它决定"渲染还是下载"；
                Content-Encoding: br —— br 比 gzip 对 HTML/JS 再省 15–25%；
                Cache-Control: public, max-age=300 —— 决定下次访问走哪条缓存路径；
                Transfer-Encoding: chunked —— 没有总长度，边生成边发送。

    6. 浏览器接收请求
        识别 Content-Type，决定是渲染还是下载
        校验缓存策略：看是否可以直接走缓存，不解析
        如果遇到301重定向，重发请求

    7. 浏览器接收到 html , 开始渲染页面
        1. 解析 html

    配套：**预扫描器 Preloader**
    HTML 解析的时候，浏览器后台单独开一个预扫描线程，提前扫描 HTML 里的资源链接，提前发起请求，不用等主线程解析到标签，并行加载，提升速度。

            浏览器的html解析器，通过词法分析，将html文本解析成一个个的token，如：start tag、end tag、text、comment、document、doctype等。
            然后通过语法分析，将token解析成DOM树。

            中间遇到外链 ， 例如 <link> <script> <img> <iframe> <video> <audio> <style> 等，会发起请求，请求回来后，继续解析html
            <script> 不加后缀名，浏览器会默认认为是 js，会发起请求，请求回来后，继续解析html
            <link> 加上 rel="preload" ，浏览器会提前发起请求， 不阻塞解析，阻塞玄谈

            <script defer> 和 <script async> 的区别
                defer：html解析完成后，再执行js
                async：html解析过程中，遇到js，暂停解析，执行js，执行完，再继续解析html

                现在vite打包的项目 一般js都是type='module' 类似的defer的加载方式，解析完html再并行下载, 先解析依赖图再执行

        2. 解析 css，生成CSSOM
            浏览器的css解析器，将css文本解析成css对象模型（CSSOM）
        3. 构建渲染树 renderTree 
        4. 布局 -> 绘制 -> 分层 -> 合成渲染


    8. js执行（事件循环）

    9. 关闭连接（四次挥手
        http 1.1 请求头中包含 Connection: keep-alive，表示请求结束后，不关闭TCP连接，下次请求复用
        http 2.0 请求头中包含 Connection: Upgrade，表示升级到http2，不关闭TCP连接，下次请求复用
        客户端发
        服务户回复收到
        服务器发送可以关闭
        客户端回复收到，然后关闭
    

### 正常的vue3项目 线上是怎么配置浏览器缓存策略的

    打包后的产物
    不带hash值的像，index.html 配置不走缓存 no-store 

    带hash值的，各种chunk下的js ， 配置走缓存， max-age=31536000

        ```
        # index.html 协商缓存
        location ~* ^/index.html$ {
            add_header Cache-Control "no-cache";
        }

        # 带hash资源，vite/webpack打包输出格式：xxx.[hash].js / xxx.[hash].css
        location ~* \.(js|css|png|jpg|jpeg|gif|svg|ico|woff2|ttf)$ {
            add_header Cache-Control "public, max-age=31536000, immutable";
        }
        ```

    index.html走协商缓存，浏览器会带上If-None-Match，服务端会对比ETag，如果一致，返回304，否则返回200，并返回新的资源
    js/css走强缓存，js的后缀hash发生变化，浏览器会重新加载js资源，再缓存起来

###  浏览器加载静态资源的方式

    浏览器对静态资源并行加载
    在老的版本http1.0中，浏览器会限制同一域名下的并行请求数量，一般限制为6个，超过6个的请求会被阻塞，直到前面的请求完成
    目前普遍的版本http2中，一个tcp连接多路复用，一般并行的限制是服务器控制的，最多100多个，需要配置
    http3 是通过UDP无状态传输，容易收到防火墙、运营商限制，浏览器可能自动降级http2，所以目前普及度不高


    什么情况下h2,会开多条tcp链接 （同一个域名下，最多6条
        1. 单条TCP链接中的并发请求超出服务器配置上限，会开新的链接
        2. 不在同一个域名下，会开新的链接
        3. 有些浏览器会根据优先级，资源类型不同，开新的链接
        4. 旧的TCP链接异常
        5. 不同的网络上下文，隐身窗口，浏览器插件等

###  Cookie 和 session 的区别， 以及和token的区别

    cookie是存储在客户端，session是存储在服务端
    cookie是明文存储，session是加密存储
    cookie有大小限制，session没有大小限制
    cookie有有效期，session没有有效期
    cookie可以设置httpOnly，防止XSS攻击，session没有这个属性
    cookie可以设置secure，防止http传输，session没有这个属性


    JWT token

    HttpOnly Cookie 可以避免 XSS 窃取凭证，很多金融、内部系统优先这个。
     
###  vue实现双向绑定的原理

    vue2中，通过Object.defineProperty，劫持data中的属性，当属性发生变化时，触发setter，通知视图更新
    vue3中，通过Proxy，劫持data中的属性，当属性发生变化时，触发setter，通知视图更新


    vue3中，通过Composition API，可以更灵活的复用代码

###  vuex 和 pina 实现原理 以及差异
    vue2 依靠内部的vue实例，通过commit触发mutation，mutation触发state变化，state变化触发视图更新
    vue3 reactive（state）, 通过proxy监听变化，mutation和action合并为action

    Vuex 依靠 mutation 作为统一变更入口；Pinia 利用 Proxy 直接监听响应式变化，简化了状态变更链路。


###  vue-router 实现原理

    history 模式

        利用hoisory 对象 `history.pushState` / `history.replaceState`
        修改浏览器地址栏，不会触发浏览器请求
        然后再刷新router-view

        nginx配置 需要修改，history模式下刷新页面会作为一个请求发送给服务器，服务器找不到资源，会返回404，需要配置nginx，将所有请求都指向index.html
            ···
                location / {
                    root   /usr/share/nginx/html;
                    index  index.html index.htm;
                    try_files $uri $uri/ /index.html;
                }

            ···

    hash模式 
        利用网址后面hash值变化，不会触发浏览器请求
        监听网页的window.onhashchange 事件，拿到网页的变化
        匹配路由表，拿到组件，渲染到 `<router-view>`

        ···
            location / {
                root /opt/front;
                index index.html;
            }
        ···

###  webpack 和 vite 的实现原理和区别 
     
      最主要的区别是 开发环境构建速度的差异
      由于webpack需要开发是，需要解析依赖，打包，编译，（使用js/babel）速度热更新速度都慢

      vite 是基于esbuild(go语言内核多线程更快，解析依赖)，浏览器直接读文件模块没有，编译打包在生产时才做，所以开发时编译速度非常快，热更新速度也快，开发体验好
      其他基本时配置上的小差异，基本功能都能实现

###  keep-alive 的实现原理和使用场景

    KeepAlive 是 Vue 的内置抽象组件，不生成 DOM，内部维护缓存对象和 LRU 淘汰策略。包裹的组件首次正常创建挂载，之后切换时不会销毁，而是缓存组件实例；切走触发 onDeactivated，切回触发 onActivated。
    可以通过 include、exclude 控制缓存名单，max 控制最大缓存数量，超出后按 LRU 淘汰。
    主要场景是列表页、tab 页、复杂地图页面，保留筛选、滚动、表单状态，避免重复请求和初始化；缺点是会占用内存，不需要状态保留的页面不要缓存。


###  组件name有什么用


###  从列表跳转详情页回来缓存，去其他页面不缓存 如何实现



###  微前端方案对比 qiankun、wujie 、micro-app




###  webcomponent 和 shadow dom 的区别




###  垂直水平居中的实现方式



###  移动端适配的方案  
        1. rem  postcss-px-torem 基于根节点的字体大小动态计算px值
        2. vw vh 基于视口宽高动态计算px值  posscss-px-to-viewport
            缺点是屏幕越大元素越大，一般会给外层加 max-width 限制最大宽度，字体可以固定 px 防止文字过大。
        3. flex 
        4. 百分比



###  前端性能优化方案

      首屏加载 

      运行时渲染和感知

      缓存层面

      架构层面


###  前端性能监控、埋点的方案


###  如何利用AI去编码

        1. 首先明确比切理解你的自己需求，明确你要产出的东西
        2. 然后制定你的约束边界 
            在Agent.md 中 规范技术栈
            代码规范
            业务边界
            业务背景等内容，作为AI产出的约束边界
        3. 先让AI产出技术方案（整体的思路，模块拆分，风险点，以及方案对比）， 然后对他的方案进行审核，直到满足需求
        4. 复杂功能尽量不要让AI一次性产出特别多的代码，给他拆分成一个个小任务去执行
        5. 产出代码后，可以利用多个AI模型去对他的产出进行评估，看是否满足需求，是否满足约束边界
        6. 然后自己本地验证功能是不是符合预期，有空可以自己扫一遍review一下




###  
