# fcitx5-rime-t9
ubuntu22.04能用的9键+26键输入法
# fcitx5-rime-t9 —— 雾凇拼音 + 中文九键（手机布局）

这是一个 Ubuntu 上 **fcitx5 + Rime（雾凇拼音）** 的打包配置，开箱包含：

- 雾凇拼音（rime-ice）完整词库
- **中文九键（手机布局）**：右侧数字小键盘按手机九宫格的位置输入
- **顶排数字 1–9 选候选**（候选第一页）
- 小键盘 `0` 选第一个候选/空格
- snap 版 Firefox 的 XIM 启动项（可选）
- 安装脚本会自动备份旧配置、部署 Rime、设置默认方案

---

## 1. 支持的系统

| 系统 | 说明 |
|---|---|
| Ubuntu 22.04 amd64 | 推荐。系统自带 librime 1.7.3 太旧，包内 `debs/` 提供 1.8.5 |
| Ubuntu 24.04 | 系统自带 librime 1.10，直接用，不需要 `debs/` |
| 其它 Linux | 需要 fcitx5-rime、librime ≥ 1.8.5、librime-lua；可手动复制 `config/rime` |
| Windows | 不适用本包；请用小狼毫/Weasel，把 `config/rime` 内容复制到用户目录 |

> 22.04 的 `debs/` 是 **amd64** 包；ARM 机器请改用 PPA 或源码编译 librime ≥ 1.8.5。

---

## 2. 包内容

```
fcitx5-rime-t9/
├── install.sh
├── README.md
├── debs/                     # 22.04 amd64 的 librime 1.8.5（24.04 忽略）
├── config/
│   ├── rime/                 # 雾凇拼音 + t9_phone + lua/t9_select.lua
│   ├── fcitx5/               # config / profile / classicui.conf
│   ├── autostart/fcitx5.desktop
│   ├── applications/firefox_firefox.desktop   # snap Firefox 的 XIM 启动项
│   ├── xprofile.snippet      # X11 环境变量
│   └── environment.d/90-fcitx5.conf           # Wayland/systemd 用户环境变量
```

关键自定义文件：

- `config/rime/default.custom.yaml`：候选数、方案列表、key_binder
- `config/rime/t9_phone.schema.yaml`：中文九键（手机布局）
- `config/rime/lua/t9_select.lua`：顶排数字选词/小键盘处理
- `config/rime/custom_phrase_t9.txt`：九键自定义短语（空文件，格式：`编码<TAB>词`）

---

## 3. 安装

```bash
tar xzf fcitx5-rime-t9.tar.gz
cd fcitx5-rime-t9
bash install.sh
```

安装脚本会：

1. 安装 `fcitx5`、`fcitx5-rime`、`librime-bin`、GTK/Qt 前端、`im-config`；
2. Ubuntu 22.04 额外安装 `debs/` 里的 librime 1.8.5（24.04 跳过）；
3. 备份旧的 `~/.local/share/fcitx5/rime` 和 `~/.config/fcitx5`；
4. 复制本包配置；
5. 设置 `im-config -n fcitx5`；
6. 运行 `rime_deployer --build` 部署，并设为默认方案 `t9_phone`；
7. 尝试启动/替换 fcitx5。

脚本会要求输入 **sudo 密码**。

### 安装后必须做

**注销并重新登录**（让 `.xprofile` / `environment.d` / `im-config` 生效）。

登录后：

1. 按 **Ctrl+Space** 打开输入法（默认是关闭状态）；
2. 按 **F4** 可以切换方案：
   - 中文九键（手机布局）
   - 雾凇拼音
   - 双拼系列

---

## 4. 九键怎么用

手机九宫格和小键盘的对应关系：

```
手机：        小键盘（按位置）：
1  2  3       7  8  9
4  5  6       4  5  6
7  8  9       1  2  3
```

也就是：

- 小键盘上排 `7/8/9` → 手机 `1/2/3`
- 中排 `4/5/6` → `4/5/6`
- 下排 `1/2/3` → 手机 `7/8/9`
- **NumLock 要打开**，否则小键盘发的是 End/Down/PageDown 等

### 例子

- `你好`：手机码 `6 4 4 2 6` → 小键盘按 **6、4、4、8、6**
- `我`：手机码 `9 6` → 小键盘按 **3、6**
- 也可以直接在主键盘打字母 `nihao`，一样出「你好」

### 选词

