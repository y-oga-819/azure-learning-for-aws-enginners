# 要検証マーカー 棚卸し(第1冊【共通基礎編】)

`<!-- 要検証 -->` マーカーの残存を棚卸ししたものです。CLAUDE.md のルールにより、**マーカーが残ったままの章はマージ・発行しません**。本表を潰しきることが発行前の必達条件です。

- 集計時点の残存総数: **42 件**(2026-12-21 時点。A 型の公式Doc確認後。棚卸し作成時は 87 件)
- `npm run check:todo` で残数を再集計できます。

## 種別の内訳

| 種別 | 件数 | 埋め方 | 誰が |
|---|---:|---|---|
| **A. 公式Doc確認型** | 1 | Microsoft 公式ドキュメントで事実(料金・SKU・上限・名称・API 版・GA 状況)を確認して本文を確定 | 机上で完結 |
| **B. handson-logs 実機検証型** | 36 | `handson-logs/chXX/` に実機ログを取得し、コマンド引数名・出力・エラー文言・所要時間を実値へ差し替え | Azure 環境で実行 |
| **C. 発行時確定型** | 5 | 発行日・頒布イベント・最終スクショなど、出版直前に確定 | 発行直前 |

| ファイル | A | B | C | 計 |
|---|---:|---:|---:|---:|
| ch00-preface | 0 | 0 | 1 | 1 |
| ch01 | 1 | 1 | 0 | 2 |
| ch02 | 0 | 2 | 0 | 2 |
| ch03 | 0 | 4 | 0 | 4 |
| ch04 | 0 | 6 | 0 | 6 |
| ch05 | 0 | 6 | 0 | 6 |
| ch06 | 0 | 8 | 0 | 8 |
| ch07 | 0 | 7 | 2 | 9 |
| appendix-b | 0 | 0 | 0 | 0 |
| appendix-c | 0 | 0 | 0 | 0 |
| appendix-d | 0 | 2 | 0 | 2 |
| colophon | 0 | 0 | 2 | 2 |
| **計** | **1** | **36** | **5** | **42** |

---

## A. 公式Doc確認型(46 件 → 残 1 件)— テーマ別

2026-12-21 に Microsoft 公式ドキュメント(learn.microsoft.com / azure.microsoft.com ほか Microsoft のドメイン)で確認しました。棚卸し作成後の通し校正(6df13c0)でマーカーだけ先に外れていた 5 件(ch04:439・ch06:239・appendix-d:39〜41)も本文の記述を確認し、棚卸し後に追加された ch01:168 を A-7 に加えています。行番号は棚卸し作成時点のものです。

机上で公式ドキュメントを確認すれば潰せます。近いテーマでまとめて調べると効率的です。

