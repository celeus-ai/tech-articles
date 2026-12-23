---
title: Rのt.test()の出力を一行ずつ読む
tags:
  - R
  - 統計学
  - 統計
  - データ分析
  - t検定
private: false
updated_at: '2026-12-23T18:22:30+09:00'
id: 7bc4f886397b9a639625
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

Rの`t.test()`は、一般的なt検定をひとつの関数で実行できますが、出力が短いために読み違えやすい関数でもあります。このメモでは一つの比較を実行し、出力を一行ずつ読んでいきます。組み込みデータの`iris`を使うので、各ブロックをそのままRの新しいセッションに貼り付けて試せます。

## 問いとデータ

アヤメの種versicolorとvirginicaで、がく片の長さの平均に差はあるでしょうか。各個体の測定値は一つで、どちらかの種に属するため、計画は二つの独立した群の比較です。三つ目の種を先に除くと、各群に50個体が残ります（合計100個体）。

```r
d <- subset(iris, Species %in% c("versicolor", "virginica"))
d$Species <- droplevels(d$Species)
table(d$Species)
```

検定の前に群のサイズを確認してください。因子の水準の順序も重要です。差の符号が水準の順序で決まるためです。ここではversicolorが最初の水準なので、差は「versicolor引くvirginica」になります。

## 既定はWelchの検定

式と二水準のグループ変数を渡すと、`t.test()`は等分散を仮定しないWelchの検定を実行します。

```r
t.test(Sepal.Length ~ Species, data = d)
```

```text
	Welch Two Sample t-test

data:  Sepal.Length by Species
t = -5.6292, df = 94.025, p-value = 1.866e-07
alternative hypothesis: true difference in means between group versicolor and group virginica is not equal to 0
95 percent confidence interval:
 -0.8819731 -0.4220269
sample estimates:
mean in group versicolor  mean in group virginica 
                   5.936                    6.588 
```

同じ比較を、筆者が開発している統計ツールCeleusのエンジン（シードを固定して毎回同じ結果を返す）でも実行しました。結果は同じ値になりました。t = -5.629、自由度は94.03、p < 0.001、差の95%信頼区間は-0.882から-0.422です。

## 出力を一行ずつ読む

**タイトル行。** 「Welch Two Sample t-test」は実行されたt検定の名前です。「Two Sample」は独立した二群を意味します。「Welch」の語がなければ、Studentの検定が実行されています。

**統計量の行。** t値の-5.6292は、推定された差を標準誤差で割った値です。自由度(94.025)が小数になるのは、Welchの方法が二つの群の分散とサイズから自由度を推定するためです。p値は指数表記で出力されます。1.866e-07は0.0000001866を意味します。報告ではp < 0.001と書きます。

**対立仮説の行。** この行は差の向きを示します。差は「versicolor引くvirginica」なので、tが負であることは、versicolorのがく片のほうが短いことを意味します。水準の順序を入れ替えると区間の符号が変わり、p値は変わりません。

```r
d2 <- d
d2$Species <- relevel(d2$Species, ref = "virginica")
t.test(Sepal.Length ~ Species, data = d2)$conf.int
```

**信頼区間。** 区間（-0.882から-0.422）は、データと両立する真の差の範囲を95%の水準で示したものです。この区間はゼロを含まず、群の平均と比べて幅が狭いといえます。区間を主な結果として扱い、p値はそれを補うものとして扱ってください。

**標本推定値。** 群の平均は、versicolorが5.936、virginicaが6.588です。差そのものは出力されません。自分で引き算をしてください。versicolorのほうが0.652短くなっています。

## 出力に含まれないもの

`t.test()`は効果量を返しません。Cohenのdは、平均の差をプールした標準偏差で割った値です。この比較では、エンジンはd = -1.126を報告し、95%区間は-1.546から-0.701でした。p値が示すのは、二つの種の平均が同じだとしたらこのデータは意外なものだ、ということだけです。差の大きさを示すのは、効果量と区間です。

## var.equal = TRUEのStudentの検定

`var.equal = TRUE`を指定すると、二つの分散をプールし、自由度は整数になります。タイトルからWelchの語が消えます。

```r
t.test(Sepal.Length ~ Species, data = d, var.equal = TRUE)
```

自由度は98になり、区間はほとんど動きません。ここで二つの検定がほぼ一致するのは、どちらの群も50個体だからです。群のサイズも散らばりも異なる場合は、プールした方法が誤解を招く恐れがあります。これが、Welchの検定がデフォルトとして妥当な理由です。先に分散を検定して、どちらを使うかを決めるべきではありません。この例ではLeveneの検定のp値は0.314でしたが、これは各群50個体では散らばりの差を検出できなかったというだけの意味です。

## 正規性の仮定を確認する

t検定に必要なのは、平均の差の標本分布が正規分布に近いことで、生の値が正規である必要はありません。それでも、各群を一度確認しておく価値はあります。

```r
tapply(d$Sepal.Length, d$Species, shapiro.test)
```

エンジンによる群ごとのShapiro-Wilk検定では、正規性に反する証拠は見つかりませんでした。versicolorはW = 0.978(p = 0.465)、virginicaはW = 0.971(p = 0.258)です。標本が小さいと有意でない結果は弱い根拠にすぎないので、この検定にはQ-Qプロット（`qqnorm()`と`qqline()`）を組み合わせてください。

## 他の計画でも同じ関数

- 一つの群を固定値と比較する場合: `t.test(x, mu = 0)`
- 同じ対象の二回の測定の場合: `t.test(x, y, paired = TRUE)`。このメモで使ったRのバージョンでは、フォーミュラ形式は`paired = TRUE`を受け付けません。二つのベクトルを渡すか、`Pair(x, y) ~ 1`と書くか、差に対して一標本t検定を行い、ゼロと比較してください。

## 実行した内容を記録する

検定の名前、統計量、自由度、p値、区間、効果量を報告し、分析を再実行できるように、シードとRのバージョンをスクリプトと一緒に保存してください。このメモは、より長い実例を短くまとめたものです。元の記事には、対応のある場合と一標本の場合、再現可能なスクリプトも載っています。

- [完全な実例](https://celeus.ai/blog/t-test-in-r/)
- [Celeus](https://celeus.ai)
