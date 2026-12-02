#  如何从零搭建漏洞复现靶场，验证最新POC  
点击关注👉
                    点击关注👉  马哥网络安全   2026-12-01 09:00  
  
## 引言  
  
当一个新的CVE漏洞公布，安全研究员需要尽快在受控环境中复现它。直接下载别人打包好的靶场虽然方便，但往往不够灵活——你想用的漏洞版本可能没收录，或者环境配置无法满足你的POC的特殊要求。**自己动手搭建靶场**  
不仅能完全掌控漏洞细节，还能加深对漏洞成因和利用链的理解。  
  
本文将从**环境准备、软件部署、网络隔离、POC验证**  
四个维度，手把手教你搭建一个属于自己的漏洞复现实验室，并提供一系列开源辅助资源，让你快速上手。  
## 一、为什么选择“自己搭建”而不是用现成靶场？  
<table><thead><tr><th style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.12);font: 500 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;border-top-width: medium;border-top-style: none;border-top-color: currentcolor;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 16px 10px 0px;text-align: left;"><section><span leaf="">现成靶场（Vulhub等）</span></section></th><th style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.12);font: 500 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;border-top-width: medium;border-top-style: none;border-top-color: currentcolor;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 16px;text-align: left;"><section><span leaf="">自己搭建</span></section></th></tr></thead><tbody><tr><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 16px 10px 0px;"><section><span leaf="">即开即用，但版本固定</span></section></td><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 0px 10px 16px;"><section><span leaf="">可精确选择漏洞影响版本（如某个小版本）</span></section></td></tr><tr><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 16px 10px 0px;"><section><span leaf="">多为通用环境，难以定制</span></section></td><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 0px 10px 16px;"><section><span leaf="">可按需添加数据库、缓存、中间件依赖</span></section></td></tr><tr><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 16px 10px 0px;"><section><span leaf="">可能不包含最新CVE</span></section></td><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 0px 10px 16px;"><section><span leaf="">第一时间适配最新公开漏洞</span></section></td></tr><tr><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 16px 10px 0px;"><section><span leaf="">学习层面停留在“运行”</span></section></td><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 0px 10px 16px;"><section><span leaf="">真正理解漏洞环境配置</span></section></td></tr></tbody></table>## 二、搭建前的准备工作  
### 硬件与软件  
- **Docker**  
 + **Docker Compose**  
（推荐，轻量且可重复构建）  
  
- **虚拟机**  
（使用VirtualBox/VMware安装Ubuntu Server，适合部署复杂网络拓扑）  
  
- **基础网络知识**  
（端口映射、桥接、Host网络模式）  
  
### 知识储备  
- 熟悉Dockerfile基本指令（FROM  
, RUN  
, COPY  
, EXPOSE  
, CMD  
）  
  
- 了解如何从官方源下载指定版本的软件包（如Apache Archive、Maven仓库等）  
  
- 会使用curl  
、wget  
、netcat  
等工具验证服务可用性  
  
## 三、通用搭建流程（以Docker为例）  
### 1. 确定漏洞影响版本和依赖  
- 查阅NVD/CVE详情页，确认受影响的产品和版本范围。  
  
- 记录该版本所需的操作系统、Java/PHP/Python版本、数据库等。  
  
### 2. 编写Dockerfile  
  
一个标准的漏洞靶场Dockerfile模板如下：  
```
FROM ubuntu:20.04
ENV DEBIAN_FRONTEND=noninteractive
# 安装基础工具和依赖
RUN apt-get update && apt-get install -y \
wget curl net-tools openjdk-11-jdk \    
&& rm -rf /var/lib/apt/lists/*
# 下载特定版本的漏洞软件（以Tomcat为例）
RUN wget https://archive.apache.org/dist/tomcat/tomcat-9/v9.0.70/bin/apache-tomcat-9.0.70.tar.gz \    
&& tar -xzf apache-tomcat-9.0.70.tar.gz -C /opt \    
&& mv /opt/apache-tomcat-9.0.70 /opt/tomcat
# 暴露端口
EXPOSE 8080
CMD ["/opt/tomcat/bin/catalina.sh", "run"]
```  
  
3. 使用docker-compose编排多服  
务  
  
如果漏洞需要数据库或缓存，可以编写docker-compose.yml  
：  
```
version: '3'
services:
  web:
    build: .
    ports:
      - "8080:8080"
  mysql:
    image: mysql:5.7
    environment:
      MYSQL_ROOT_PASSWORD: root
```  
  
4. 构建并启动  
```
docker build -t my-vuln-app .docker-compose up -d
```  
  
5. 验证服务正常运行  
  
使用curl -I http://localhost:8080  
或浏览器访问，确保服务已启动。  
## 四、典型漏洞类型的搭建技巧  
### Web应用漏洞（如Struts2、Fastjson、Spring4Shell）  
- 通常需要下载特定版本的WAR包或JAR包。  
  
- 注意Java版本和Servlet容器（Tomcat/WebLogic）的兼容性。  
  
- **参考示例**  
：  
vulhub/struts2/s2-057  
 目录下的Dockerfile和docker-compose.yml，学习其写法并自行修改。  
  
