# インストール

![MM_Decimation Icon](./images/MM_Decimation.png)

## 動作環境
- **OS**: Windows
- **Maya**: Python 3 が動作するバージョン (Maya 2022以降推奨)
- **Blender**: Blender 3.0以降 (インストール済みであること)

## ダウンロード

最新版は以下からダウンロードしてください。

[MM_Decimation v1.0.0 をダウンロード (zip)](/MM_Decimation_v1.0.0.zip)

## 手順

1. `MM_Decimation` フォルダ一式を、任意の場所に保存します。
   - 推奨: `C:\Users\<ユーザー名>\Documents\maya\scripts\00_MM\MM_Decimation`

2. Mayaを起動します。
3. スクリプトエディタ (Pythonタブ) に以下のコードを入力し、実行します。
   ※ パスは保存した場所に合わせて変更してください。

```python
import sys
import os

# ツールフォルダへのパス
tool_path = r"C:\Users\<ユーザー名>\Documents\maya\scripts\00_MM\MM_Decimation（上記ツールを保存した場所）"

if tool_path not in sys.path:
    sys.path.append(tool_path)

import mm_decimation_ui
import importlib
importlib.reload(mm_decimation_ui)
mm_decimation_ui.show_ui()
```

4. 頻繁に使用する場合は、上記のコードをシェルフに登録しておくと便利です。
