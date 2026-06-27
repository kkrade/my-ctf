# CTF 入门资源

> 本文档为零基础学习 CTF（Capture The Flag）的中文入门资料汇总，包含平台、教程、工具、常用命令、学习计划与参考链接。你可以在本仓库开启 Actions 自动生成 PDF（已配置）。

目录

- 快速建议
- 入门平台
- 在线教程与书籍
- 必备工具与安装（Ubuntu / WSL）
- 常用命令速查
- 高质量 writeups（题解）与学习方法
- 中文社区与视频资源
- 2 周学习任务示例
- 本地/云端将 Markdown 转为 PDF 的命令


直接建议

- 先打好 Linux/命令行、Python 基础（2 周），然后按类别循序渐进：Web / Pwn / Crypto / Reverse / Forensics / Stego。
- 推荐练习平台：OverTheWire（Bandit）→ picoCTF → TryHackMe → HackTheBox。
- 每做一道题，写下题解并上传到 GitHub，长期收益大。

入门平台（练习与实战）

- OverTheWire — https://overthewire.org/ （免费，Bandit 非常适合命令行基础）
- picoCTF — https://picoctf.org/ （学生友好，免费入门题）
- TryHackMe — https://tryhackme.com/ （互动式练习，有免费与付费课程）
- Hack The Box — https://www.hackthebox.com/ （实战靶场，部分免费）
- CTFtime（赛事与 writeups 聚合） — https://ctftime.org/

在线教程与书籍（优先免费/入门）

- Crypto101（密码学入门，免费） — https://crypto101.io/
- OWASP Top 10（Web 安全常见漏洞） — https://owasp.org/www-project-top-ten/
- Hacking: The Art of Exploitation（进阶书籍，建议借阅）
- The Web Application Hacker's Handbook（进阶）

必备工具与下载安装（Ubuntu / WSL 快速命令）

在 Ubuntu / WSL 上安装基础工具：

```bash
sudo apt update && sudo apt install -y python3 python3-pip python3-venv git build-essential gdb netcat curl xxd binwalk steghide foremost
pip3 install --user pwntools
```

推荐额外工具：

- pwndbg（GDB 增强）
  - git clone https://github.com/pwndbg/pwndbg.git ~/pwndbg && cd ~/pwndbg && ./setup.sh
- Ghidra（逆向分析，下载并解压） — https://ghidra-sre.org/
- Burp Suite Community（抓包、Web 测试） — https://portswigger.net/burp/communitydownload
- Wireshark（网络抓包） — https://www.wireshark.org/

常用命令速查

- base64：echo "aGVsbG8=" | base64 -d
- hex <-> raw：echo -n "68656c6c6f" | xxd -r -p
- strings：strings file.bin | head
- xxd：xxd -p file | head
- netcat：nc -lvp 1234（监听） / nc host port（连接）
- openssl：openssl enc / openssl rsautl（用于简单 crypto 分析）

高质量 writeups（题解）

- CTFTime writeups — https://ctftime.org/writeups
- 各比赛/个人博客的 writeups（检索示例："picoCTF writeup" / "DEF CON CTF writeup"）

中文社区与视频

- B站（哔哩哔哩）：搜索 “CTF 入门 / pwn 教程 / 逆向 教程”
- FreeBuf： https://www.freebuf.com/
- 安全客： https://www.anquanke.com/
- 看雪论坛（逆向与漏洞研究）： https://www.pediy.com/

2 周学习任务示例（每日约 1–2 小时）

第 1 周：基础与工具
- Day 1：安装 WSL/Ubuntu 或准备 Linux 环境；学会基本命令（ls, cd, cat, file）
- Day 2：学习文本/编码（ASCII/UTF-8/hex/base64）；练习 base64/xxd/strings
- Day 3：Python 基础（脚本读写、字符串/bytes 操作）
- Day 4：OverTheWire Bandit（关卡 0–7）
- Day 5：Git 基本使用；把你的练习笔记放到 GitHub
- Day 6：picoCTF 简单题（Intro 分类）
- Day 7：复习并写 1 篇题解

第 2 周：选择一个类别深入（示例：Web）
- Day 8：HTTP 基础、浏览器 DevTools、简单请求测试（curl）
- Day 9：学习 OWASP Top 10 的前 3 项（注入、认证问题、敏感数据泄露）
- Day 10：使用 Burp 探索一个简单练习靶站（TryHackMe 房间）
- Day 11：SQL 注入基础练习
- Day 12：XSS 基础（反射型/存储型）
- Day 13：做 2–3 道 Web 入门题并写题解
- Day 14：回顾与计划下个 4 周的深度学习（Pwn / Reverse / Crypto）

本地或云端把 Markdown 转为 PDF（示例）

- 使用 pandoc（需要 LaTeX 引擎，例如 xelatex）：

```bash
pandoc CTF-入门资源.md -o CTF-入门资源.pdf --pdf-engine=xelatex
```

- 使用 wkhtmltopdf（适合 HTML 渲染的 markdown）：

```bash
# 先把 md 转 html
pandoc CTF-入门资源.md -o tmp.html
wkhtmltopdf tmp.html CTF-入门资源.pdf
```

学习建议与长期实践

- 每周至少做 2–3 道题并写题解；把题解上传到 GitHub，逐步构建个人题解集。 
- 多看其他人的 writeups，但先自己尝试 1 小时再参考。 
- 参加一次线上 CTF（作为新人组或训练赛）以实战检验学习效果。

----

如果你希望我在仓库里同时添加 PDF（我可以先生成并提交），请回复“也请生成 PDF 并提交”。否则我将只提交 Markdown 并添加 Actions workflow（push 至 ctf-resources 分支会触发构建并生成 artifact）。
