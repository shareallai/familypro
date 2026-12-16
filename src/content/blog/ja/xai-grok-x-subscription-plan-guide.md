---
locale: "ja"
translationKey: "xai-grok-x-subscription-plan-guide"
title: "Grok新料金体系ガイド：統合プランの価格・特典・週間利用枠と移行手順、ユーザーの反応"
headline: "Grokの新プラン：Plus・Premium・Super・Ultraをどう選ぶか"
description: "Grokの新プランを月額・年額料金と週間共通枠で比較。SuperGrokやHeavyからの移行条件、第三者モデルとAPIの追加料金、返金、アカウント統合の注意点、RedditやCursorフォーラムの反応を紹介します。旧契約を維持するか、新プランに移るかの判断に役立ちます。"
summary: "既存ユーザーは旧プランを継続できます。新規契約では機能と週間枠を比較し、第三者モデル料金やHeavyの特典が必要なら移行前に確認しましょう。"
category: "AIサブスク比較"
pubDate: "2026-10-15"
updatedDate: 2026-12-16
author: "Mark"
service: "Grok"
tags: ["Grok", "xAI", "The X Subscription", "SuperGrok", "Cursor"]
relatedTranslationKeys: ["grok-plan-guide", "grok-build-guide"]
draft: false
---

**既存のSuperGrok・Heavyユーザーは、現時点で旧プランを継続できます。** 新規ユーザーはFree、Plus、Premium、Super、Ultraから選びます。有料の入口となるPlus（月額$8／年額$80）とPremium（月額$30／年額$300）の差額は月$22で、Premiumは週間枠がPlusの4倍になりGrok Botも利用できますが、Botの実行も同じ週間枠を消費します。既存契約の統合ルールは第4節、請求と返金は第5節で詳しく解説しています。

