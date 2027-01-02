# bim-quick

超越输入法的速成方案仓。产品默认方案是 `quick5`，取仓颉首尾二码输入，并支持词句连打。方案由 Rime / BIMKit 加载，客户端方案选单直接读取 `quick5.schema.yaml` 里的 `switches` 文案。

本仓是方案源。运行时还会叠加共享资源仓 [SharedSupport](https://github.com/Beyond-Input-Method/SharedSupport)，包括拼音反查、香港表情词表、简繁 OpenCC 和 `hant_charset_filter`。产品文案使用香港繁体，默认输出繁体。

## 启用方案

`default.custom.yaml` 当前只启用一个方案：

| schema_id | 名称 | 说明 |
|---|---|---|
| `quick5` | 速成 | 仓颉首尾二码，依赖 `luna_quanpin` 做拼音反查 |

目录里还保留未进入当前选单的仓颉方案，这些文件继续使用原来的 `simplification` 开关：

| schema_id | 名称 | 说明 |
|---|---|---|
| `cangjie5` | 倉頡五代 | 仓颉五代，含扩展区汉字 |
| `cangjie5_express` | 倉頡五代·快打模式 | 单字快打，唯一候选自动上屏 |

仓颉产品方案在 [bim-cangjie](https://github.com/Beyond-Input-Method/bim-cangjie)。本仓保留这两份文件，是为了速成部署时仍能引用仓颉码表和相关依赖。

## 方案选单

`quick5` 的开关顺序与拼音产品对齐，文案使用香港繁体，并默认繁体：

| 顺序 | name | 菜单文案 |
|---|---|---|
| 1 | `ascii_mode` | 中文輸入 / 英文輸入 |
| 2 | `ascii_punct` | 中文標點 / 英文標點 |
| 3 | `traditionalization` | 簡體 / 繁體 |
| 4 | `emoji` | 關閉表情 / 開啟表情 |
| 5 | `full_shape` | 半形 / 全形 |

`traditionalization` 带 `reset: 1`，默认繁体。速成码表本身是繁体，简繁不能只靠简化器反向转换，因此由 `lua_filter@*hant_charset_filter` 处理：打开繁体时走 `t2hk.json`，关闭时走 `t2s.json`。表情由 `simplifier@emoji` 处理，词表为 SharedSupport 中的 `opencc/emoji_hk.json`。

`default.custom.yaml` 会记住 `ascii_punct`、`traditionalization`、`emoji`、`full_shape`。

## 目录结构

```
bim-quick/
├── default.custom.yaml          # 启用 quick5，以及选单记忆
├── quick5.schema.yaml           # 速成方案
├── quick5.dict.yaml             # 速成词典，导入仓颉基础码表和速成增补
├── quick5.supplement.dict.yaml
├── cangjie5.schema.yaml         # 未启用的仓颉五代
├── cangjie5_express.schema.yaml
├── cangjie5*.dict.yaml          # 仓颉码表
├── scripts/                     # 拆码表、抽字根
├── themes/public/               # 公共主题预设
├── AUTHORS
└── LICENSE                      # GNU LGPL v3
```

`build/`、`user.yaml`、`*.userdb/`、`installation.yaml` 是部署或本地产物，不要当作方案源修改。

## 输入约定

- 速成码由仓颉编码派生：取首尾二码，规则写在 `speller/algebra`。
- 编码字母是仓颉字根对应的 `a` 到 `z`，候选注释显示 `日月金木水火土…`。
- `` ` `` 进入拼音反查，词典为 `luna_pinyin`，棱镜为 `luna_quanpin`。
- 方案可选用八股文语言模型，补丁入口是 `grammar:/hant?`。
- 候选过滤包含 `tx_filter`、`stroke_filter`，需要对应的 BIMKit / librime 插件。
- Lua 过滤器必须写成 `lua_filter@*hant_charset_filter`，前面的 `*` 才会让 rime-lua 加载模块。

## 部署

方案目录作为 Rime 用户目录，SharedSupport 作为共享目录。可用仓库中的 `rime_deployer` 编译：

```bash
rime_deployer --build <bim-quick 目录> <SharedSupport 目录> <bim-quick 目录>
```

部署前确认 SharedSupport 已包含：

- `luna_quanpin` 反查方案，以及它所继承的 `luna_pinyin` 词典
- `lua/hant_charset_filter.lua`
- `opencc/emoji_hk.json`、`emoji_hk.txt`、`others_hk.txt`
- `opencc/t2hk.json`、`t2s.json`

修改方案、码表或 `default.custom.yaml` 后需要重新部署，客户端才会读到新的选单和候选。

## 相关仓库

- [SharedSupport](https://github.com/Beyond-Input-Method/SharedSupport)：共享方案、OpenCC、Lua
- [bim-cangjie](https://github.com/Beyond-Input-Method/bim-cangjie)：仓颉产品方案
- [space](https://github.com/Beyond-Input-Method/space)：主题、默认方案入口
- [bim-pinyin](https://github.com/Beyond-Input-Method/bim-pinyin)：拼音方案，开关基准

## 授权

本仓沿用上游仓颉方案的 [GNU Lesser General Public License v3](LICENSE)。
