---
locale: ja
translationKey: chatgpt-go-plus-pro-codex-api-guide
title: "ChatGPT Go・Plus・Pro徹底比較：GPT-6.3・Codex・API課金"
headline: "ChatGPT Go・Plus・Proの違いとは？Codex上限とPro月次APIクレジットまで整理"
description: "2026年12月16日確認の公式情報でChatGPT Go・Plus・Proを比較。Pro 100/200/500のUltrafast差、GPT-6.3 Astraや6.2 Solの使い分け、Codex枠とPro月次APIクレジット条件を整理します。"
summary: "通常のChat、Work・Codexのエージェント作業、OpenAI APIの3つの入口からGo・Plus・Proを比較。最新GPT-6モデル権限とPro特典のAPIクレジット条件も確認できます。"
category: AIサブスク比較
pubDate: 2026-03-31
updatedDate: 2026-12-16
author: Mark
service: General
tags:
  - ChatGPT Go
  - ChatGPT Plus
  - ChatGPT Pro
  - Codex
  - OpenAI API
  - GPT-6.3 Astra
  - AIサブスク
relatedTranslationKeys:
  - gpt-6-3-astra-gpt-6-2-sol-guide
  - google-ai-plan-guide
  - grok-plan-guide
  - codex-claude-cursor-instructions-guide
topOffer:
  title: "familyproでChatGPTプランを5.5USDから"
  subtitle: "価格を抑えて導入 · 開通が速い · 購入後サポート"
  buttonText: "familyproで申し込む"
  buttonLink: https://familypro.io/en/products/chatgpt?invite=7Dfd94eb
draft: false
---

ChatGPT Go・Plus・Proを選ぶときは、まずどの入口で使うかを切り分けるのが近道です。通常のChatでの会話、WorkやCodexを使ったコード・文書作業、自分の製品へのAPI組み込みでは、使えるモデルも上限も課金の仕組みも異なります。

本記事のプラン・モデル・API料金は **2026-12-16** 時点の確認情報です。USD表記は**参考価格**であり、実際の請求額は購入画面・地域税・請求書が基準になります。モデルや高速モードの提供状況はクライアント版や段階展開によっても前後します。

## 1. Go・Plus・Proの比較とPro 3段階の違い

