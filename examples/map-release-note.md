## 简体中文

- 新增两张主题关卡。

## English

- Added two themed levels.

<!-- oc2-map
# Release tag 示例为 example-dinner，附件如 example-dinner_v1.0.0.zip。
# 请把身份与关卡名替换为 ZIP 内 info 中的值，并核对关系和资产版本。
level_set_name = "ExampleDinner"
level_set_name_zh = "示例晚餐铺"
author = "ExampleAuthor"
level_names = [
  { name = "Soup at Sunset", name_zh = "日落浓汤" },
  { name = "Evening Banquet", name_zh = "晚间宴席" },
]
name_i18n.zh-CN = "示例晚餐铺"
name_i18n.en = "Example Dinner"
note_i18n.zh-CN = "两张主题关卡。"
note_i18n.en = "Two themed levels."
asset = "${tag}_v${version}.zip"
asset_versions = [{ mapset_version = "1.0.0", info_version = "1.0.0" }]
requires = { "dev.gua.overcooked.diylevel" = ">=0.11.1" }

[conflicts]
"com.example.legacyloader" = { version = "<2.0", location = "BepInEx/plugins/Legacy" }
# 此 hash 仅用于演示格式。请删除 hash 字段或使用旧文件真实的 SHA-256。
"common-legacy" = { filepath = "BepInEx/plugins/Legacy/common-legacy", hash = "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef" }
-->
