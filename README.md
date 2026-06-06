# Perlin ノイズ流線フィールド

疑似 Perlin（勾配）ノイズで生成したベクトル場に粒子 500–3000（スライダ可変）を放流し、軌跡を Canvas に微小透明度で重ね描きするジェネラティブ・アート SPA。各粒子は (x, y) からノイズ角を取得して進む。

スライダで「粒子数 / ノイズ周波数 / 速度 / 色相 HSL H / 色相幅 / 軌跡濃度」、セレクタで「ブレンドモード（normal / screen / multiply / lighter）」を制御。シード再生成で permutation table を入替、画は変わる。Pause / Reset / PNG 書出、localStorage に直近 3 設定を保存。1 ファイル完結、Tailwind CDN のみ、日本語 UI・aria-label・キーボード（Space/R/S）対応。