xAIは**2026年10月12日**に[The X Subscription](https://x.ai/news/x-subscription)を発表しました。**米ドル定価の確認日：2026-12-03／移行ルールの確認日：2026-10-15。** 記載の米ドル価格は**参考情報**で適用税は別です。地域別価格、割引、対象条件はアカウントの決済画面を優先してください。移行機能は対象アカウントへ順次提供されています。

## 1. 統合サブスクで使えるもの

Grokはチャット・音声・画像と動画生成、Cursorはコーディング、Grok Botはクラウド上のAIエージェントへの作業依頼を担います。対象となるGrokモデル利用を週間枠で共有し、個人Xアカウントを接続するとX特典も使えます。

新Premiumと旧X Premiumは別です。Superも旧SuperGrokの単なる改名ではありません。[旧名称の整理](../grok-plan-guide/)も参考にしてください。

## 2. 月額・年額料金と機能

[公式料金表](https://docs.x.ai/x-subscription/pricing)に基づきます。年額の月換算は12で割った参考値で、支払いは年単位です。

| プラン | 月額 | 年額 | 年額の月換算 | Plus比の利用枠 |
| --- | --- | --- | --- | --- |
| Free | $0 | $0 | $0 | 制限あり |
| Plus | $8 | $80 | 約$6.67 | 基準 |
| Premium | $30 | $300 | $25 | 4倍 |
| Super | $100 | $1,000 | 約$83.33 | 15倍 |
| Ultra | $200 | $2,000 | 約$166.67 | 50倍 |

Plusは軽いAI利用向け。PremiumではGrok Bot、最新Grokモデル、より速いチャット応答、クラウドエージェントなどが加わり、Superは混雑時のモデル優先アクセスを提供します。Ultraも無制限ではありません。BotはPremium以上で同じ週間枠を使います。

個人Xアカウントの接続後、Plusは認証マーク、クリエイターツール、広告削減、Premium以上はX Premium+の全特典を提供します。組織管理のXアカウントは接続対象外です。

TeamsはPremiumが月$30、Superが$100、Ultraが$200の席単位で、異なる席の混在と集中管理が可能です。Plusのチーム契約はありません。

## 3. 週間共通枠と追加料金

[公式利用ルール](https://docs.x.ai/x-subscription/usage-limits)では、対象の第一者利用を席ごとに共有します。Cursorで大きな作業をすれば、GrokやBotに残る枠は減ります。倍率から固定の質問数や動画本数は保証できません。

**CursorのClaudeやGPTなど第三者モデルは、最初の利用から別料金です。** 週間枠を使い切った場合は更新を待つか、前払いクレジットで追加利用します。[追加利用の条件](https://docs.x.ai/x-subscription/extra-usage)では、自動チャージは任意で、移行だけでは有効になりません。残高があっても支出上限に達すると止まる場合があります。

Grok APIは標準モデル料金で別請求となり、週間枠を使いません。Teamsでは各席の週間枠は独立し、追加利用の前払い残高を共有します。Enterpriseは契約条件によります。

CursorやGrok BuildでGrok 4.7 Fastを使う場合は消費単価も確認してください。公式料金文書では、同じモデルを高速基盤で提供し、短いコンテキストは標準token単価の2倍、長いコンテキストは1.5倍で製品プランに課金するとしています。公開APIとBuild無料枠にはありません。高速化しても一作業の消費量が同じとは限りません。

## 4. 旧プラン継続とアカウント統合

### 4.1 SuperGrok・Heavyを続ける場合

[移行は任意](https://docs.x.ai/x-subscription/do-i-have-to-switch)です。変更や解約をしなければ現在のプラン・価格・機能は継続します。独自割引と更新条件は請求画面で確認してください。HeavyとUltraのモデルや機能が完全に同じだと証明する公開比較表はありません。

### 4.2 統合は元に戻せない

[統合手順](https://docs.x.ai/x-subscription/unify-accounts)では、対象のGrok・Cursorアカウントを一つの契約とワークスペースにまとめます。サポートでも取り消せず、[新契約を解約](https://docs.x.ai/x-subscription/cancel)しても旧アカウントの分離や旧契約の復元はできません。

## 5. 返金と二重請求の確認

移行に含めた対象の直接課金契約は解約され、月額・年額とも残期間分が返金対象です。返金は元の支払い方法へ別途行われ、新契約は即時開始・全額請求となります。

| 元の購入経路 | 移行時の確認 |
| --- | --- |
| Web直接課金 | 選んだ旧契約が対象か確認。統合しない別アカウントの契約は継続 |
| Apple経由のCursor | Appleで自分で解約し、返金もAppleへ申請 |
| Apple経由のGrok・Bot・X Premium | 提供元が解約と残期間分の返金を申請。返金判断はApple |
| Google Play経由 | Playで更新状態を確認し、必要なら解約 |

有料Cursorを使っている場合は[Cursorの統合入口](https://cursor.com/unify)、Grokからは[Grokの統合入口](https://accounts.x.ai/unify)を利用します。メールアドレスは同一でなくても構いませんが、仕事用・個人用を含め、対象アカウントを正確に確認してください。

## 6. SNSとユーザーコミュニティの反応

**公開投稿の確認日：2026-10-15。** 以下はRedditとCursorフォーラムの具体例で、利用者全体の賛否を示す調査ではありません。個人の利用報告を公式の上限として扱うこともできません。

### 6.1 まとめ買いの利点と名称の混乱

[Grok Botの投稿](https://www.reddit.com/r/GrokBot/comments/1x4n5bu/the_x_subscription_what_grok_cursor_and_x_users/)は、従来合計約$90だった特典が$30にまとまる点を紹介する一方、Botも共通枠を使うと指摘しています。複数契約を持つ人には比較する価値がありますが、旧利用枠の合算ではありません。

[プラン名変更の質問](https://www.reddit.com/r/grok/comments/1x52age/hi_i_just_noticed_that_the_plan_names_have_changed/)では、旧SuperGrokユーザーが自分の契約はどれに相当するのかと困惑しています。返信にある名称の対応表だけでHeavyとUltraの同等性を判断すべきではありません。

### 6.2 Cursor利用者は第三者モデル料金を重視

[Cursorの質問スレッド](https://www.reddit.com/r/cursor/comments/1x5dp6w/please_explain_what_is_going_on_with_cursor/)にはAutoや旧契約の扱いについて異なる説明があり、[公式フォーラム](https://forum.cursor.com/t/introducing-the-x-subscription/174450)でも旧UltraユーザーがClaude・GPTの包含枠を確認しています。

確定しているのは、新統合プランで第三者モデルが初回から別料金になることです。すべての旧Cursor契約が自動移行したという意味ではありません。依存するモデル次第で総額は変わります。

### 6.3 Heavy利用者は実際の動画生成量を知りたい

[HeavyとUltraの比較質問](https://www.reddit.com/r/GrokAiDiscussion/comments/1x55chn/grok_ultra_sub/)では、動画制作に使うユーザーが実際の生成量と旧契約を失うことを心配しています。個人の本数報告は統制された比較ではなく、公式上限でもありません。同じモデル・長さ・解像度で必要な作業量を確認する必要があります。

## 7. プランと移行の判断

### 7.1 新規契約は月額から試す

たまに使うならFree、軽いAI利用とX特典ならPlusから始めます。追加請求が毎月発生して上位プランへの変更を迷うときは、まず何にクレジットを使ったかを確認してください。たとえばPlusでCursor上の第三者モデルに月$25使っている場合、税前合計は$33ですが、同じ利用をPremiumへ移しても第三者モデルは別課金のままのため合計$55になります。

Grok自体の利用で週間枠が尽きているなら、普段の追加チャージ額と月$22の差額を比較するのが判断基準です。Grok Botが必要な場合もPremiumが候補になります。週間枠が継続的に不足すればSuper、月$200に見合う高負荷が続くならUltraを検討し、年額契約は忙しい週と落ち着いた週の両方を見てから判断しましょう。

### 7.2 SuperGrokからPremiumへ

現在も移行後も月$30で、CursorのGrokによるコーディングやX Premium+が必要なら、Premiumは検討に値します。ただし第三者モデル枠の継承や、GrokとCursorの同時大量利用を保証するものではありません。

### 7.3 移行を急がないほうがよい場合

旧割引が安い、Heavy固有の特典が必要、第三者モデル費用が大きい、週間枠が足りるか不明なら、確認まで継続できます。仕事用と個人用を分けたい場合も、お試し目的で統合しないでください。

## References

- [xAI: Introducing The X Subscription](https://x.ai/news/x-subscription)
- [xAI: Current pricing and API billing](https://x.ai/pricing)
- [Documentation: Monthly, annual and team pricing](https://docs.x.ai/x-subscription/pricing)
- [Documentation: Subscription overview](https://docs.x.ai/x-subscription/overview)
- [Documentation: Keeping an existing plan](https://docs.x.ai/x-subscription/do-i-have-to-switch)
- [Documentation: Weekly usage limits](https://docs.x.ai/x-subscription/usage-limits)
- [Documentation: Extra usage and top-ups](https://docs.x.ai/x-subscription/extra-usage)
- [Documentation: X benefits](https://docs.x.ai/x-subscription/x-premium)
- [Documentation: Combining accounts](https://docs.x.ai/x-subscription/unify-accounts)
- [Documentation: Invoices and refunds](https://docs.x.ai/x-subscription/invoices-and-refunds)
- [Documentation: Cancellation](https://docs.x.ai/x-subscription/cancel)
- [Cursor account unification](https://cursor.com/unify)
- [Grok account unification](https://accounts.x.ai/unify)

- [Reddit r/GrokBot: Bundle pricing and the shared pool](https://www.reddit.com/r/GrokBot/comments/1x4n5bu/the_x_subscription_what_grok_cursor_and_x_users/)
- [Reddit r/grok: Confusion over renamed plans](https://www.reddit.com/r/grok/comments/1x52age/hi_i_just_noticed_that_the_plan_names_have_changed/)
- [Reddit r/cursor: Questions about Auto and billing](https://www.reddit.com/r/cursor/comments/1x5dp6w/please_explain_what_is_going_on_with_cursor/)
- [Cursor community forum: Subscription launch discussion](https://forum.cursor.com/t/introducing-the-x-subscription/174450)
- [Reddit r/GrokAiDiscussion: Heavy versus Ultra video capacity](https://www.reddit.com/r/GrokAiDiscussion/comments/1x55chn/grok_ultra_sub/)

- [Grok 4.7 Fast / API pricing](https://docs.x.ai/developers/pricing)
