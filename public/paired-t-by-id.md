---
title: Rで対応のあるt検定を確かめる：IDで並べて差を取る
tags:
  - R
  - 統計学
private: false
updated_at: '2027-01-01T20:32:57+09:00'
id: 7f07e894f379f3678268
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

対応のあるt検定で、二つの列をそのまま渡してよいのは、同じ行が同じ対象を表すときです。Rの組み込みデータ sleep には、10人について二つの条件で測った睡眠時間の増加量が入っています。元の表では一人分の記録が二行に分かれているので、まず ID を使って横持ちにします。

![10人の差。ID 5は0時間、ID 9は4.6時間、平均は1.58時間。](https://raw.githubusercontent.com/celeus-ai/tech-articles/main/images/paired-t-by-id-4380e15957ea18a3.png)

## 引き算の向きを決める

条件2から条件1を引きます。先頭の人の差は1.2時間です。差が0の人も、対応が取れているので分析に含めます。

```r
# 同じ10人の測定値を対応させ、引き算の向きをそろえる
wide <- reshape(sleep, idvar="ID", timevar="group", direction="wide")
stopifnot(nrow(wide)==10, all(complete.cases(wide)))
change <- wide$extra.2-wide$extra.1
by_pair <- t.test(wide$extra.2, wide$extra.1, paired=TRUE)
by_change <- t.test(change)
print(by_pair)
print(change)
print(all.equal(by_pair$p.value, by_change$p.value))
stopifnot(isTRUE(all.equal(by_pair$p.value,by_change$p.value)))
```

## 同じ結果になる理由

10人分の差の平均は1.58時間です。差の母平均が0という仮説を検定すると、t値は4.0621、自由度は9、両側のp値は約0.00283でした。平均差の95%信頼区間は約0.70時間から2.46時間です。

最後の行では、対応のある検定と、差を一列にまとめた一標本の検定で、p値が一致することを確認しています。二つの検定が一致しても、元のIDが正しいことまでは保証できません。自分のデータでは、同じIDと条件の組み合わせが重複していないか、片方しか記録のない人がいないかを先に確認してください。

この例では対象者間の独立性と、差の分布がおおむね正規分布に従うことを仮定しています。10人と少ないので、差の一覧も一緒に確認しておくと、大きな値が平均にどう影響するかを考えやすくなります。