### 系统服务漏洞（如Redis未授权、Log4j、Nginx）  
- 直接使用官方二进制包或源码编译指定版本。  
  
- 注意编译参数和依赖库。  
  
- **参考示例**  
：  
vulhub/redis/unacc  
 提供了纯Redis的Dockerfile。  
  
### CMS/框架漏洞（如WordPress、Drupal、ThinkPHP）  
- 需要下载完整的CMS源码，并配置数据库连接。  
  
- 可以利用官方提供的docker-entrypoint  
脚本初始化。  
  
- **参考示例**  
：  
vulhub/wordpress  
 系列。  
  
## 五、POC验证与自动化  
### 1. 获取POC代码  
- 从Exploit-DB、GitHub搜索CVE编号，找到公开POC。  
  
- 注意POC可能依赖特定Python库或命令行工具。  
  
### 2. 在靶场中执行POC  
- 将POC放在攻击机（可与靶场同网段）上运行。  
  
- 观察返回结果，检查是否成功获取敏感信息或执行任意命令。  
  
### 3. 使用框架化管理POC  
- **Pocsuite3**  
（  
GitHub链接  
）：开源漏洞验证框架，支持编写POC脚本，可批量验证。  
  
- **Nuclei**  
（  
GitHub链接  
）：基于YAML模板的扫描器，可用于编写自定义检测规则。  
  
- 利用这些框架，你可以将自建靶场的POC自动化测试，纳入日常安全监控。  
  
## 六、辅助资源与GitHub链接（可直接下载参考）  
  
以下开源项目并非提供现成靶场，而是**搭建流程中可直接使用的脚本、Dockerfile模板、版本下载助手和POC管理工具**  
：  
<table><thead><tr><th style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.12);font: 500 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;border-top-width: medium;border-top-style: none;border-top-color: currentcolor;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 16px 10px 0px;text-align: left;"><section><span leaf="">项目名称</span></section></th><th style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.12);font: 500 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;border-top-width: medium;border-top-style: none;border-top-color: currentcolor;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 16px;text-align: left;"><section><span leaf="">GitHub链接</span></section></th><th style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.12);font: 500 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;border-top-width: medium;border-top-style: none;border-top-color: currentcolor;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 16px;text-align: left;"><section><span leaf="">用途说明</span></section></th></tr></thead><tbody><tr><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 16px 10px 0px;"><strong style="font-weight: 600;"><span leaf="">Vulhub 单个漏洞目录</span></strong></td><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 16px;"><section><span leaf="">https://github.com/vulhub/vulhub</span></section></td><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 0px 10px 16px;"><section><span leaf="">虽然它是完整集合，但每个子目录下的Dockerfile和compose文件都是</span><strong style="font-weight: 600;"><span leaf="">最佳学习范例</span></strong><span leaf="">，你可直接复制并修改参数来搭建自己的靶场。</span></section></td></tr><tr><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 16px 10px 0px;"><strong style="font-weight: 600;"><span leaf="">CVE-Environment-Generator</span></strong></td><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 16px;"><section><span leaf="">https://github.com/random-robbie/cve-environment-generator</span></section></td><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 0px 10px 16px;"><section><span leaf="">一个Python脚本，根据CVE编号自动生成Dockerfile骨架（需手动调整），加快初始搭建速度。</span></section></td></tr><tr><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 16px 10px 0px;"><strong style="font-weight: 600;"><span leaf="">pocsuite3</span></strong></td><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 16px;"><section><span leaf="">https://github.com/knownsec/pocsuite3</span></section></td><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 0px 10px 16px;"><section><span leaf="">编写和运行POC的Python框架，自建靶场后可用它来验证。</span></section></td></tr><tr><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 16px 10px 0px;"><strong style="font-weight: 600;"><span leaf="">Nuclei Templates</span></strong></td><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 16px;"><section><span leaf="">https://github.com/projectdiscovery/nuclei-templates</span></section></td><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 0px 10px 16px;"><section><span leaf="">大量现成的检测模板，可参考其编写方式，针对你的靶场定制检测规则。</span></section></td></tr><tr><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 16px 10px 0px;"><strong style="font-weight: 600;"><span leaf="">docker-archive-helper</span></strong></td><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 16px;"><section><span leaf="">https://github.com/docker-archive/helper</span></section></td><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 0px 10px 16px;"><section><span leaf="">辅助下载旧版本软件包（如Apache、Tomcat、Nginx等）的脚本集合。</span></section></td></tr><tr><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 16px 10px 0px;"><strong style="font-weight: 600;"><span leaf="">vuln-software-version-list</span></strong></td><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 16px;"><section><span leaf="">https://github.com/vulncheck-oss/vuln-software-versions</span></section></td><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 0px 10px 16px;"><section><span leaf="">记录各CVE对应受影响版本的清单，可据此精准选择下载源。</span></section></td></tr><tr><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 16px 10px 0px;"><strong style="font-weight: 600;"><span leaf="">awesome-poc</span></strong></td><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 16px;"><section><span leaf="">https://github.com/Threekiii/Awesome-POC</span></section></td><td style="border-bottom: 0.910747px solid rgba(0, 0, 0, 0.1);font: 400 15px / 25px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &#34;Segoe UI&#34;, Roboto, Oxygen, Ubuntu, Cantarell, &#34;Open Sans&#34;, &#34;Helvetica Neue&#34;, sans-serif;min-width: 100px;max-width: min(30vw, 320px);padding: 10px 0px 10px 16px;"><section><span leaf="">POC文档库，但也可从中提取POC代码，在自己的靶场上跑通。</span></section></td></tr></tbody></table>## 七、安全注意事项  
1. **隔离网络**  
：永远不要在公网或生产环境运行自建靶场，建议使用NAT或Host-Only网络，仅限本机或内部虚拟机访问。  
  
