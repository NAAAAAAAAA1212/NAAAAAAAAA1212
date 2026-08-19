<!--
  SIDE CHANNEL DETECTED.
  The vault is not encrypted; it is merely encoded.
  Keep digging, operator.
-->

<div align="center">
  <img src="./assets/ctf-banner.svg" width="100%" alt="CHUJIAMO CTF operations console — access granted" />

  <br />

  <samp><b>[ ACCESS LEVEL: PUBLIC ]</b> &nbsp; // &nbsp; Think deeper. Trace cleaner. Capture the flag.</samp>

  <br /><br />

  <a href="https://github.com/chujiamo"><img src="https://img.shields.io/badge/GITHUB-CHUJIAMO-2DE2E6?style=for-the-badge&amp;logo=github&amp;logoColor=white&amp;labelColor=0D1117" alt="GitHub profile" /></a>
  <a href="https://oier.baoshuo.dev/oier/281668"><img src="https://img.shields.io/badge/INTEL-CSP--J_RESULT-FF2E88?style=for-the-badge&amp;logo=codeforces&amp;logoColor=white&amp;labelColor=0D1117" alt="CSP-J result" /></a>
  <img src="https://img.shields.io/badge/STATUS-COMPILING-7CFF6B?style=for-the-badge&amp;logo=gnubash&amp;logoColor=white&amp;labelColor=0D1117" alt="Status: compiling" />
</div>

<br />

## `root@github:~# ./whoami`

<table>
  <tr>
    <td width="63%" valign="top">
      <pre><code>┌──(chujiamo㉿github)-[~]
└─$ cat operator.json
{
  "handle": "chujiamo",
  "class":  "一名命苦的 OIer o_o",
  "status": "learning &amp;&amp; building",
  "motto":  "No bug is safe. No flag is forever."
}</code></pre>
      <p>
        从算法题到 Python 小工具、网络实验和小游戏——<br />
        这里是我的公开作战记录，也是持续加载中的技能树。
      </p>
      <p><samp>&gt; CURRENT_OBJECTIVE: turn caffeine into accepted submissions</samp></p>
    </td>
    <td width="37%" align="center" valign="middle">
      <img src="./assets/operator.gif" width="270" alt="Animated operator mascot" />
      <br />
      <sub><samp>OPERATOR // ONLINE</samp></sub>
    </td>
  </tr>
</table>

## `root@github:~# cat arsenal.txt`

<div align="center">
  <img src="https://img.shields.io/badge/Python-0D1117?style=for-the-badge&amp;logo=python&amp;logoColor=2DE2E6" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-0D1117?style=for-the-badge&amp;logo=typescript&amp;logoColor=FF2E88" alt="TypeScript" />
  <img src="https://img.shields.io/badge/JavaScript-0D1117?style=for-the-badge&amp;logo=javascript&amp;logoColor=7CFF6B" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Docker-0D1117?style=for-the-badge&amp;logo=docker&amp;logoColor=2DE2E6" alt="Docker" />
  <img src="https://img.shields.io/badge/Git-0D1117?style=for-the-badge&amp;logo=git&amp;logoColor=FF2E88" alt="Git" />
  <img src="https://img.shields.io/badge/MakeCode_Arcade-0D1117?style=for-the-badge&amp;logo=microsoft&amp;logoColor=7CFF6B" alt="MakeCode Arcade" />
</div>

<br />

```text
[ WEB ]  Python · JavaScript · TypeScript        [ OPS ]  Docker · Git
[ OI  ]  Algorithms · Problem Solving            [ LAB ]  Security Experiments · Game Dev
```

## `root@github:~# ./scan --featured-targets`

| ID | TARGET | INTEL | STACK | ACCESS |
|:--:|:--|:--|:--|:--:|
| `0x01` | **SSH Honeypot** | 带 HTTP 后台的 SSH 蜜罐 | `Python` `Docker` | [OPEN](https://github.com/chujiamo/ssh-honeypot) |
| `0x02` | **Tank War** | 多人联机坦克大战 | `TypeScript` `MakeCode` | [PLAY](https://arcade.makecode.com/S75872-11045-41436-70908) |
| `0x03` | **SCP-CN-468-J** | SCP 主题输入法实验 | `Python` | [OPEN](https://github.com/chujiamo/SCP-CN-468-J) |
| `0x04` | **Useful Python Scripts** | 磁盘校验、macOS 清理等实用脚本 | `Python` | [OPEN](https://github.com/chujiamo/useful_python_scripts) |

## `root@github:~# ./telemetry --live`

<div align="center">
  <img height="180" src="https://github-readme-stats.vercel.app/api?username=chujiamo&amp;show_icons=true&amp;include_all_commits=true&amp;rank_icon=github&amp;hide_border=false&amp;border_radius=10&amp;bg_color=05070D&amp;title_color=FF2E88&amp;text_color=E6EDF3&amp;icon_color=2DE2E6&amp;border_color=30363D&amp;ring_color=7CFF6B&amp;custom_title=SYSTEM%20TELEMETRY" alt="Chujiamo's GitHub statistics" />
  <img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=chujiamo&amp;layout=compact&amp;langs_count=8&amp;hide_border=false&amp;border_radius=10&amp;bg_color=05070D&amp;title_color=FF2E88&amp;text_color=E6EDF3&amp;border_color=30363D&amp;custom_title=LANGUAGE%20DISTRIBUTION" alt="Language distribution across Chujiamo's public repositories" />
</div>

<div align="center">
  <sub><samp>TELEMETRY NOTE // Language stats describe repositories, not proficiency.</samp></sub>
</div>

## `root@github:~# ls -la ./flag_vault`

<details>
  <summary><samp><b>[ LOCKED ] flag.enc</b> — click to inspect the captured packet</samp></summary>

  <br />

  ```console
  chujiamo@github:~/flag_vault$ file flag.enc
  flag.enc: ASCII text

  chujiamo@github:~/flag_vault$ cat flag.enc
  RkxBR3t3M2xjMG1lX3QwX2NodWppYW0wc190M3JtaW5hbH0=

  # HINT: sometimes encoding wears an encryption costume.
  # HINT: `base64 -d` may know the way in.
  ```
</details>

<br />

<div align="center">
  <samp>EOF // CONNECTION KEPT ALIVE // SEE YOU IN THE NEXT CHALLENGE_</samp>
  <br /><br />
  <img src="https://img.shields.io/github/followers/chujiamo?style=flat-square&amp;logo=github&amp;label=OPERATORS&amp;labelColor=0D1117&amp;color=FF2E88" alt="GitHub followers" />
</div>
