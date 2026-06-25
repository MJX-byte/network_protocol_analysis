# 网络协议抓包与流量分析实践
## 项目简介
使用Wireshark网络捕包工具以及Filezilla软件对HTTP、FTP协议进行抓包分析，
理解端到端数据传输机制。
## 实验环境
- 操作系统：Windows
- 工具：Wireshark 4.6.5
- 浏览器: Chrome
- 分析协议：HTTP/1.1、TCP
## 实验一：HTTP协议分析
### 实验目的
通过Wireshark抓包，分析HTTP请求与响应报文的
具体结构，结合TCP三次握手过程，理解应用层与
传输层协议在数据传输中的分工与协作机制。
### 操作步骤
1. 清空浏览器缓存，确保HTTP请求不走本地缓存
2. 启动Wireshark并开始抓包，访问目标HTTP网站
3. 使用过滤器 `http` 筛选HTTP协议相关数据包
4. 追踪TCP流，完整还原一次HTTP会话的数据传输过程
5. 分别提取客户端请求报文与服务端响应报文进行对比分析
### 抓包截图
<img width="2654" height="1256" alt="image" src="https://github.com/user-attachments/assets/dd662b84-9794-47d7-ba30-20a6c8aac33d" />
<img width="2870" height="1668" alt="image" src="https://github.com/user-attachments/assets/9b0c3d8a-c3ac-4aeb-9263-2fe643970e4f" />

### 分析结论
- HTTP请求报文包含请求行、请求头、请求体三部分，
  GET请求无请求体
- 服务端响应报文中状态码200表示资源获取成功，
  响应体包含完整HTML页面数据
- TCP在HTTP下层负责可靠传输，HTTP专注于应用层
  的请求与响应逻辑，两者分工明确
  
## 实验二：FTP协议分析

### 实验目的
通过Wireshark抓取FTP文件传输过程中的数据包，
结合FileZilla客户端，分析FTP控制连接与数据连接
的建立过程，理解FTP协议与TCP协议在文件传输中
的协作机制，对比FTP与HTTP协议在设计思路上的
差异。

### 操作步骤
1. 启动Wireshark开始抓包，使用过滤器 `ftp` 
   筛选FTP相关数据包
2. 打开FileZilla，连接至目标FTP服务器
3. 观察并记录控制连接（端口21）的建立过程，
   包括用户认证的完整交互流程
4. 执行文件上传或下载操作，切换过滤器至
   `ftp-data` 捕获数据连接（端口20）的传输过程
5. 使用追踪流功能还原完整FTP会话，对比控制连接
   与数据连接的数据包内容差异

### 抓包截图
<img width="1915" height="1939" alt="image" src="https://github.com/user-attachments/assets/033088c3-1098-41b7-a2fe-add05ea85927" />
<img width="2752" height="1724" alt="image" src="https://github.com/user-attachments/assets/f3f5cdb2-95b1-4c0b-b113-9c875ca8bf5d" />

### 分析结论
- FTP使用双连接机制：控制连接（端口21）负责
  传输命令与响应，数据连接（端口20）负责实际
  文件内容传输，两者分工明确
- 用户认证信息（用户名、密码）以明文形式在控制
  连接中传输，存在安全风险，实际生产环境中建议
  使用SFTP替代
- 与HTTP单连接模式不同，FTP的双连接设计使命令
  与数据互不干扰，但也增加了连接管理的复杂度

## 总结
实验通过Wireshark对HTTP与FTP两种应用层
协议进行了完整的抓包分析，主要收获如下：

**协议设计差异**
- HTTP采用单连接模式，请求与响应在同一TCP连接
  中完成，适合网页资源的快速获取
- FTP采用双连接模式，控制连接与数据连接分离，
  适合大文件的持续传输场景

**TCP的基础作用**
- 两种协议均运行在TCP之上，依赖TCP三次握手建立
  可靠连接，确保数据有序、完整地到达目标端

**安全性对比**
- HTTP与FTP均以明文传输数据，在实际应用中已分别
  被HTTPS与SFTP所替代，体现了网络协议随安全需求
  不断演进的趋势

**工具使用收获**
- 熟练掌握Wireshark过滤器（http、ftp、ftp-data、
  tcp）的使用方法，能够通过追踪流功能还原完整的
  网络会话过程
