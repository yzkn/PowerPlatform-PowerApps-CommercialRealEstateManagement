# PowerPlatform-PowerApps-CommercialRealEstateManagement

Power Apps モデル駆動型アプリで実装した商業用物件管理アプリ

建物、区画、テナント、賃貸契約、修理の依頼、業者を管理します。満了が近い契約、空室、未対応の依頼を、ダッシュボードで確認できます。

![物件の状況のダッシュボード](Images/v1.1/Dashboard.jpg)

---

## 構成

| ファイル、フォルダー | 内容 |
| --- | --- |
| [Solutions/Iwakubo_1_1_0_0.zip](Solutions/Iwakubo_1_1_0_0.zip) | ソリューション (アンマネージド)。最新版 |
| [Solutions/src](Solutions/src) | 最新版のソリューションを展開したソース |
| [Solutions/Iwakubo_1_0_0_0.zip](Solutions/Iwakubo_1_0_0_0.zip) | 以前のバージョン |
| [Images](Images) | 画面の画像。`v1.1` フォルダーが最新版、それ以外は 1.0.0.0 |

最新版には、次の部品が含まれます。クラウドフローはありません。

| 種類 | 名前 | 内容 |
| --- | --- | --- |
| モデル駆動型アプリ | Iwakubo | 物件の状況の確認、各テーブルの登録と一覧 |
| ダッシュボード | 物件の状況 | 90 日以内に満了する契約、空室、未対応の依頼の一覧と、業者別の未対応の依頼の件数 |
| テーブル | Building (`ya_building`) | 建物 |
| テーブル | Unit (`ya_unit`) | 建物の中の区画 |
| テーブル | Tenant (`ya_tenant`) | 入居するテナント |
| テーブル | Lease (`ya_lease`) | テナントと区画の賃貸契約 |
| テーブル | ServiceRequest (`ya_servicerequest`) | 区画の修理などの依頼 |
| テーブル | Vendor (`ya_vendor`) | 依頼に対応する業者 |
| 選択肢 | Priority (`ya_priority`)、Industry (`ya_industry`)、Speciality (`ya_speciality`) | 依頼の優先度、テナントの業種、業者の専門分野 |

## 必要なもの

- Dataverse を利用できる Power Platform の環境
- Power Apps Premium など、モデル駆動型アプリを実行できるライセンス

接続と環境変数の設定は不要です。

## 導入

> [!IMPORTANT]
> 環境に同じ名前のテーブルまたは選択肢がある場合は、インポートすると定義が上書きされます。特に選択肢 `ya_priority` は、ほかのソリューションでも使われている可能性があります。インポートの前に確認してください。

1. [Solutions/Iwakubo_1_1_0_0.zip](Solutions/Iwakubo_1_1_0_0.zip) をインポートします。1.0.0.0 を導入済みの環境でも、手順は同じです。
2. すべてのカスタマイズを公開します。
3. 利用者にアプリを共有し、6つのテーブルの権限を含むセキュリティロールを割り当てます。セキュリティロールは、ソリューションに含まれません。

## 使い方

### 物件と契約の登録

1. [Buildings] で建物を、[Units] で区画を登録します。
2. [Tenants] でテナントを登録します。
3. [Leases] で [新規] を選択し、Tenant、Unit、StartDate、EndDate、MonthlyRent (月額の賃料)、Deposit (敷金) を入力します。
4. 契約の状況に応じて、LeaseStatus を変更します。

| LeaseStatus | 意味 |
| --- | --- |
| Negotiating | 交渉中 |
| Active | 契約中 (既定) |
| NoticeGiven | 解約の予告あり |
| Ended | 終了 |

契約を更新する場合や、別のテナントが入居する場合は、新しい契約を登録します。以前の契約を残しておくと、Unit と Tenant のフォームの [契約の履歴] で、入居の履歴を確認できます。

### 依頼の登録

1. [ServiceRequests] で [新規] を選択し、Issue (依頼の件名)、Unit、Priority、Details を入力します。
2. 対応を依頼する業者を Vendor に、期限を DueDate に設定します。1つの業者に、複数の依頼を設定できます。
3. 対応が完了したら、Fixed を「はい」にし、CompletedOn に完了日を入力します。

Vendor と Unit のフォームの [依頼の履歴] で、業者や区画ごとの依頼を確認できます。

![Vendor のフォーム](Images/v1.1/Vendor.jpg)

### ビュー

| テーブル | ビュー | 表示する行 |
| --- | --- | --- |
| Lease | 90 日以内に満了するLeases | EndDate が今日から 90 日後までの契約。Negotiating と Ended は除く |
| Lease | 契約の履歴 | すべてのアクティブな行。StartDate の新しい順 |
| Unit | 空室のUnits | 有効な契約がない区画 |
| ServiceRequest | 未対応のServiceRequests | Fixed が「はい」ではない依頼。DueDate の早い順で、DueDate が空の依頼が先頭 |
| ServiceRequest | 依頼の履歴 | すべてのアクティブな行。作成日の新しい順 |

「空室のUnits」では、次の条件をすべて満たす契約を、有効な契約として扱います。

- LeaseStatus が Active、NoticeGiven、または空である
- StartDate が今日以前、または空である
- EndDate が今日以降、または空である

入居前の契約だけがある区画は、空室として表示されます。

## 1.0.0.0 からの変更点

- Lease に Unit、LeaseStatus、MonthlyRent、Deposit の列を追加しました。
- ServiceRequest に Vendor、DueDate、CompletedOn の列を追加しました。
- 5つのビュー、業者別の依頼の件数のグラフ、ダッシュボードを追加しました。
- Unit、Tenant、Vendor のフォームに、契約または依頼の履歴を追加しました。
- 選択肢 `ya_priority` をソリューションに追加しました。1.0.0.0 には、この選択肢が含まれていませんでした。

既存の列は残しています。Tenant の Unit と、Vendor の ServiceRequest は、フォームで「(以前の列)」と表示されます。

### 1.0.0.0 のデータの移行

追加した列は、1.0.0.0 で登録した行では空です。Unit が空の契約は区画に関連付けられないため、入居中の区画も空室として表示されます。次の手順で入力してください。

1. Tenant の [Unit (以前の列)] を確認し、そのテナントの契約の Unit に同じ区画を設定します。
2. Vendor の [ServiceRequest (以前の列)] を確認し、その依頼の Vendor に業者を設定します。

---

Copyright (c) 2022 YA-androidapp(https://github.com/YA-androidapp) All rights reserved.
