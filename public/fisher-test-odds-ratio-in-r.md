---
title: Rのfisher.test()のオッズ比が手計算と合わない理由
tags:
  - R
  - 統計学
  - 統計
  - データ分析
private: false
updated_at: '2026-12-31T20:32:33+09:00'
id: ddb601b2116cb287ecd5
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

2×2表のオッズ比は「たすき掛け」で計算できます。ところが、同じ表を`fisher.test()`に渡すと、少し違うオッズ比が表示されます。計算ミスではなく、推定の方法が違うためです。架空の小さな表で、両方の値を並べて確かめます。

## 表を作り、二つのオッズ比を比べる

新旧の案内文をそれぞれ12人に送り、返信の有無を数えたという架空のデータです。前半で二つのオッズ比を比べ、後半では`fisher.test()`の推定値を自分で計算します。

```r
# 架空の2×2表：行は案内文、列は返信の有無
tab <- matrix(c(9, 4, 3, 8), nrow = 2,
              dimnames = list(案内文 = c("新", "旧"), 返信 = c("あり", "なし")))
print(tab)
res <- fisher.test(tab)
print(res)
sample_or <- (tab[1, 1] * tab[2, 2]) / (tab[1, 2] * tab[2, 1])
print(c(手計算 = sample_or, fisher = unname(res$estimate)))
# 行と列の合計を固定したときの確率から、推定値を自分で求める
x <- 1:12
loglik <- function(b) {
  w <- lchoose(12, x) + lchoose(12, 13 - x) + b * x
  w[x == 9] - log(sum(exp(w)))
}
own <- exp(optimize(loglik, c(-5, 5), maximum = TRUE, tol = 1e-8)$maximum)
print(own)
stopifnot(abs(own - res$estimate) < 0.001)
```

検定の出力は次のとおりです。

```text
	Fisher's Exact Test for Count Data

data:  tab
p-value = 0.09953
alternative hypothesis: true odds ratio is not equal to 1
95 percent confidence interval:
  0.7824285 51.9088650
sample estimates:
odds ratio 
  5.512388 
```

## 手計算の6.00と、出力の5.51

手計算は（9×8）÷（3×4）で6.00です。これは標本オッズ比と呼ばれ、二つの群の返信のオッズ、9÷3＝3と4÷8＝0.5の比です。

`fisher.test()`の5.51は、条件付き最尤推定値です。フィッシャーの正確検定は、行と列の合計を固定して考えます。この表なら「新」が12人、「旧」が12人、「返信あり」が13人という合計を動かさずに、左上のセルに入りうる1から12までの値を考えます。その条件のもとで、実際に観測された9という値が最も出やすくなるオッズ比を探すと、5.51になります。

コードの後半では、この探索を`optimize()`で行いました。結果は5.512387で、`fisher.test()`の5.512388と小数第5位まで一致しています。

![オッズ比を変えたときの条件付き尤度の曲線。頂点は5.51にあり、標本オッズ比の6.00は頂点より少し右にある。](https://raw.githubusercontent.com/celeus-ai/tech-articles/main/images/fisher-test-odds-ratio-in-r-903ccdb4d082184a.png)

## p値と信頼区間を読む

両側のp値は0.0995です。オッズ比が1で、行と列の合計が固定されているとき、観測された表と同じかそれより起こりにくい表の確率を合計した値です。

95%信頼区間は0.78から51.9までと、とても広くなりました。24人のデータでは、新しい案内文のほうが返信のオッズが少し低い場合から、大幅に高い場合までを区別できません。p値が0.05を超えたことは、二つの案内文に差がないという証明ではありません。

## 報告するときの注意

オッズ比を書くときは、どちらの方法で求めた値かを添えます。`fisher.test()`の信頼区間を使うなら、点推定値も同じ出力の5.51にそろえると、読む人が迷いません。6.00を載せる場合は「標本オッズ比」と書きます。

表の向きも確認してください。行の順番を入れ替えると、オッズ比は逆数になります。また、`fisher.test()`がオッズ比と信頼区間を返すのは2×2表のときだけです。

オッズ比は、返信した人の割合の比ではありません。この例の返信率は75%と約33%で、割合の比は2.25です。

結果の書き方は[Fisherの正確検定の報告例（英語）](https://celeus.ai/blog/how-to-report-fishers-exact-test/)でも説明しています。関数の定義は[Rのヘルプ](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/fisher.test.html)で確認できます。
