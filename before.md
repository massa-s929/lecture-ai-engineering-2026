[model] gemini-3.5-flash-lite
LoRAとQLoRAの主な違いは、モデルの本体（元の重み）をそのまま保持するか、さらに圧縮して省メモリ化するかという点にあります。

* **LoRA（Low-Rank Adaptation）**
  * 元の重みは固定し、細長い2つの小さな行列（低ランクの差分行列）だけを学習します（第2回・PDF p.51, 52）。
  * 本体はそのままの精度（16-bit等）で保持します（第2回・PDF p.51）。

* **QLoRA（Quantized LoRA）**
  * LoRAの仕組みに加え、**元の重みを4bitに圧縮（量子化）**することで、さらに少ないメモリで微調整を行えるようにした手法です（第2回・PDF p.51, 52）。

このように、QLoRAはLoRAをベースにしつつ、元の重みを4bitにしてより省メモリ化を図ったものとなっています（第2回・PDF p.51, 52）。

--- trace ---
[tool call]   search_materials({'query': 'LoRA QLoRA 違い'})
[tool return] search_materials -> {"results": [{"page_id": "lec02-main-p052", "document_id": "lec02-main", "lecture": 2, "document_title": "基盤モデルの仕組み", "s…
[time] 回答完了まで 2.33 秒（検索・埋め込みを含む）
[usage] 入力 2,993 tokens / 出力 250 tokens / モデル応答 2 回
[cost] 生成APIの推定コスト: $0.001523 USD（埋め込み・索引構築分は含まない）
