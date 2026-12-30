---
title: Rのchisq.test()の出力を一行ずつ読む：残差でセルを確かめる
tags:
  - R
  - 統計学
  - 統計
  - データ分析
private: false
updated_at: '2026-12-30T20:31:57+09:00'
id: ddea0498de599af28390
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

`chisq.test()`の出力は短く、p値が小さいことはすぐに分かります。一方で、表のどこがずれているのかは表示されません。ここでは組み込みデータの`HairEyeColor`を使い、出力の各行を読んだあと、期待度数と標準化残差でセルごとに確かめます。新しいRのセッションで、そのまま実行できます。

## 表と検定

`HairEyeColor`は、592人の学生の髪の色、目の色、性別をまとめた三次元の表です。性別を合算し、髪の色と目の色の4×4表にして独立性の検定を行います。

```r
# HairEyeColorを性別についてまとめ、髪の色と目の色の4×4表にする
tab <- margin.table(HairEyeColor, c(1, 2))
print(tab)
res <- chisq.test(tab)
print(res)
print(round(res$expected, 1))
print(round(res$stdres, 2))
n <- sum(tab)
v <- sqrt(unname(res$statistic) / (n * (min(dim(tab)) - 1)))
print(c(n = n, smallest_expected = min(res$expected), cramers_v = v))
```

```text
	Pearson's Chi-squared test

data:  tab
X-squared = 138.29, df = 9, p-value < 2.2e-16
```

## 出力を一行ずつ読む

**見出しの行。** 「Pearson's Chi-squared test」は、ピアソンのカイ二乗検定であることを示します。2×2表では既定でイェーツの連続性補正がかかり、見出しに「with Yates' continuity correction」と付きます。今回は4×4表なので補正はありません。

**データの行。** 検定に渡したオブジェクト名です。意図した表かどうかは、直前の`print(tab)`で確認します。

**X-squared。** 各セルの「観測度数と期待度数の差の二乗を期待度数で割った値」を合計したもので、138.29です。

**df。** （行の数−1）×（列の数−1）で、ここでは9です。

**p-value。** 髪の色と目の色が独立だとしたときに、これ以上大きな統計量が得られる確率です。`< 2.2e-16`は非常に小さいという表示で、0という意味ではありません。関連の強さも表しません。

## 期待度数を確認する

カイ二乗分布による近似は、期待度数が小さいと当てになりにくくなります。今回の最小の期待度数は約7.68です。期待度数が5を下回るセルが一つでもあると、Rは近似が不正確かもしれないという警告を出します。その場合は`fisher.test()`や、`simulate.p.value = TRUE`の指定を検討します。

## どのセルがずれているか

`res$stdres`は標準化残差です。独立という仮定のもとではおおむね標準正規分布に従うので、絶対値が大きいセルほど期待からのずれが目立ちます。

![髪の色と目の色の各セルの標準化残差。金髪と青い目が+9.97で最も大きく、金髪と茶色の目が-8.33で最も小さい。](https://raw.githubusercontent.com/celeus-ai/tech-articles/main/images/chisq-test-r-output-322302e8e2f958a7.png)

金髪で青い目のセルは+9.97で、独立の場合の期待より多く観測されています。金髪で茶色の目は−8.33で、期待より少なくなっています。黒髪で茶色の目も+6.14と多めです。16個のセルを一度に見ているので、2を少し超える程度の値は控えめに解釈してください。

## 関連の強さ

Cramérの V は約0.28でした。これは表全体の関連の大きさを0から1で表す値で、p値とは別に報告します。どの値を大きいと考えるかは、分野と問いによって変わります。

## 注意すること

この検定は、一人が一つのセルにだけ数えられ、観測が互いに独立であることを仮定しています。割合ではなく度数を渡してください。このデータは一つの大学の学生を集めたものなので、結果を一般の人々にそのまま当てはめることはできません。関連があることは、一方が他方の原因であることを意味しません。

方法の選び方については[こちらのガイド](https://celeus.ai/guides/choosing-a-statistical-test/)にまとめています。
