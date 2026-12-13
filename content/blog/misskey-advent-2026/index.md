---
title: "絶対にズレない時報BOTを作る"
description: "定刻に起動してAPI叩いて投稿するだけがBOTじゃない"
date: 2026-12-13T00:00:00+09:00
draft: false
tags: [blog, misskey]
categories: [blog]
summary: "この記事はMisskey Advent Calendar 2026 13日目の記事です"
---

{{< alert "circle-info" >}}
この記事は[Misskey Advent Calendar 2026](https://adventar.org/calendars/12879) 13日目の記事です。
{{< /alert >}}

{{< adventar url="https://adventar.org/calendars/12879" >}}

## はじめに

はじめましての方ははじめまして、そうでない方はこんにちは。サンセット([@sunset@mi.sunset0916.net](https://mi.sunset0916.net/@sunset))です。

さんせすきーという小規模なMisskeyサーバーの管理者をやっている美少女 **[要出典]** です。

さんせすきーには、10分毎に時刻をお知らせするBOTが2つ存在しており、それぞれ下1桁が0分と5分のタイミングで投稿しています。

0分のBOTを使えば10分単位の時報に、5も組み合わせれば5分単位の時報としても利用することができます。

本日より、この2つのBOTは絶対に時間ズレを起こさない設計に変更されました。

今回はこちらの内容について紹介していきます。

## 従来の時報BOT

これまでのさんせすきー時報BOTは、Cloudflare Workersのcronスケジュールで起動され、毎回その場で投稿を行う方式でした。

この方式のメリットは実装が非常に楽であることで、動作テストも含めて30分もかからずに作ることができます。

しかし、cronスケジュールは起動開始の時間であり、Workersの起動やAPI実行時の遅延は考慮されていません。  
そのため、実際は40～50秒程度遅れて投稿されていました。

他鯖の事例では、少し前に起動だけさせて投稿時間まで待機させるというものもありました。  
こちらであればWorkers側の遅延は考慮しなくて良いため、投稿遅延を大幅に減らすことができます。

しかし、Misskeyサーバー側のAPI受付遅延があった際はミリ秒～数秒レベルの投稿遅延が発生する可能性があり、完璧とは言えません。

Misskeyにはv2025.10.0から予約投稿の機能が実装されており、これを活用できれば絶対にズレることのない時報BOTが作成できるのではないかと考えたのが今回の本題です。

## 絶対にズレない時報BOT

旧時報BOTと同じく、Cloudflare Workersのcronトリガーによる実行を主軸に実装をしていきます。

まずは、BOTに渡す権限について確認していきます。

予約されている投稿に被りがないか、どこまで予約済みかを取得するために、アカウント情報の取得権限が必要になります。  
また、予約投稿にはアカウント情報の変更権限が必要です。

従来のBOTでは、ノートの作成権限のみのトークンを使用していたため、トークンを再発行しました。

次に、実装すべき機能について考えます。

従来のBOTはシンプルに投稿のAPIを叩くだけでしたが、今回はそうはいきません。

投稿を予約するにあたって、何時間先まで予約するか、予約したい時間は既に予約済みでないか、そもそも予約の最大数に達していないかということを考える必要があります。

そのため、まずは`/api/i`で自身のロールを確認し、予約の最大数を取得します。

次に、以下のように現在の予約状況を確認し、不足している時刻を探します。  
今回は最大24時間分の投稿を予約するよう実装しています。

```typescript
if (!draft.isActuallyScheduled) continue;
scheduledCount++;
scheduledTimes.add(draft.scheduledAt);

// 24時間分の候補から、予約済みの時刻を除く
const missing = slots.filter(slot => !scheduledTimes.has(slot));
```

確認ができたら、予約のAPIに対して投稿を行います。

```typescript
const response = await this.request("notes/drafts/create", {
  text,
  scheduledAt,
  isActuallyScheduled: true,
  visibility: account.visibility,
  localOnly: account.localOnly,
});
```

この流れを10分おきに行い、APIのレートリミットや最大予約数を考慮し、徐々に予約が準備されるようになっています。

さんせすきーでは、10分毎に24時間先までの投稿をストックするように実装したため、BOTのメンテナンスやCloudflareの障害があっても、24時間までは絶対にズレないBOTとなりました。

## おわりに

今回は、ずっとやりたかった「絶対にズレない時報BOT」を実現させました。

こちらが紹介した仕組みで動作しているBOTです。  
是非フォローしてくださいね。

[@jiho10m@mi.sunset0916.net](https://mi.sunset0916.net/@jiho10m)  
[@jiho5m@mi.sunset0916.net](https://mi.sunset0916.net/@jiho5m)

それでは、また次回。
