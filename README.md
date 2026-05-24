# Symmetry Groups and Conservation Laws on Differential Equations

## 論文情報
- 和文題目: 微分方程式系の対称群と保存則
- 英文題目: Symmetry Groups and Conservation Laws on Differential Equations
- 著者: 渡邉 学 (Manabu WATANABE)
- 原稿日: 1993-03-31（改訂注記あり）
- 原稿ファイル: `Symmetry.tex`

## このリポジトリの目的
本リポジトリは、微分方程式系の
- 対称群（幾何学的対称群・一般化対称群）
- 保存則
- 変分構造（ネーターの定理・変分複体）
- ハミルトン構造（特に双ハミルトン系）

を体系的に整理し、KdV方程式およびKdV-Burgers方程式を例に具体計算まで行った論文原稿を管理するものです。

## 内容の要約
### 1. 序文
- 研究目的を、Olver らの流れに沿って設定。
- ネーター対応（対称性と保存則）を基礎にしつつ、KdV方程式では保存則の豊富さに比べて古典的対称群が少ない点を動機に、一般化対称群・再帰作用素へ議論を拡張。

### 2. 対称群と保存則
- 幾何学的対称群と一般化対称群の定義、無限小生成子、発展形式、同値性を整理。
- 再帰作用素の定義と、対称性階層生成の枠組みを提示。
- 保存則の定義・自明性・特性（characteristic）を整理。
- 変分対称群とネーターの定理を通じて、保存則との対応を明示。
- 変分複体を導入。
- KdV-Burgers方程式について対称群を計算し、KdVとの比較を実施。

### 3. 発展方程式のハミルトン系
- ポワソン括弧積とハミルトン作用素の関係を定式化。
- 一階ハミルトン作用素とダルブー型の議論を整理。
- 双ハミルトン系（Hamilton pair）を導入し、保存則・対称性の階層との関係を記述。
- 「自明な双ハミルトン系」に関する議論を与える。
- KdV方程式の双ハミルトン構造からKdV階層を導出。

## キーワード
- Lie対称解析
- 一般化対称群
- 再帰作用素
- 保存則
- ネーターの定理
- 変分複体
- ハミルトン作用素
- 双ハミルトン系
- KdV / KdV-Burgers

## ファイル構成
- `Symmetry.tex`: 論文本体（LaTeXソース）
- `Symmetry.pdf`: コンパイル済みPDF

## コンパイル方法
TeX Live 環境で以下を実行してください。

```powershell
latexmk -pdf -interaction=nonstopmode -halt-on-error Symmetry.tex
```

クリーンビルドする場合:

```powershell
latexmk -C
latexmk -pdf -interaction=nonstopmode -halt-on-error Symmetry.tex
```

## 注記（現状）
- 参照文献キーの一部に未解決警告が出る場合があります（PDF生成は可能）。
- しおり文字列由来のPDF互換問題を避けるため、`hyperref` の `bookmarks=false` を使用しています。