[公式のWork/Codex料金ページ](https://learn.chatgpt.com/docs/pricing)に掲載されている個人向けプランは次のとおりです。右列は用途別の目安であり、固定のタスク回数を保証するものではありません。

| プラン | 月額参考価格（USD） | 選び方の目安 |
| --- | --- | --- |
| Free | $0 | 軽い用途で無料枠が足りるか試したいとき |
| Go | $8 | 予算を抑えつつFreeより多い会話枠と軽量なCodexを使いたいとき |
| Plus | $20 | Work・Codexと最新GPT-6モデルを日常業務で使う標準プラン |
| Pro 100 | $100 | 共有週間枠が大きいヘビーユーザー向け（Work/Codexの5時間上限なし）。Ultrafast非対応 |
| Pro 200 | $200 | より大きい週間枠に加え、GPT-6.2 Sol（Work/Codex）のUltrafastに対応 |
| Pro 500 | $500 | 最大の週間枠に加え、複数の上位モデルでUltrafastに対応 |

Proの3段階は単なる利用量の差だけではありません。**Pro 100にはUltrafastが含まれず**、追加クレジットを購入しても解放されません。**Pro 200**ではGPT-6.2 Sol（Work/Codex）のUltrafastが解禁され、**Pro 500**では対象モデルがさらに広がります（GPT-6.2 Sol、GPT-6.2 Astra、GPT-6 Astra、GPT-6.1 Solなど。なおGPT-6.3 AstraはUltrafastではなくFastモードが基本です）。Ultrafastはモデルによって標準の3〜8倍の速度で週間枠を消費するため、速さを優先するほど総処理量は減ります。

通常のチャット用途が中心なら、Work/Codexの対応表だけで判断せず、アカウント内のChatモデル選択画面を確認してください。

## 2. 最新主力モデル：GPT-6.3 Astra・6.2 Sol・6.1 Terra・Luna

2026年11〜12月の更新を経て、[最新のモデルドキュメント](https://learn.chatgpt.com/docs/models)は従来のGPT-6.1 Solや初期GPT-6 Astraから、次の4層構成へと移行しています。

| モデル | 向いている作業 | 使い分けの出発点 |
| --- | --- | --- |
| GPT-6.3 Astra | 高難度推論、大規模リファクタリング、研究、ネイティブ音声・動画理解、長時間自律実行 | 難度の高い課題やPersistent Modeが必要なときに選択 |
| GPT-6.2 Sol | 日常コーディング、バグ修正、文書作成、標準的なマルチステップ作業 | Plus・Proの標準主力。まずSolで試し、必要ならAstraへ |
| GPT-6.1 Terra | 画面・ダッシュボード読解、図面認識、UI/フォーム自動化 | 視覚中心のAPI処理でSolの半額に抑えたいときに有効 |
| GPT-6 Luna | 要約、抽出、分類、範囲が明確な小規模修正 | 反復作業やコスト重視の用途で最初に試すモデル |

ChatGPTのサブスクリプションでは、FreeとGoが引き続き **GPT-6 Luna** 中心である一方、Plus・Pro・Business・EnterpriseではWork/Codexで **GPT-6.3 Astra** と **GPT-6.2 Sol** を利用できます。Plus/Pro/Business向けのGPT-6.3 Astra利用枠は、前世代GPT-6.2 Astraの約 **3倍** に拡大されています。

## 3. Codexの利用範囲と共有週間枠の仕組み

コードの読解・編集・実行を担うエージェント **Codex** は、Free・Go・Plus・Proすべてに掲載されていますが、入口とモデルが異なります。Free/Goは対象クライアントでのGPT-6 Luna中心であるのに対し、Plus以上ではWeb・デスクトップ・CLI・IDE拡張からGPT-6.2 SolとGPT-6.3 Astraを使えます。

WorkとCodexは利用枠を共有します。モデル階層、コンテキスト長、推論強度（`low`〜`max`）、ツール呼び出し、さらに最大24時間の連続実行が可能なGPT-6.3 Astraの **Persistent Mode** によって消費量は大きく変わるため、1メッセージあたりの固定コストでは見積もれません。

残量とリセット時刻はアカウントのUsageページで確認できます。Plus・Proで上限に達した場合はChatGPTクレジットを追加購入できますが、このクレジットはサブスク側専用でAPI残高とは別管理です。

## 4. APIの別課金、Pro月次APIクレジットと最新単価

APIキーでアプリやスクリプトからモデルを呼び出す場合は、引き続きOpenAI APIプラットフォームの別課金となります。CodexもChatGPTアカウントでログインすればサブスク枠を消費し、APIキー認証にするとAPI請求になります。

従来と大きく変わった点として、条件を満たす **ChatGPT ProおよびBusiness契約者** は、**毎月のOpenAI APIクレジット**を受け取れるようになりました。

- **Proは月額と同額を付与**：Pro 100は毎月 `$100`、Pro 200は `$200`、Pro 500は `$500`（Businessは有料シート合算で1ワークスペース上限 `$500/月`）。**PlusとGoには付与されません。**
- **手動申請と条件**：有料契約開始から **7日以上** 経過し、ChatGPT契約と対象API組織を同じメールアドレスで所有したうえで、ChatGPTの請求設定画面から手動で紐づける必要があります。初回付与分は当期残日数に応じた日割りです。
- **失効と対象外**：未使用分は各請求サイクル終了時に失効し、繰り越せません。Responses・Agents・Realtime・Imagesなど通常のAPI呼び出しには使えますが、**APIキー経由のCodex利用は対象外**で、ChatGPT個人の利用枠を増やすこともできません。

**2026-12-16確認時点のStandard・短コンテキスト（入力272Kトークン以下）API料金**（100万トークンあたりUSD、参考価格）は次のとおりです。

| APIモデルID | 入力 | キャッシュ入力 | 30分キャッシュ書込 | 出力 |
| --- | ---: | ---: | ---: | ---: |
| `gpt-6.3-astra` | $8.00 | $0.40 | $10.00 | $40.00 |
| `gpt-6.2-sol` | $2.00 | $0.10 | $2.50 | $10.00 |
| `gpt-6.1-terra` | $1.00 | $0.05 | $1.25 | $5.00 |
| `gpt-6-luna` | $0.10 | $0.01 | $0.125 | $0.50 |

キャッシュなしの入力100万トークン＋出力20万トークンで試算すると、キャッシュ書込やツール費を除き `gpt-6.2-sol` は **$4**、`gpt-6.3-astra` は **$16** です。入力が272Kトークンを超えるとリクエスト全体に長コンテキスト倍率（入力・キャッシュ2倍、出力1.5倍）が適用されます。ほかにFastは2倍、Batchは50%オフ、Responses APIのバックグラウンド完了ウィンドウは2時間で30%オフ・8時間で40%オフです。正確な予算設計は[最新のAPI料金ページ](https://developers.openai.com/api/docs/pricing)で確認してください。

## 5. サードパーティ製アプリでPlus/Proの枠は使えるか

対応アプリかつ条件を満たすアカウントであれば可能です。[Sign in with ChatGPT](https://learn.chatgpt.com/docs/sign-in-with-chatgpt) により、対象のPlus/Proユーザーは既存のWork/Codex利用枠を対応アプリから消費する許可を与えられます。**ログイン認証とプラン枠の利用許可は別権限**であり、ChatGPTログインボタンがあるだけではサブスク枠払いとは限りません。

この連携で新しい枠が増えるわけではなく、汎用APIキーが発行されるわけでもありません。アプリ独自の利用料が別途かかる場合もあるため、自社開発の組み込みでは通常のAPIキー課金を前提に設計するのが基本です。

## 6. 実際の作業から選ぶ最終判断

軽い用途ならFreeまたはGoから試せば十分です。WorkやCodexでGPT-6.2 SolとGPT-6.3 Astraを日常的に使うなら、個人では **Plus（月額$20）** が最もバランスの良い出発点になります。Pro 100・200・500への移行は、週間上限に繰り返し当たる場合、Pro 200/500のUltrafastが必要な場合、あるいは毎月のAPI開発費でPro付与クレジットをしっかり消化できる場合に検討するのが現実的です。

第三者サービス経由で購入する際も、実際のプラン階層、アカウント形態、Codex対応、APIクレジット連携の可否を必ず確認してください。価格の安さだけで公式Proの全特典が含まれるとは限りません。

## References

- [ChatGPT Work and Codex pricing](https://learn.chatgpt.com/docs/pricing)
- [Models and availability in Work and Codex](https://learn.chatgpt.com/docs/models)
- [GPT-6.3 Astra API model](https://developers.openai.com/api/docs/models/gpt-6.3-astra)
- [GPT-6.2 Sol API model](https://developers.openai.com/api/docs/models/gpt-6.2-sol)
- [GPT-6.1 Terra API model](https://developers.openai.com/api/docs/models/gpt-6.1-terra)
- [GPT-6 Luna API model](https://developers.openai.com/api/docs/models/gpt-6-luna)
- [OpenAI API pricing](https://developers.openai.com/api/docs/pricing)
- [Sign in with ChatGPT](https://learn.chatgpt.com/docs/sign-in-with-chatgpt)