- **顶排数字 1–9**：候选列表打开时，选第 1–9 个候选
- 没有候选时，顶排数字直接输入数字
- **小键盘 0**：选第一个候选/空格
- 翻页后用 **方向键** 或 **鼠标点** 选候选

> 限制：顶排 1–9 目前对候选**第一页**有效；第二页及以后请用方向键/鼠标。

### 其它

- 右侧小键盘是九键编码，不是选词；
- 想用完整拼音（日期 `rq`、计算器 `cC1+2`、以词定字 `[ ]`）：F4 切到「雾凇拼音」。

---

## 5. Firefox / WPS

### snap 版 Firefox

snap 沙箱里加载不到系统的 fcitx5 GTK 模块。安装脚本检测到 `/snap/bin/firefox` 时，会安装一个用户级启动项，用 **XIM** 连接 fcitx5：

```
GTK_IM_MODULE=xim XMODIFIERS=@im=fcitx5 /snap/bin/firefox
```

如果 Firefox 里仍打不了中文：

1. 把 Firefox **所有窗口完全退出**；
2. 从图标重新打开（或终端运行 `gtk-launch firefox_firefox`）；
3. 点输入框，按 Ctrl+Space。

deb 版 Firefox 不需要这个启动项。

### WPS

WPS 使用的是 fcitx4 前端连接。每次重启 fcitx5 后，如果 WPS 里打不了中文：

- 保存文档 → 完全退出 WPS → 重新打开。

---

## 6. 常见问题

### 打不出中文 / 没候选

```bash
pgrep -a fcitx5          # 应该只有一个
fcitx5-remote            # 0=关闭 1=未激活 2=激活
```

- 按 Ctrl+Space 激活；
- 没有候选时：

```bash
cd ~/.local/share/fcitx5/rime
rime_deployer --build "$PWD" /usr/share/rime-data "$PWD/build"
fcitx5 -d --replace
```

### 检查 librime 版本

```bash
dpkg -l | grep librime
```

- 22.04：应该是 `1.8.5...`（只有 1.7.3 的话 Lua 九键会失效）
- 24.04：`1.10.x` 或更高

### Firefox 打不了中文

- 确认 `/snap/bin/firefox` 存在；
- 完全退出 Firefox 再打开；
- 还是不行，用 `gtk-launch firefox_firefox` 启动试试。

### 出现 `Failed to create addon: dbus ... Is there another fcitx already running?`

说明已经有一个 fcitx5 在运行，第二个实例抢不到 D-Bus 名字后退出。用：

```bash
pgrep -a fcitx5
```

确认只有一个即可，不用重复启动。

### 看日志

```bash
ls -lt /tmp/rime.fcitx-rime.*
fcitx5-diagnose
```

---

## 7. 卸载 / 恢复

安装脚本会打印备份路径，形如：

```
~/.local/share/fcitx5/rime.bak.20261203-...
~/.config/fcitx5.bak.20261203-...
~/.config/autostart/fcitx5.desktop.bak....
~/.local/share/applications/firefox_firefox.desktop.bak....
~/.config/environment.d/90-fcitx5.conf.bak....
```

恢复示例：

```bash
rm -rf ~/.local/share/fcitx5/rime
mv ~/.local/share/fcitx5/rime.bak.20261203-... ~/.local/share/fcitx5/rime

rm -rf ~/.config/fcitx5
mv ~/.config/fcitx5.bak.20261203-... ~/.config/fcitx5
```

系统包（fcitx5 / librime）不会自动卸载；22.04 如果想把 librime 降回 1.7.3，可重新安装 Ubuntu 仓库版本（不推荐，Lua 九键会失效）。

---

## 8. 注意

- `debs/` 来自第三方 PPA `ppa:hrzhu/fcitx5-backport`，只用于 Ubuntu 22.04 amd64；介意来源可改用 Flatpak 版 fcitx5 或 24.04。
- 不要直接改 `default.yaml`（仓库文件），个性化请写在 `default.custom.yaml`；否则以后更新雾凇会被覆盖。
- `custom_phrase_t9.txt` 是九键自定义短语，格式：`编码<TAB>词`（编码用数字）。
- 本包不包含 `build/` 和 `*.userdb`，目标机会重新生成；因此不会带来自定义词频/学习记录。
- 本包是「手机布局」九键；原来的「按数字键帽」布局没有包含，需要的话可以自己保留一份 `t9_desktop.schema.yaml`。
- **Windows**：请用小狼毫/Weasel；把 `config/rime` 放到 Weasel 用户目录，重新部署即可。fcitx5 的 `.xprofile`、`im-config`、snap Firefox 这些都不适用。
