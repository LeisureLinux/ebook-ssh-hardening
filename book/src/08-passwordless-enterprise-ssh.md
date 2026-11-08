# 企业级 Passwordless SSH：从 \*sshole 到硬件密钥与自动轮换

> 本章为 2026 年 11 月修订新增。触发这次修订的是两件事：一是 11 月 5 日披露的
> CVE-2026-123158（社区代号 `*sshole` / SSHhole），二是
> [《I deleted all my SSH keys》](https://blog.infected.systems/posts/2026-11-03-i-deleted-all-my-ssh-keys/)
> 提出的"删掉所有落盘私钥"的个人实践。前者给出了关闭密码认证的**硬理由**，
> 后者给出了硬件密钥的**实现路径**——但后者是单人方案，直接搬进公司会出事。
> 本章要做的是把它补成一套能审计、能吊销、能轮换、能应急的企业级设计。

前七章反复强调"禁用密码登录"，很多读者把它当成一条合规勾选项。2026 年 11 月的
这个漏洞说明，**它不是最佳实践，而是一条攻击面裁剪**：只要 `password` 这个认证
方法还留在 sshd 里，整套认证链就得为它承担代码路径、本地账户数据库和 C 库行为的风险。

请注意本书这里讨论的 passwordless 含义：

| 术语 | 含义 | 本章态度 |
|---|---|---|
| 无密码账户（`/etc/shadow` 为 `*`） | 账户本身没有密码哈希 | 并不安全，恰恰是 `*sshole` 的受害对象 |
| 免交互登录（`no-touch-required`、无 PIN） | 不需要人在场 | 自动化场景才考虑，必须单独分级 |
| **Passwordless 认证** | 完全删除 `password` / `keyboard-interactive` 方法，只走公钥或证书 | **本章目标** |

三者不要混为一谈。尤其别把"我早就只用公钥登录了"当成免疫——只要
`PasswordAuthentication yes` 还开着，攻击者走的就是另一条你平时不用的路径。

## 8.1 事件复盘：CVE-2026-123158（\*sshole）

### 时间线

| 日期 | 事件 |
|---|---|
| 2026-11-03 | `I deleted all my SSH keys` 发布，讨论 YubiKey / TPM / Apple Secure Enclave 取代落盘私钥 |
| 2026-11-04 | Özgün Kültekin（Wakefield）向 OpenSSH 报告该问题 |
| 2026-11-05 | Portable OpenSSH [10.6p2](https://www.openssh.com/txt/release-10.6p2) 发布；Alpine 同步发布安全公告与 3.16–3.24 及 edge 的回溯补丁，并发布 3.21.10 / 3.22.8 / 3.23.8 / 3.24.4 |
| 2026-11-05 起 | 多篇技术分析复现；编号 CVE-2026-123158，CVSS 3.1 8.1（High） |

Alpine 公告的原话很直白：**能连到 SSH 端口的攻击者，不需要知道任何密码就能登录**；
一次连接、每次成功、无需重试。

### 漏洞机理：两个"\*"撞在一起

这不是密码学被攻破，也不是内存破坏，而是**哨兵值（sentinel）语义冲突**。四段各自
"合理"的行为串成了一条认证绕过链：

1. **`/etc/shadow` 的 `*`**：按约定，密码字段放一个不可能由任何哈希产生的短标记，
   表示"此账户禁止密码登录、但账户仍可用（供密钥登录）"。Alpine 3.16 起 root
   默认就是 `root:*`，官方 tiny-cloud 镜像里的 `alpine` 用户也是 `*`，且带免密 `doas`。

2. **musl `crypt()` 的失败标记**：自 2012 年起，musl 在哈希失败时不返回 POSIX 期望的
   `NULL`，而是返回一个"不可能匹配"的字符串 `*`——理由是不少调用方不检查返回值，
   返回 `NULL` 会让它崩溃。同时 SHA-256/SHA-512 crypt 对超过 256 字节的口令拒绝计算
   （防 CPU DoS，因为 SHA-crypt 的耗时随口令长度平方增长），失败时同样返回 `*`。

3. **OpenSSH 2016 年的用户名枚举缓解**（CVE-2016-6210 相关改动）：不带 PAM 时，
   目标账户若没有可解析的盐（如 `*`），sshd 会**借用另一个真实账户的 `$5$` / `$6$`
   哈希里的盐**做一次 `crypt()`，让"账户不存在/无密码"和"密码错误"的响应时间一致。
   比较的对象却是目标账户自己那个 `*` 字段。

4. **比较成立**：攻击者提交 257–1024 字节的任意口令 → `crypt()` 拒绝 → 返回 `*` →
   sshd 拿它和 shadow 里的 `*` 比较 → 相等 → 认证通过。

所以完整前置条件是**五个同时成立**：

- libc 是 musl（Alpine、OpenWrt、Buildroot、Yocto 及其衍生镜像），且 sshd 运行时
  **不带 PAM**：Alpine 默认 `openssh-server` 就是如此，`openssh-server-pam` 在
  `UsePAM no` 时也落入该路径；
- `PasswordAuthentication yes`（这是 OpenSSH 默认值）；
- 存在一个密码字段为 `*` 的可登录账户（root、key-only 用户、目录服务用户、
  tiny-cloud 的 `alpine` 用户）；
- 存在**另一个活跃账户**带真实的 `$5$`（SHA-256）或 `$6$`（SHA-512）哈希，用来"捐盐"；
- 目标账户被 `PermitRootLogin` / `AllowUsers` 等策略允许登录。

不受影响：glibc（Debian/Ubuntu/RHEL 等）、`UsePAM yes` 处理密码的路径、非 Linux、
Dropbear、字段为 `!` 的锁定账户、cloud-init 已写入 `PasswordAuthentication no` 的镜像、
以及**根本没有运行 sshd** 的容器。root 在默认 `PermitRootLogin prohibit-password` 下
不直接可达，但只要某个 `*` 账户能 `doas`/`sudo` 提权，效果等同拿到 root。

**补丁做了什么**：10.6p2 不去改 musl 的 ABI，而是在比较前加了一道形状检查——存储的
密码字段短于 4 个字符（不可能是合法哈希）就一律失败。Alpine 把该修复回溯到 3.16
以后所有分支，因此**不能用 banner 版本号判断**：3.24 上 `10.3_p1-r2` 是修好的，
`10.3_p1-r1` 才是坏的。CVE 编号也是事后才补上，早期纯靠 CVE 列表的扫描器会漏报。

### 防守侧的三条结论

1. **补丁要打，但架构更要改**。升级 + 重启 sshd 是止血；`PasswordAuthentication no`
   才是让整条代码路径不可达。Alpine 官方公告自己就把"关掉密码认证"列为无法立即升级
   时的缓解措施。
2. **`apk upgrade` 不等于修复完成**。包升级不会替换已经在跑的 daemon，必须
   `rc-service sshd restart`（或重启容器）。容器镜像还要重新构建、重新部署，
   否则旧镜像一上线又把漏洞带回来。
3. **扫描要看运行时，不是只看 SBOM**。装了 `openssh-server` 的镜像很多从不启动 sshd；
   反过来，一个没纳入资产表的边缘设备可能正跑着 musl sshd。判断依据应是：
   是否监听 22（或非标端口）、`sshd -T` 的**生效**配置、 libc 类型、以及日志。

## 8.2 应急止血与验证（T+0 到 T+24h）

按第 6 层"审计与响应"的剧本，顺序不要颠倒：**先保住一条可用会话，再改配置**。

```bash
# 0) 保留一个已登录的 root/sudo 会话不要关，另开终端验证后再退出

# 1) 立刻关闭密码类认证（Alpine 用 rc-service，systemd 发行版用 systemctl）
cat >/etc/ssh/sshd_config.d/00-no-password.conf <<'EOF'
PasswordAuthentication no
KbdInteractiveAuthentication no
ChallengeResponseAuthentication no
PermitEmptyPasswords no
EOF
sshd -t                       # 语法检查，必须 0 退出
rc-service sshd restart       # 或 systemctl restart sshd / ssh

# 2) 确认公钥登录仍可用（从另一台机器、另一条链路）
ssh -o PreferredAuthentications=none \
    -o PubkeyAuthentication=no -o BatchMode=yes -v user@host 2>&1 \
  | grep 'can continue'
# 期望只剩 publickey；出现 password / keyboard-interactive 即为失败

# 3) 打补丁并重启（Alpine；其他 musl 发行版按各自包管理器）
apk upgrade -U -a
rc-service sshd restart

# 4) 追查是否已被利用
grep -E 'Accepted password for' /var/log/messages /var/log/auth.log 2>/dev/null
# 重点看 root、alpine 以及所有 shadow 字段为 * 的账户
# 同时查：新增用户、authorized_keys 变更、doas/sudo 使用、新 cron/systemd 单元
```

`grep` 出现一条 `Accepted password for` 且对象是无密码账户，就是入侵证据；**无法排除
就按已失陷处理**——隔离主机、轮换所有凭证与主机密钥、从干净镜像重建，不要只删日志。

补充几条容易被漏掉的：

- 把无密码账户的字段从 `*` 改成 `!`（`passwd -l`）是**加深**措施，不是替代补丁；
  同时移除官方云镜像里 `alpine` 用户的免密 `doas`。
- 不要以为"我开了 PAM 就没事"：`openssh-server-pam` 配 `UsePAM no` 同样受影响；
  本书主线已把 `keyboard-interactive` 从认证链移除（见 8.4），第 4 章保留的
  TOTP 配置仅供遗留环境参考。
- 把 OpenWrt / Buildroot / Yocto 设备、CI Runner 镜像、边缘盒子一并纳入排查清单。
- 10.x 之后 OpenSSH 发版明显加快（10.6p2 还顺带启用了混合后量子 CA 签名算法
  `ssh-mldsa44-ed25519`），把"订阅 openssh-unix-announce + 季度兼容性复核"写进变更流程。

## 8.3 目标架构：身份、设备、凭证三者分离

个人版的"删掉所有 SSH 密钥"解决的是**私钥落盘**问题；企业版还必须解决
**谁能登、能登哪台、登多久、出事怎么撤、人走了怎么办**。我们把方案拆成五层：

```text
[1] 身份源     IdP / HR 系统（OIDC、LDAP、SCIM）—— 唯一的人员真值
                  ↓ 入职 / 转岗 / 离职事件
[2] 签发控制   SSH CA / Vault SSH Secrets Engine / Teleport / Smallstep
                  CA 私钥在 HSM 或离线，M-of-N 审批，签发票据全量审计
                  ↓ 只签短期证书（8h，最长 24h）
[3] 用户设备   YubiKey（ed25519-sk）/ TPM / Secure Enclave
                  私钥不出硬件；PIN + 触摸做用户验证与在场证明
                  ↓ 提交公钥 + 设备证明，换取证书
[4] 主机侧     TrustedUserCAKeys + AuthorizedKeysFile none + RevokedKeys
                  + AuthorizedPrincipalsFile + AllowGroups
                  ↓ 认证方法只有 publickey
[5] 审计闭环   证书 ID / serial / key fingerprint 进 SIEM
                  离职、丢设备、漏洞披露 → KRL / 停止签发 / CA 轮换
```

关键设计取舍：**不把长期公钥铺到每台机器的 `authorized_keys`**。人员、设备、主机三者的
关系由证书表达，主机只信任 CA 公钥。这样"轮换"从"几百台机器上改文件"变成
"停止签发 + 短期证书自然过期"。

### 服务端配置（可直接落地的基线）

```bash
# /etc/ssh/sshd_config.d/10-passwordless-ca.conf
# 适用于 OpenSSH 9.x / 10.x；上一节的 00-no-password.conf 已先关闭密码认证

# ── 认证方法：只剩 publickey ──
PubkeyAuthentication yes
AuthenticationMethods publickey
PermitRootLogin no
AllowGroups ssh-users
MaxAuthTries 3
LoginGraceTime 30

# ── 只信任 CA，不再读用户家目录里的 authorized_keys ──
TrustedUserCAKeys /etc/ssh/user_ca.pub
AuthorizedKeysFile none
AuthorizedPrincipalsFile /etc/ssh/principals/%u
RevokedKeys /etc/ssh/revoked_keys.krl

# ── 硬件密钥：强制触摸与 PIN ──
PubkeyAuthOptions touch-required,verify-required

# ── 限制证书用途 ──
AllowTcpForwarding no
AllowAgentForwarding no
X11Forwarding no
PermitTunnel no
LogLevel VERBOSE
```

几条必须解释清楚，否则容易把自己锁在门外：

- `AuthenticationMethods publickey` 里的 publickey **包含证书认证**（证书走的就是
  publickey 方法），不需要额外的 `certificate` 方法名。
- `AuthorizedKeysFile none` 会关掉家目录下所有静态公钥，包括你当初用来装机的那把。
  上线顺序必须是：先部署 `TrustedUserCAKeys` 和 principals → 用证书验证登录成功 →
  再启用 `none`。应急通道见 8.6。
- 设了 `AuthorizedPrincipalsFile` 之后，证书的 principals 必须命中该文件里为该本地
  用户列出的值；不配时默认要求证书 principals 里包含登录用户名。证书**不会创建**
  系统账户，本地账户仍需存在。
- `RevokedKeys` 指向的文件**读不了时，sshd 会拒绝所有用户的公钥认证**。这是很好的
  fail-closed 特性，也意味着分发 KRL 必须做成原子替换 + 监控文件存在性 + 保留应急
  会话。别用普通 `cp` 半途写坏它。
- `PubkeyAuthOptions touch-required,verify-required` 只对 FIDO 密钥类型
  （`ed25519-sk` / `ecdsa-sk`）生效，对普通 Ed25519 密钥无作用。如果 fleet 里还有
  非 FIDO 密钥，这条不会替你补上 MFA——要么用 `PubkeyAcceptedAlgorithms` 限定类型，
  要么在签发侧只给 `-sk` 公钥签证书。
- `CASignatureAlgorithms` 若要收紧，注意默认值已包含 FIDO 签名类型；10.6p2 起还
  新增了混合后量子 CA 签名算法。改动前用 `sshd -T` 核对生效列表。

`AuthorizedPrincipalsFile` 建议按角色而不是按人名写，例如
`/etc/ssh/principals/ops` 内容为 `sre-prod`、`dba-prod`，证书里放角色 principal；
人员变化时只动 CA 签发策略，不动几百台主机。

## 8.4 关于 2FA 的一次修订：把 TOTP 从主链路拿掉

本次修订把全书主线统一了：README 头条配置、第 3 章认证基线、第 6 章 checklist
都改为 `AuthenticationMethods publickey`。原来的
`AuthenticationMethods publickey,keyboard-interactive`（公钥 + TOTP）保留在
第 4 章，但明确降级为「单机 / 遗留环境兼容方案」。

在 `*sshole` 面前这个取舍有个必须讲清的边界：

- 只要 `PasswordAuthentication no`，`*sshole` 这条路径就不可达，旧方案本身并不
  直接受该漏洞影响；
- 但 `keyboard-interactive` 通常是 PAM 承载的，它让**主机本地的账户/PAM 栈**重新
  成为认证链的一部分。第 3 章列过的老坑依然成立：`ChallengeResponseAuthentication yes`
  配错 PAM，可能又给口令开回一扇窗；而每台机器都要维护一份 OTP seed 与 PAM 配置，
  在几百台规模下这本身就是运维与审计负担。

因此主推方案改为：**MFA 前置到签发环节和硬件密钥上，主机侧只认一个
publickey**。

```text
用户 → IdP（OIDC + FIDO2/WebAuthn + 设备合规）→ CA 签发 8h 证书
     → 本地 ed25519-sk 签名（PIN + 触摸）→ sshd 一次 publickey 认证通过
```

好处是：主机不需要 PAM 口令栈、不需要每用户 TOTP seed、不需要在几百台机器上同步
OTP 密钥；TOTP 那种可钓鱼、可被实时中继的因子也不再是生产访问的最后一道门。
`UsePAM` 是否保留，只按"要不要 account/session 钩子（如 pam_access、pam_limits）"
来决定，别再让它承担认证因子。

> **迁移提示**：如果你在存量机器上仍在跑 `publickey,keyboard-interactive`，务必
> 保留 `KbdInteractiveAuthentication yes` 直到切换完成；切换到本章的 CA 方案时，
> 把 `AuthenticationMethods` 改为 `publickey` 并关闭 `KbdInteractiveAuthentication`。
> 两套管路互斥，混用会锁死所有 SSH 登录——这个坑第 3 章和第 4 章都写了提示。
> 建议按 8.6 场景 C 的四步灰度迁移，全程保留一个不断开的会话。

## 8.5 轮换：把"换密钥"变成"换证书"

企业里最容易做错的一件事，是把轮换理解成"每 90 天生成一对新密钥、重新分发公钥"。
那只会制造更多长期凭证。正确做法是给三类对象定不同周期：

| 对象 | 周期 | 机制 | 出事时的动作 |
|---|---|---|---|
| **用户证书** | 8 小时（最长 24h） | 每次登录前向 CA 换取，过期自动失效 | 停止签发 + KRL 提前吊销 |
| **用户硬件密钥（keypair）** | 12–24 个月，或设备/人员事件触发 | 重新在 YubiKey/TPM 内生成，旧公钥不再获签 | 撤销设备、KRL 吊销底层公钥 |
| **User CA 密钥** | 2–3 年，或泄露/算法退役 | 新旧 CA 公钥重叠信任，重叠窗口不超过最长证书有效期 | 移除旧 CA 信任并重新签发 |
| **Host CA / 主机密钥** | 按主机生命周期，重建即换 | Host CA 签发主机证书 | 客户端 `@cert-authority` 换信任根 |
| **KRL** | 每次吊销事件即更新，日常也定期重新分发 | 原子替换 + 校验 | 见下方 fail-closed 说明 |

### 签发侧：短期证书 + 唯一序列号

```bash
# CA 私钥不出 HSM/离线机；这里用文件演示，生产请改成 PKCS#11 或 Vault
# -z 给唯一 64 位 serial：KRL 靠它精确吊销，序列号必须由签发系统统一发号
ssh-keygen -s user_ca \
  -I "alice@corp:yubikey-01:$(date -u +%Y%m%dT%H%M%SZ)" \
  -n sre-prod \
  -V -5m:+8h \
  -z "$(date +%s)" \
  -O source-address=10.20.0.0/16 \
  -O no-port-forwarding -O no-agent-forwarding -O no-pty \
  -O verify-required \
  alice_sk.pub
# 产出 alice_sk-cert.pub，交给客户端与私钥放一起即可被自动使用
```

`-I`（key ID）里带上人、设备、时间，日志里就能直接关联到 `-z` 序列号和 CA 签发
记录。`-V` 设 8 小时意味着：**即使 KRL 分发失败，最坏暴露窗口也就是一个班次**。
`-O verify-required` 让 FIDO 签名必须带 PIN/生物验证的证明，与服务端
`PubkeyAuthOptions verify-required` 相互校验。

### 吊销侧：KRL 的正确用法

```bash
# 按序列号吊销单张证书（-s 指定签发 CA 的公钥）
printf 'serial: %s\n' 1762348800 > /var/tmp/krl.spec

# 二选一：首次生成用 -k；已有 KRL 用 -k -u 增量合并（别把两条都跑一遍）
if [[ -s /etc/ssh/revoked_keys.krl ]]; then
  cp /etc/ssh/revoked_keys.krl /etc/ssh/revoked_keys.krl.new
  ssh-keygen -k -u -f /etc/ssh/revoked_keys.krl.new \
    -s user_ca.pub /var/tmp/krl.spec
else
  ssh-keygen -k -f /etc/ssh/revoked_keys.krl.new \
    -s user_ca.pub /var/tmp/krl.spec
fi

ssh-keygen -Q -f /etc/ssh/revoked_keys.krl.new alice_sk-cert.pub  # 应返回非 0
mv /etc/ssh/revoked_keys.krl.new /etc/ssh/revoked_keys.krl          # 同分区原子替换
sshd -t && rc-service sshd reload
```

要记住四点：KRL 可以按 **serial / key ID / 公钥 / SHA256 指纹**吊销；`RevokedKeys`
同时接受纯文本公钥列表和二进制 KRL；KRL 必须分发到**每一台**主机才生效；9.4 起
OpenSSH 不再支持 KRL 内置签名段，跨不可信通道分发时用 `ssh-keygen -Y sign` 做
SSHSIG 签名校验。再强调一次：文件不可读 = 全员拒绝登录，所以分发链路要有监控和回滚。

### CA 轮换：重叠信任窗口

```bash
# 1) 生成新 CA（HSM 内），把新公钥追加到所有主机的信任文件
cat user_ca_2029.pub >> /etc/ssh/user_ca.pub
sshd -t && rc-service sshd reload

# 2) 签发系统切到新 CA；旧 CA 只继续服务到在途旧证书过期
#    等待窗口 >= 最长证书有效期（本方案 8h，通常留 24h 保险）
# 3) 从 /etc/ssh/user_ca.pub 删除旧 CA 公钥并 reload
# 4) 若旧 CA 私钥疑似泄露：跳过重叠，立即移除信任 + KRL 批量吊销旧 CA 签发的证书
```

硬件密钥本身也要有轮换事件：设备丢失、固件召回、员工转岗/离职、FIDO PIN 疑似泄露，
都触发"生成新 `-sk` 密钥 + 旧公钥进 KRL + 旧证书序列号吊销"。博客作者那句提醒在企业里
要升级成制度：**每人至少两把硬件密钥**（主用 + 封存备用），`authorized_keys` 能放多把
公钥是个人便利，企业里则由 CA 为两把设备分别签证书。

## 8.6 自动化、应急与迁移：三个最容易翻车的场景

### 场景 A：CI/CD 与 SSHFS 这类"没人在场"的任务

博客里给了 `no-touch-required`（YubiKey）、无 PIN 的 TPM key、macOS `-t none`
三种无人值守做法，也如实说了代价：拿到主机 root 的攻击者可以直接借用这个密钥，
且 `ssh-tpm-agent` 不校验 PCR，换硬件/固件也不会自动失效。

企业里不要把这些手段套到人身上，而是**单独开一条自动化凭证通道**：

- 自动化任务一律使用**短期、单次、限定命令**的证书：`-O force-command=...`、
  `-O source-address=<runner 网段>`、`-O no-pty -O no-port-forwarding`，
  有效期按任务时长设（分钟级），不复用人的身份；
- 私钥放在 CI 的 secrets backend / HSM / 短期 worker 里，不落在持久 runner 磁盘；
- 用 `AuthenticationMethods publickey` 之外，再在主机侧用 `Match` 段按来源网段
  或 `AuthorizedPrincipalsCommand` 限死可用 principal；
- 更彻底的做法是第 4 章的零信任路线：`kubectl exec`、Teleport、Tailscale SSH 或
  Cloudflare Access，让"长期 SSH 私钥"这个概念根本不出现在流水线里。

### 场景 B：CA 挂了、KRL 写坏了、FIDO 设备全丢了

`AuthorizedKeysFile none` + `RevokedKeys` 的组合是 fail-closed 的：CA 不可用、
KRL 文件损坏、配置 reload 失败，都可能让**所有人**进不去。必须有带外通道：

1. 每台主机保留一条 `Match Address <管理网段>` 的应急段，使用独立 CA 签发的、
   离线封存的**破窗（break-glass）密钥**：单独硬件、单独保管、启用即触发最高级告警；
2. 云主机保留串行控制台 / 带外管理（IPMI、云厂商 serial console / SSM），它不经过
   sshd；容器与虚拟机保留可重建的控制台路径；
3. 每半年做一次演练：模拟 CA 不可用、模拟丢一把 YubiKey，实测备用设备与破窗流程。
   没演练过的应急方案不算方案。

### 场景 C：从 `authorized_keys` 迁移到 CA

不要一刀切。建议按第 3 章"每一层假设上一层失守"的节奏分四步：

1. **盘点**：`sshd -T` 取生效配置，扫描所有 `authorized_keys`、`sshd_config.d/`、
   CI secrets、Git 里的公钥，建立"人—设备—公钥—主机"清单，并标出 musl 主机；
2. **止血**：全量关闭密码认证、打 10.6p2/发行版补丁并重启 sshd、清理 `*` 账户与
   免密 `doas`，按 8.2 查入侵痕迹；
3. **并行**：部署 `TrustedUserCAKeys` 与 principals，硬件密钥先小范围试点，此时
   `authorized_keys` 与证书同时可用，用 `LogLevel VERBOSE` 观察指纹与证书 ID；
4. **切换**：灰度设置 `AuthorizedKeysFile none`，确认所有登录都走 CA 后全量铺开，
   最后清理历史公钥、把轮换与吊销纳入工单系统。

每一步都要能用一条命令回滚，且保留一个不断开的会话——这是第 6 章"幂等、可审计、
可回滚"原则在凭证层的翻版。

## 8.7 验收清单

- [ ] 所有 musl 主机已升级并**重启 sshd**；镜像已重建，banner 版本号不作为判据
- [ ] `sshd -T | grep -E 'passwordauthentication|kbdinteractiveauthentication|usepam'` 生效值符合预期
- [ ] 外部探测 `can continue` 只列出 `publickey`
- [ ] 日志中不存在 `Accepted password for` 命中无密码账户
- [ ] `TrustedUserCAKeys` 生效、`AuthorizedKeysFile none`、principals 按角色映射
- [ ] 用户证书最长 24h，带唯一 `-z` 序列号与可关联的 `-I` key ID
- [ ] KRL 分发为原子替换，文件存在性与可读性有监控；吊销演练通过
- [ ] 每人两把硬件密钥，PIN + 触摸强制；`no-touch-required` 仅限自动化且单独授权
- [ ] 破窗凭证、带外控制台、半年一次演练均已就绪
- [ ] 离职/转岗/丢设备事件能自动触发"停止签发 + 吊销 + 审计告警"

## 8.8 小结

`*sshole` 里有句话值得抄在运维手册第一页：**两个组件各自都没错，组合起来就开了门**。
musl 用 `*` 表示"哈希失败"，shadow 用 `*` 表示"无密码"，OpenSSH 为了防时序枚举借了
别人的盐——每一条都能在代码评审里通过，叠在一起就是一次未授权登录。

硬件密钥解决的是"私钥能不能被拷走"，短期证书解决的是"拷走了还能用多久"，
CA 与 KRL 解决的是"出事后能不能在十分钟内止血"。三者叠起来，才配叫企业级
passwordless；只做其中一件，都还只是把风险挪了个位置。

最后回到那篇博客：作者删掉了自己所有的 SSH 密钥，靠三块硬件 + 一句"记得多配几把
备用"收尾。个人可以这么潇洒，企业不行——**冗余、吊销、审计、应急通道**这四件事，
恰恰是"删掉密钥"之后才开始的工作。

## 参考

- [OpenSSH 10.6p2 release notes](https://www.openssh.com/txt/release-10.6p2)
- [Alpine Linux 3.21.10 / 3.22.8 / 3.23.8 / 3.24.4 发布公告](https://www.alpinelinux.org/posts/alpine-3.21.10-3.22.8-3.23.8-3.24.4-released/)
- [I deleted all my SSH keys（2026-11-03/04）](https://blog.infected.systems/posts/2026-11-03-i-deleted-all-my-ssh-keys/)
- [musl 邮件列表：OpenSSH password auth bypass 分析](https://openwall.com/lists/musl/2026/11/06/7)
- [Check Point：A Critical SSH Password Bypass Hits musl-Based Linux](https://blog.checkpoint.com/exposure-management/a-critical-ssh-password-bypass-hits-musl-based-linux/)
- [Upwind：sshole 补丁版本与检测清单](https://www.upwind.io/blog/sshole-alpine-musl-openssh-accepts-any-257-character-password)
- [BleepingComputer：OpenSSH flaw lets attackers log into password-disabled Linux accounts](https://www.bleepingcomputer.com/news/security/openssh-flaw-lets-attackers-log-into-password-disabled-linux-accounts/)
- [OpenSSH 8.2 release notes（FIDO/U2F 支持）](https://www.openssh.com/txt/release-8.2)
- [sshd_config(5)](https://man.openbsd.org/sshd_config.5) / [ssh-keygen(1)](https://man.openbsd.org/ssh-keygen.1)
