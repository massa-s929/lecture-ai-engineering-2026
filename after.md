[model] gemini-3.5-flash-lite
LoRAとQLoRAの主な違いは、モデルの本体（元の重み）をそのまま扱うか、圧縮して扱うかという点にあります。講義資料に基づいたそれぞれの特徴と違いは以下の通りです。

- LoRA（Low-Rank Adaptation）
  - 元の重みは固定して学習せず、細長い2つの小さな行列の積（低ランク）で表される変化分（差分）だけを学習します。（第2回・PDF p.51, p.52）
  - 本体の重みはそのまま保持されます。

- QLoRA（Quantized LoRA）
  - LoRAの仕組みに加え、元の重みを4bit（数値を粗く保存）に圧縮して省メモリ化を実現した手法です。（第2回・PDF p.51, p.52）
  - 本体の重みを4bitにすることで約1/4に縮小し、より少ないメモリ（大きなモデルもGPU1台など）で微調整を行うことができます。（第2回・PDF p.52）

このように、LoRAは「差分のみを学習する手法」であるのに対し、QLoRAは「LoRAの手法に加え、元の重みを4bitに圧縮することでさらに省メモリ化した手法」という違いがあります。（第2回・PDF p.51, p.52）

--- trace ---
[tool call]   search_materials({'query': 'LoRA QLoRA 違い'})
[tool return] search_materials -> {"results": [{"page_id": "lec02-main-p052", "document_id": "lec02-main", "lecture": 2, "document_title": "基盤モデルの仕組み", "s…
[time] 回答完了まで 2.78 秒（検索・埋め込みを含む）
[usage] 入力 3,057 tokens / 出力 314 tokens / モデル応答 2 回
[cost] 生成APIの推定コスト: $0.001702 USD（埋め込み・索引構築分は含まない）
