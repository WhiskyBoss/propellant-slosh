# 燃料晃動動力學 Propellant Slosh

單一自包含 `index.html`（零外部相依）的教學網站：圓柱貯箱第一晃動模態以 Dodge 等效單擺模型表示（ω_s²=(ξ₁a/R)·tanh(ξ₁h/R)，ξ₁=1.8412），與太空船姿態 PD 控制迴路耦合（Lagrange 方程式、RK4 積分），含力矩飽和、死區與一階致動器延遲。

- 三種預設：穩定設計／裕度侵蝕（共振峰高出 0 dB、條件穩定）／極限環（飽和＋死區維持持續振盪）。
- 指標：晃動頻率、晃動質量、等效擺長、主交越相位裕度（剛體 vs 含晃動）、共振峰增益裕度、末段振幅、線性化特徵值（Faddeev–LeVerrier + Durand–Kerner）。
- 時域圖與開迴路波德圖；`window.__app` 暴露 `sloshParams`、`simulate`、`phaseMargin`、`resonancePeak`、`eigenvalues` 等。

⚠️ 小角度、單模態、平面運動的示意／教學模型；非營利教育用途，不可用於真實飛控設計。
