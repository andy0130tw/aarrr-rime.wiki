欲使用，先複製 `opencc_starburst/*` 至 RIME 使用者資料目錄的 `opencc` 資料夾下 (沒有請自己建立一個)。

接著在輸入方案中加入以下開關：

```yaml
switches: 
  # ...
  - name: starburst
    states: [ '正常', '煞氣' ]
```

並在 `engine/filters` 新增一個 `simplifier` 名為 `simp_starburst`，在樹根定義以下轉換器：

```yaml
simp_starburst:
  option_name: starburst
  opencc_config: starburst.json
  # 提示原本形式的字詞，刪除此行則關閉
  tips: all
```

然後重新 deploy 就可以在方案選單打開煞氣轉換器囉！
