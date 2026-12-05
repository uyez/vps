<table width="100%" border="1" align="center" cellpadding="10" cellspacing="0">
  <tbody>
    <tr>
      <td colspan="3" align="center"><h1>2026 VPS推荐(精选) </h1></td>
    </tr>
    <tr>
      <td width="215" bgcolor="#eeeeee"><strong>VPS名称</strong></td>
      <td width="424" bgcolor="#eeeeee"><strong>VPS网址</strong></td>
      <td width="359" bgcolor="#eeeeee"><strong>VPS特点</strong></td>
    </tr>
    <tr>
      <td rowspan="4">RackNerd</td>
      <td><a href="https://my.racknerd.com/aff.php?aff=21938" target="_blank">首页网址&gt;&gt;</a></td>
      <td rowspan="4">价格便宜，性价比高！<br>黑五活动已经结束了，现在是另外的活动！</td>
    </tr>
    <tr>
      <td><a href="https://my.racknerd.com/aff.php?aff=21938&pid=952" target="_blank">1GB 内存 KVM VPS</a></td>
    </tr>
    <tr>
      <td><a href="https://my.racknerd.com/aff.php?aff=21938&pid=953" target="_blank">2 GB 内存 KVM VPS</a></td>
    </tr>
    <tr>
      <td><a href="https://my.racknerd.com/aff.php?aff=21938&pid=954" target="_blank">4GB 内存 KVM VPS</a></td>
    </tr>
    <tr>
      <td>Vultr</td>
      <td><a href="https://www.vultr.com/?ref=9827682" target="_blank">首页网址&gt;&gt;</a></td>
      <td>价格便宜，支持国家多，按时付费</td>
    </tr>
    <tr>
      <td>搬瓦工</td>
      <td><a href="https://bandwagonhost.com/aff.php?aff=64155" target="_blank">首页网址&gt;&gt;</a>，不知道怎么选？<a href="https://raw.githubusercontent.com/uyez/vps/refs/heads/main/bandwagonhost_vps%E6%80%8E%E4%B9%88%E9%80%89.png" target="_blank">点击查看>></a></td>
      <td>中高端VPS，速度快，延迟极低</td>
    </tr>
    <tr>
      <td colspan="3">*网址如果打不开请开启&ldquo;全局模式&ldquo;翻墙打开。<br>
        *网站有时会更新，请以网站显示信息为准。<br></td>
    </tr>
    <tr>
      <td colspan="3">机场推荐：<a href="https://github.com/kjfx/kjfx" target="_blank">https://github.com/kjfx/kjfx</a></td>
    </tr>
  </tbody>
</table>

<br>

## VPS常用命令
更新系统<br>
apt update && apt upgrade -y<br>

安装 curl<br>
apt install curl -y<br>

安装 sudo<br>
apt update && apt install sudo<br>

安装 ufw<br>
sudo apt install ufw -y<br>

关闭防火墙：<br>
sudo ufw disable<br>

查看防火墙状态：<br>
sudo ufw status<br>

放行端口：<br>
sudo ufw allow 80<br>
sudo ufw allow 443<br>
提示：80/443/3X-UI面板对应的端口/节点端口需要放行，如果关闭防火墙了这一步可以忽略。

## 3X-UI搭建代码：
    bash <(curl -Ls https://raw.githubusercontent.com/mhsanaei/3x-ui/master/install.sh)