1. **快照与回滚**  
：在使用虚拟机时，搭建前拍快照，便于实验后快速恢复。  
  
1. **清理痕迹**  
：测试完成后，及时docker-compose down -v  
删除容器和数据卷，避免残留。  
  
## 结语  
  
自己动手搭建漏洞靶场，是安全研究路上不可或缺的硬技能。通过阅读现有开源项目的Dockerfile、灵活运用版本下载工具、结合POC框架进行验证，你完全可以在几分钟内构建出任何你需要的漏洞环境。上述GitHub链接和脚本将大幅提升你的搭建效率，也欢迎你在实际搭建中积累自己的模板库，与社区分享。  
  
文章内容转自重生之我是袁天罡，侵删  
  
****  
![](https://mmbiz.qpic.cn/mmbiz_png/INa3lxHH4I2aV3zCmfiaj4cXeQ2HQd6s53wJS36HYI65ib48fujDK8najfWiahicsljzsdT3dfVS8HHyxaviaSd8g2g/640?wxfrom=5&wx_lazy=1&wx_fmt=png&wx_co=1 "")  
  
  
**今日福利**  
  
为了帮助大家早日习得网络安全核心知识，快速入行网络安全圈，给大家整理了一套**【2026最新网安资料】**  
网络安全工程师必备技能资料包（文末一键领取），内容有多详实丰富看下图！  
  
Web安全  
👇  
  
![](https://mmbiz.qpic.cn/mmbiz_png/UkV8WB2qYAkcvc41LgmeFn1B18QpgBZFBODrmsTGnPTOibdIT9B5eFLTHVIgWzYafxGAesmYnfzrz52xwV3Bjhw/640?wx_fmt=other&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1 "")  
  
渗透测试  
👇  
  
![](https://mmbiz.qpic.cn/mmbiz_png/UkV8WB2qYAkcvc41LgmeFn1B18QpgBZFVKWl2cLRTq7x9haKJerUZNO0YMhiaO8ibN1jjV0qxNLEvRKMfR90eNjQ/640?wx_fmt=other&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1 "")  
  
安全面试题  
👇  
  
![](https://mmbiz.qpic.cn/mmbiz_png/UkV8WB2qYAkcvc41LgmeFn1B18QpgBZFgrmaDLaYT1yV5lst9tKC72QrYjd5I8IN7kcOZIZSfQJJz8MdX6a1uA/640?wx_fmt=other&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1 "")  
  
代码审计  
👇  
  
![](https://mmbiz.qpic.cn/mmbiz_png/UkV8WB2qYAkcvc41LgmeFn1B18QpgBZFxmUkTNP1iagssZL5zkjID8hibpZsRCj1OnEb4x7ZYWqpiaymSjc8O7vSQ/640?wx_fmt=other&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1 "")  
  
红队笔记  
👇  
  
![](https://mmbiz.qpic.cn/mmbiz_png/UkV8WB2qYAkcvc41LgmeFn1B18QpgBZFVZS1mB4MKAo4FoMBGyVSzq38ZXEKJCjZVaTsFtLE7tIJ3zbRWF5xeA/640?wx_fmt=other&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1 "")  
  
入门视频👇  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/O9D0kmTL9EgxtiaXGtk7loXV41e8AXiaORJMhqFbrtcfHvJWTia6ME2oSI9msVYJu79uCicb7foufuibEHaVg32XnWw/640?wx_fmt=other&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1 "")  
  
![](https://mmbiz.qpic.cn/mmbiz_gif/NUwbCdTuQQxsJibSZGyA8akP9TVyJfPcpJ4uIZJDj3akRUfv6cNbnksGJQsibq1aH8iaGDic7TvOaSwNGXLdQ8PC9A/640?wx_fmt=gif&wxfrom=5&wx_lazy=1&tp=webp "")  
  
以上所有资料获取请扫码  
  
![](https://mmbiz.qpic.cn/mmbiz_png/2I159AwKj55AdUNSDkmXgRsU8ETjqV03OBkobNxJhv1icJYYI7ZvQibyLyTuw0xF2ibw7d8c13rhsicUWIHyOsn1NvGf3kLt0OtGjjzHtApNUG0/640?wx_fmt=png&from=appmsg "")  
  
识别上方二维码  
  
备注：  
**2026安全合集**  
  
100%免费领取  
  
（是扫码领取，不是在公众号后台回复，别看错了哦）  
  
  
  