### A-1. ライセンス要件(Entra ID P1/P2)
- [x] ch02:33 — 動的グループに必要なライセンス(P1)の要否 → 確認済み(出典: https://learn.microsoft.com/en-us/entra/identity/users/groups-dynamic-membership )
- [x] ch02:75 — PIM に必要なライセンス(P2)の要否 → 確認済み(出典: https://learn.microsoft.com/en-us/entra/id-governance/licensing-fundamentals )
- [x] ch02:231 — 動的グループ(P1)・PIM(P2)のライセンス要件と無料枠での制限 → 確認済み(出典: https://learn.microsoft.com/en-us/entra/identity/users/groups-dynamic-membership 、 https://learn.microsoft.com/en-us/entra/id-governance/licensing-fundamentals )

### A-2. 課金体系
- [x] ch04:439 — Azure Bastion / 仮想マシン / パブリック IP の課金体系(時間課金の有無) → 確認済み(出典: https://azure.microsoft.com/en-us/pricing/details/azure-bastion/ 、 https://learn.microsoft.com/en-us/azure/virtual-machines/states-billing 、 https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-cost-optimization )※マーカーは通し校正(6df13c0)で除去済み。本文の記述を公式Docで確認。Bastion は Basic 以上が時間課金(Developer SKU は無料)、パブリック IP は時間課金
- [x] ch05:195 — Log Analytics の課金体系(取り込み従量・保持期間・無料枠の有無) → 確認済み(出典: https://learn.microsoft.com/en-us/azure/azure-monitor/logs/cost-logs )取り込み量と保持期間で課金(31 日分の保持は取り込み料金に含む)。補足:AzureActivity テーブルは取り込み無料・90 日保持無料
- [x] ch06:239 — VNet / サブネット / NSG の課金有無 → 確認済み(出典: https://azure.microsoft.com/en-us/pricing/details/virtual-network/ 、 https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-cost-optimization )※マーカーは 6df13c0 で除去済み。VNet は無料と明記。NSG は料金ページに課金項目なし
- [x] appendix-d:18 — 初回クレジットの金額と期間 → 本文修正(出典: https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/avoid-charges-free-account ):期間終了で自動的に従量課金へ切り替わるのではなく、サブスクリプションが無効化される(継続にはアップグレードが必要)と修正
- [x] appendix-d:19 — 12 か月無料の対象サービスと上限 → 本文修正(出典: https://azure.microsoft.com/en-us/free/free-account-faq/ ):対象外サービスはクレジット期間中はクレジットから差し引かれる旨を補足
- [x] appendix-d:20 — 「常に無料」の対象サービスと上限 → 確認済み(出典: https://azure.microsoft.com/en-us/free/free-account-faq/ )
- [x] appendix-d:39 — VNet / サブネット / NSG の課金有無 → 確認済み(出典: https://azure.microsoft.com/en-us/pricing/details/virtual-network/ )※マーカーは 6df13c0 で除去済み。本文(図D-2)の記述を確認
- [x] appendix-d:40 — Log Analytics の課金(取り込み量・保持期間) → 確認済み(出典: https://learn.microsoft.com/en-us/azure/azure-monitor/logs/cost-logs )※マーカーは 6df13c0 で除去済み
- [x] appendix-d:41 — Bastion / 仮想マシン / パブリック IP の各課金体系 → 確認済み(出典: https://azure.microsoft.com/en-us/pricing/details/azure-bastion/ 、 https://learn.microsoft.com/en-us/azure/virtual-machines/states-billing )※マーカーは 6df13c0 で除去済み

### A-3. 保持期間・遅延の既定値
- [x] ch05:40 — アクティビティログの既定保持期間 → 本文修正(出典: https://learn.microsoft.com/en-us/azure/azure-monitor/platform/activity-log ):「既定の保持は短期間」を「既定の保持は 90 日間に限られ」に具体化
- [x] ch05:246 — ワークスペースの既定保持期間と無料枠に収まる保持日数 → 確認済み(出典: https://learn.microsoft.com/en-us/azure/azure-monitor/logs/data-retention-configure )既定 30 日、31 日分は取り込み料金に含まれる(AzureActivity は 90 日無料)。本文は日数を断定していないためマーカーのみ除去
- [x] ch05:300 — アクティビティログが診断設定経由でワークスペースに現れるまでの遅延 → 本文修正(出典: https://learn.microsoft.com/en-us/azure/azure-monitor/platform/activity-log ):「数分の遅延」を公式の目安(通常 3〜20 分)に合わせ「通常は数分から 20 分ほど」に修正

### A-4. サービス・ポリシー・フレームワークの正式名称
- [x] ch01:244 — CAF の命名パターンとリソース種別略語の最新版 → 確認済み(出典: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming 、 https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-abbreviations )rg/vnet ほか本書の略語は公式表と一致
- [x] ch02:138 — Entra Connect の認証方式(PHS/PTA/フェデレーション)の最新名称 → 確認済み(出典: https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/choose-ad-authn )パスワード ハッシュ同期/パススルー認証/フェデレーションの 3 方式。同期ツールは Entra Connect Sync または Cloud Sync
- [x] ch02:224 — PIM の Eligible/Active の用語と有効化フローの最新仕様 → 確認済み(出典: https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-activate-role )Eligible/Active・有効化(MFA・理由・任意の承認・期限で自動解除)とも本文どおり
- [x] ch03:108 — Azure Landing Zone Accelerator の正式名称と提供形態 → 本文修正(出典: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/implementation-options ):名称を現行の「Azure Landing Zones IaC Accelerator」に修正(Bicep/Terraform・AVM ベース。別にポータル版 accelerator あり)。整合のため ch07 の同名表記 3 か所も同様に修正
- [x] ch03:236 — 必須タグの組み込みポリシー定義の正式な表示名と定義 ID → 確認済み(出典: https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-policies )表示名「Require a tag on resources」(ID 871b6d14-10aa-478d-b590-94f262ecfa99)。注意:効果は deny 固定で、B 型 ch03:255/288 の「監査で割り当てる」手順に影響する可能性あり
- [x] ch05:119 — 診断設定の DeployIfNotExists ポリシーが要求するロールの正確な名称 → 確認済み(出典: https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/diagnostic-settings-policy )本文はロール名を断定していない。公式は「監視共同作成者(Monitoring Contributor)または Log Analytics 共同作成者(Log Analytics Contributor)」などを例示
- [x] ch05:294 — 診断設定を強制する組み込みポリシー/イニシアティブの正式名称 → 確認済み(出典: https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/diagnostic-settings-policy-built-in )カテゴリ グループ(allLogs/audit)ごとの組み込みイニシアティブ、既定効果 DeployIfNotExists、既存リソースは修復タスクが必要。本文は名称を断定していない
- [x] ch07:40 — CAF の方法論(methodology)の段階名と最新の構成 → 本文修正(出典: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/overview ):CAF が再編され「導入」段階が無くなり、基礎(戦略/計画/準備/統制/セキュリティ/管理)+導入シナリオ(移行・AI など)の構成になったため段階名を修正
- [x] ch07:56 — CAF ランディングゾーンの設計領域(design areas)の正式名称・個数・分類 → 本文修正(出典: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-areas ):設計領域は 8 つ。図7-2 の 1 行目を正式名称に合わせ「Azure の課金と Entra テナント/リソースの編成」に修正
- [x] ch07:81 — Azure ランディングゾーン アクセラレータ(ALZ)/サブスクリプション ベンディングの正式名称・提供形態 → 本文修正(出典: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/implementation-options 、 https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/subscription-vending ):ALZ を「Azure Landing Zones IaC Accelerator」に修正。サブスクリプション ベンディングは名称・提供形態(Bicep/Terraform モジュール)とも本文どおり
- [x] ch07:178 — Well-Architected Framework の 5 本柱の正式名称と定義 → 確認済み(出典: https://learn.microsoft.com/en-us/azure/well-architected/pillars )5 本柱
- [x] ch07:190 — Well-Architected Framework の各柱の名称の最新表記 → 確認済み(出典: https://learn.microsoft.com/en-us/azure/well-architected/pillars )Reliability/Security/Cost Optimization/Operational Excellence/Performance Efficiency
- [x] appendix-c:30 — CAF のリージョン略号の推奨 → 本文修正(出典: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming ):CAF はリージョン略号を規定していないため、jpe/jpw は本書で決めた値である旨を備考に追記
- [x] appendix-c:54 — CAF のリソース種別略語の最新版(Azure resource abbreviations) → 本文修正(出典: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-abbreviations ):mg/rg/vnet/snet/nsg/pip/log/vm は公式と一致。budget と grp は公式表に無いため本書独自の略語である旨を追記

### A-5. 上限値・仕様
- [x] ch01:49 — 管理グループの階層深さ・サブスクリプション数の上限 → 確認済み(出典: https://learn.microsoft.com/en-us/azure/governance/management-groups/overview 、 https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/resource-org-management-groups )上限はルートとサブスクリプションを除き 6 階層、推奨は 3〜4 階層まで(本文どおり)。管理グループあたりのサブスクリプション数の上限は公式に記載なし
- [x] ch01:81 — 東日本リージョンの可用性ゾーン数 → 確認済み(出典: https://learn.microsoft.com/en-us/azure/reliability/regions-list )東日本は 3 ゾーン
- [x] ch01:223 — 個人向けアカウントで作成可能なサブスクリプション種別・数の制限 → 確認済み(出典: https://learn.microsoft.com/en-us/azure/cost-management-billing/troubleshoot-subscription/create-subscriptions-deploy-resources )MOSP の新規課金アカウントは最大 5 つ、追加作成は利用履歴に基づき個別判断
- [x] ch04:156 — AzureBastionSubnet の名称固定と最小サイズ(/26)の要件 → 本文修正(出典: https://learn.microsoft.com/en-us/azure/bastion/configuration-settings ):名称固定に加え「/26 以上」の要件を本文に追記(図4 の /26 と整合。Developer SKU はこのサブネット不要)
- [x] ch04:231 — サブネットで予約される IP アドレス数(先頭・末尾)の正確な仕様 → 本文修正(出典: https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-faq ):「先頭・末尾のいくつか」を「先頭 4 つと末尾 1 つ、計 5 つ」に具体化
- [x] ch04:256 — AzureBastionSubnet の NSG に必要な受信・送信ルールの一覧 → 本文修正(出典: https://learn.microsoft.com/en-us/azure/bastion/bastion-nsg ):公式は受信 4・送信 4 のルールを規定。不足時の影響を「Bastion が動きません」から公式の記述(VM へ接続できない/プラットフォーム更新を受け取れない)に修正
- [x] appendix-b:40 — 各リージョンのゾーン提供状況(全リージョン 3 ゾーンとは限らない) → 確認済み(出典: https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview )ゾーンの無いリージョンがあり、ゾーン数も 3 とは限らない(East US 2 は 4)

### A-6. 手順・挙動(公式手順の確認)
- [ ] ch01:128 — Azure サインアップ時の既定ディレクトリ自動作成とグローバル管理者付与 → 未確定:公式Docで確認できたのは「テナントを作成したユーザーはグローバル管理者になる」「サブスクリプションの申込者は所有者(Owner)ロールになる」まで(https://learn.microsoft.com/en-us/entra/fundamentals/faq 、 https://learn.microsoft.com/en-us/entra/fundamentals/create-new-tenant )。個人 Microsoft アカウントでのサインアップ時に既定ディレクトリが自動作成される点を直接述べた公式Docが見つからず(Q&A の回答のみ)。実機サインアップで確認するか、本文を「テナントを作ったユーザーがグローバル管理者になる」に寄せるか要判断
- [x] ch01:141 — Microsoft アカウントを B2B ゲストとして招待する手順 → 確認済み(出典: https://learn.microsoft.com/en-us/entra/external-id/add-users-administrator 、 https://learn.microsoft.com/en-us/entra/external-id/microsoft-account )個人 Microsoft アカウントは追加設定なしで B2B ゲストとして招待・利用できる
- [x] ch01:146 — unmanaged テナントの発生条件と admin takeover の手順 → 確認済み(出典: https://learn.microsoft.com/en-us/entra/identity/users/domains-admin-takeover )未検証ドメインのメールでセルフサービス サインアップすると unmanaged ディレクトリに追加される。引き取りは内部/外部の 2 方式(DNS TXT で検証)

### A-7. 廃止・GA/プレビュー・API バージョン(陳腐化しやすい)
- [x] ch01:83 — リージョンペアの最新の位置づけ・非ペアリージョンの扱い → 本文修正(出典: https://learn.microsoft.com/en-us/azure/reliability/regions-paired ):新しいリージョンでもペアを持つ例(Taiwan North など)があるため「新しいリージョンはペアを持たず」を「新しいリージョンの多くはペアを持たず」に修正
- [x] ch01:168 — リージョンペアでの計画メンテナンスの順序保証(棚卸し後に追加されたマーカー) → 確認済み(出典: https://learn.microsoft.com/en-us/azure/reliability/regions-paired )公式は計画更新をペア間でずらすよう「努める」(保証ではない)と記載。本文の「配慮があります」は妥当
- [x] ch01:170 — リージョンペアの提供状況と新規リージョンの冗長方針の最新動向 → 確認済み(出典: https://learn.microsoft.com/en-us/azure/reliability/regions-paired 、 https://learn.microsoft.com/en-us/azure/reliability/regions-list )東日本⇔西日本は対称ペア。新しいリージョンの多くはペアを持たず可用性ゾーンを主とする
- [x] ch04:114 — 既定の送信アクセス(default outbound access)の廃止時期と推奨移行先 → 本文修正(出典: https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/default-outbound-access ):【事実が変化】一律の廃止ではなく、2026-03-31 より後の API バージョンとポータルで新規作成する VNet のサブネットが既定でプライベート(既定の送信アクセスなし)になる形に変わった。既存 VNet は変更なし。推奨の移行先は NAT Gateway(本文どおり)
- [x] ch06:73 — Microsoft.Network/virtualNetworks の最新の安定 API バージョン(@2023-09-01 の妥当性) → 確認済み(出典: https://learn.microsoft.com/en-us/azure/templates/microsoft.network/virtualnetworks )@2023-09-01 は現在も有効な安定版。ただし最新の安定版は 2026-05-01。最新版へ上げると新規サブネットが既定でプライベートになる(ch04:114 参照)ため、上げるかは著者判断。→ 2026-12-21 著者判断で 2026-05-01 に更新し、app/data サブネットに defaultOutboundAccess: false を明示
- [x] ch06:141 — デプロイスタック(deployment stacks)機能の GA/プレビュー状況と一括削除の可否 → 本文修正(出典: https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deployment-stacks 、 https://techcommunity.microsoft.com/blog/azuregovernanceandmanagementblog/arm-deployment-stacks-now-ga/4145469 ):【GA 済み】デプロイスタックは GA(2024 年)。削除時に管理下リソースもまとめて削除できる(actionOnUnmanage)旨を 1 文追記
- [x] ch06:259 — Azure CLI に Bicep が同梱される条件と最小バージョン → 本文修正(出典: https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/install ):Azure CLI 2.20.0 以降で、必要なコマンド実行時に自動導入される旨を本文に明記
- [x] ch06:390 — networkSecurityGroups / virtualNetworks の最新安定 API バージョンと securityRules のプロパティ名 → 確認済み(出典: https://learn.microsoft.com/en-us/azure/templates/microsoft.network/networksecuritygroups )@2023-09-01 は有効(最新は 2026-05-01。2026-12-21 に 2026-05-01 へ更新)。securityRules のプロパティ名(priority/direction/access/protocol/sourceAddressPrefix/destinationPortRange ほか)は本文どおり

---

## B. handson-logs 実機検証型(36 件)— 章別

`handson-logs/chXX/` に検証ログを取得しないと確定できません。**章の構築手順を実機で 1 周流してログを取る**のが最短です(1 章分まとめて潰れます)。

### ch01(1 件)
- [ ] ch01:293 — 構築手順のコマンド・出力を実機で確認

### ch02(2 件)
- [ ] ch02:239 — 構築手順のコマンド・出力を実機で確認
- [ ] ch02:337 — prod 拒否時の認可エラーメッセージ実文言

### ch03(4 件)
- [ ] ch03:223 — 構築手順のコマンド・出力
- [ ] ch03:255 — 組み込み定義のパラメータ名(tagName 等)と監査効果の指定方法
- [ ] ch03:288 — 組み込みの必須タグ定義が拒否効果を持つか、効果指定が必要か
- [ ] ch03:302 — 拒否時のエラーコード・メッセージ実文言

### ch04(6 件)
- [ ] ch04:273 — 構築手順のコマンド・出力・所要時間
- [ ] ch04:300 — `az network vnet create` の引数名(--address-prefixes / --subnet-prefixes)
- [ ] ch04:355 — `az network nsg rule create` の引数名と既定拒否ルールとの優先順位
- [ ] ch04:411 — `--public-ip-address ""` の指定と `--image` の正式エイリアス
- [ ] ch04:432 — Bastion 作成の所要時間・必要 SKU・公開 IP の SKU 要件(Standard)
- [ ] ch04:434 — Bastion 接続手順と data 側への疎通テストの具体的コマンド・結果

### ch05(6 件)
- [ ] ch05:83 — AzureActivity テーブルの列名(OperationNameValue / ActivityStatusValue / Caller 等)
- [ ] ch05:216 — 構築手順のコマンド・出力・所要時間
- [ ] ch05:244 — `az monitor log-analytics workspace create` の引数名と保持期間指定引数
- [ ] ch05:273 — `az monitor diagnostic-settings subscription create` の引数名とログカテゴリ名
- [ ] ch05:311 — AzureActivity テーブルの列名
- [ ] ch05:342 — 予算作成の正しいコマンド(`az consumption budget create` の可否・引数)/ポータル手順

### ch06(8 件)
- [ ] ch06:135 — `az deployment group what-if` の引数名と出力形式(+/-/~ の意味)
- [ ] ch06:247 — 構築手順のコマンド・出力・所要時間
- [ ] ch06:258 — `az bicep version` の出力と未導入時の `az bicep install` の要否
- [ ] ch06:282 — `az group export` / `az bicep decompile` の引数名と生成ファイル名
- [ ] ch06:389 — サブネットへ NSG をインライン定義する書き方が第4章の構成と一致するか
- [ ] ch06:416 — `az deployment group what-if` / `create` の引数・出力・所要時間、必須パラメータ(owner)の渡し方
- [ ] ch06:440 — VNet 削除時に NSG が残るか同時に消えるか、削除順序の指定要否
- [ ] ch06:481 — 再構築後のサブネット一覧・NSG 関連付けの確認コマンドと出力

### ch07(7 件)
- [ ] ch07:226 — セルフ監査コマンドの引数名・出力形式
- [ ] ch07:246 — 管理グループ/サブスクリプション/リソースグループの一覧コマンドと出力
- [ ] ch07:261 — `az role assignment list` の出力(principalType が Group か)
- [ ] ch07:281 — `az policy assignment list` のスコープ指定と出力、effect(Audit/Deny)確認方法
- [ ] ch07:306 — サブネット/ワークスペース/予算の一覧コマンドと出力(`az consumption budget list` の可否)
- [ ] ch07:323 — `az resource list` で図7-5 に無い残骸リソースを洗い出す手順
- [ ] ch07:344 — `npm run check:todo` / `check:links` / `lint` の出力(残存件数・警告)

### appendix-d(2 件)
- [ ] appendix-d:67 — handson-logs に合わせたコマンドと出力
- [ ] appendix-d:95 — handson-logs/ch05 に合わせたコマンド・パラメータの確定

---

## C. 発行時確定型(5 件)

出版・頒布の直前に確定します。

- [ ] ch00-preface:92 — 発行前に実際の到達状態のスクリーンショット/構成図を最終確認
- [ ] ch07:366 — 続巻各編の扱い(各編アウトライン確定後に整合)
- [ ] colophon:10 — 発行日を頒布直前に確定
- [ ] colophon:11 — 頒布イベント(技術書典)の開催回次を確定

---

## 推奨する潰し方(順序)

1. **A 型を先に机上でまとめて処理**(46 件)— テーマ単位(ライセンス/課金/名称/上限/API 版)で公式 Doc を横断確認すれば、章をまたいで一気に埋まります。特に A-2 課金と A-7 陳腐化系は本文の信頼性に直結。
2. **B 型は章ごとに実機ログを 1 周取得**(36 件)— `handson-logs/chXX/` を取得すれば、その章のコマンド・出力・エラー文言・所要時間がまとめて確定します。章単位でクローズ。
3. **C 型は発行直前**(5 件)— 発行日・回次・最終スクショ。
