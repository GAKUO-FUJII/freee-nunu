# freee API リクエスト/レスポンス テンプレート集

自動仕訳スキルで使用する各APIエンドポイントの実用的なテンプレート。

---

## 1. wallet_txns（口座明細）

### GET /api/1/wallet_txns

#### リクエストパラメータ

| パラメータ | 必須 | 型 | 説明 |
|---|---|---|---|
| company_id | Yes | integer | 事業所ID |
| walletable_type | No | string | `bank_account`, `credit_card`, `wallet` |
| walletable_id | No | integer | 口座ID |
| from_date | No | string | 開始日 (YYYY-MM-DD) |
| to_date | No | string | 終了日 (YYYY-MM-DD) |
| status | No | integer | 1=未処理, 2=処理済み, 3=無視 |
| offset | No | integer | ページネーション開始位置 (default: 0) |
| limit | No | integer | 取得件数 (default: 20, max: 100) |

#### レスポンス例

```json
{
  "wallet_txns": [
    {
      "id": 12345,
      "company_id": 1234567,
      "date": "2026-03-15",
      "amount": -1980,
      "due_amount": -1980,
      "balance": 500000,
      "entry_side": "credit",
      "walletable_type": "bank_account",
      "walletable_id": 111,
      "description": "ＪＲ東日本　モバイルＳｕｉｃａ",
      "status": 1,
      "rule_matched": false
    },
    {
      "id": 12346,
      "company_id": 1234567,
      "date": "2026-03-14",
      "amount": 330000,
      "due_amount": 330000,
      "balance": 501980,
      "entry_side": "debit",
      "walletable_type": "bank_account",
      "walletable_id": 111,
      "description": "カ）サンプル　フリコミ",
      "status": 1,
      "rule_matched": false
    }
  ],
  "meta": {
    "total_count": 150
  }
}
```

#### 補足

- **status**: 1=未処理, 2=処理済み, 3=無視。自動仕訳では `status=1`（未処理）を対象にする
- **entry_side**: `"income"` or `"expense"`（入金/出金）。銀行口座の場合は `"credit"` / `"debit"` で返る場合もある
- **amount**: 出金はマイナス値、入金はプラス値
- **ページネーション**: `offset` + `limit` で制御。`meta.total_count` と比較して全件取得を判断する

---

## 2. walletables（口座一覧）

### GET /api/1/walletables

#### リクエストパラメータ

| パラメータ | 必須 | 型 | 説明 |
|---|---|---|---|
| company_id | Yes | integer | 事業所ID |
| type | No | string | `bank_account`, `credit_card`, `wallet` |
| with_balance | No | boolean | 残高情報を含めるか |

#### レスポンス例

```json
{
  "walletables": [
    {
      "id": 111,
      "name": "三菱UFJ銀行",
      "type": "bank_account",
      "bank_id": 2,
      "last_balance": 1234567
    },
    {
      "id": 222,
      "name": "楽天カード",
      "type": "credit_card",
      "bank_id": 63,
      "last_balance": -54321
    },
    {
      "id": 333,
      "name": "現金",
      "type": "wallet",
      "bank_id": null,
      "last_balance": 30000
    }
  ]
}
```

#### 補足

- 仕訳登録時の `from_walletable_type` / `from_walletable_id` に使用する
- `type` でフィルタすると特定種別の口座のみ取得可能

---

## 3. account_items（勘定科目）

### GET /api/1/account_items

#### リクエストパラメータ

| パラメータ | 必須 | 型 | 説明 |
|---|---|---|---|
| company_id | Yes | integer | 事業所ID |
| base_date | No | string | 基準日 (YYYY-MM-DD)。指定日時点で有効な勘定科目を取得 |

#### レスポンス例

```json
{
  "account_items": [
    {
      "id": 100,
      "name": "旅費交通費",
      "shortcut": "RYOHI",
      "shortcut_num": "712",
      "default_tax_code": 21,
      "categories": ["expense"],
      "available": true
    },
    {
      "id": 101,
      "name": "通信費",
      "shortcut": "TSUSHIN",
      "shortcut_num": "718",
      "default_tax_code": 21,
      "categories": ["expense"],
      "available": true
    },
    {
      "id": 102,
      "name": "消耗品費",
      "shortcut": "SHOUMOU",
      "shortcut_num": "720",
      "default_tax_code": 21,
      "categories": ["expense"],
      "available": true
    },
    {
      "id": 200,
      "name": "売上高",
      "shortcut": "URIAGE",
      "shortcut_num": "500",
      "default_tax_code": 2,
      "categories": ["income"],
      "available": true
    }
  ]
}
```

#### 補足

- `categories` で経費 (`expense`) / 収入 (`income`) を判別
- `default_tax_code` を取引登録時のデフォルト税区分として使用できる
- `available: false` の科目は使用不可

---

## 4. taxes/codes（税区分）

### GET /api/1/taxes/codes

#### リクエストパラメータ

| パラメータ | 必須 | 型 | 説明 |
|---|---|---|---|
| company_id | Yes | integer | 事業所ID |

#### レスポンス例

```json
{
  "taxes": [
    {
      "code": 21,
      "name": "課税仕入 10%",
      "name_ja": "課税仕入 10%"
    },
    {
      "code": 23,
      "name": "課税仕入 8%（軽減）",
      "name_ja": "課税仕入 8%（軽減）"
    },
    {
      "code": 2,
      "name": "課税売上 10%",
      "name_ja": "課税売上 10%"
    },
    {
      "code": 0,
      "name": "非課税",
      "name_ja": "非課税"
    }
  ]
}
```

#### よく使う税区分

| code | 名称 | 用途 |
|---|---|---|
| 21 | 課税仕入 10% | 一般的な経費（交通費、通信費、消耗品等） |
| 23 | 課税仕入 8%（軽減） | 食品・飲料等の軽減税率対象 |
| 2 | 課税売上 10% | 一般的な売上 |
| 0 | 非課税 | 非課税取引 |

---

## 5. partners（取引先）

### GET /api/1/partners

#### リクエストパラメータ

| パラメータ | 必須 | 型 | 説明 |
|---|---|---|---|
| company_id | Yes | integer | 事業所ID |
| keyword | No | string | 取引先名で検索 |
| offset | No | integer | ページネーション開始位置 |
| limit | No | integer | 取得件数 (default: 50, max: 3000) |

#### レスポンス例

```json
{
  "partners": [
    {
      "id": 301,
      "company_id": 1234567,
      "name": "株式会社サンプル",
      "code": "SAMPLE01",
      "available": true
    },
    {
      "id": 302,
      "company_id": 1234567,
      "name": "Amazon.co.jp",
      "code": "AMAZON01",
      "available": true
    }
  ]
}
```

#### 補足

- `keyword` で部分一致検索が可能
- 仕訳登録時に `partner_id` で取引先を紐付けられる

---

## 6. deals（取引登録）

### POST /api/1/deals - 経費リクエスト例

銀行口座からの出金に対応する経費取引。`payments` セクションにより口座明細との自動消込が行われる。

```json
{
  "company_id": 1234567,
  "issue_date": "2026-03-15",
  "type": "expense",
  "partner_id": 301,
  "details": [
    {
      "account_item_id": 100,
      "tax_code": 21,
      "amount": 1980,
      "description": "JR東日本 モバイルSuica"
    }
  ],
  "payments": [
    {
      "from_walletable_type": "bank_account",
      "from_walletable_id": 111,
      "date": "2026-03-15",
      "amount": 1980
    }
  ]
}
```

### POST /api/1/deals - 複数明細の経費リクエスト例

1つの取引に複数の勘定科目を含める場合。

```json
{
  "company_id": 1234567,
  "issue_date": "2026-03-15",
  "type": "expense",
  "details": [
    {
      "account_item_id": 100,
      "tax_code": 21,
      "amount": 1980,
      "description": "JR東日本 交通費"
    },
    {
      "account_item_id": 101,
      "tax_code": 21,
      "amount": 3300,
      "description": "モバイルWi-Fi 月額"
    }
  ],
  "payments": [
    {
      "from_walletable_type": "credit_card",
      "from_walletable_id": 222,
      "date": "2026-03-15",
      "amount": 5280
    }
  ]
}
```

### POST /api/1/deals - 収入リクエスト例

銀行口座への入金に対応する収入取引。

```json
{
  "company_id": 1234567,
  "issue_date": "2026-03-14",
  "type": "income",
  "partner_id": 301,
  "details": [
    {
      "account_item_id": 200,
      "tax_code": 2,
      "amount": 330000,
      "description": "3月分 業務委託報酬"
    }
  ],
  "payments": [
    {
      "to_walletable_type": "bank_account",
      "to_walletable_id": 111,
      "date": "2026-03-14",
      "amount": 330000
    }
  ]
}
```

### POST /api/1/deals - レスポンス例（成功）

```json
{
  "deal": {
    "id": 99999,
    "company_id": 1234567,
    "issue_date": "2026-03-15",
    "type": "expense",
    "status": "settled",
    "details": [
      {
        "id": 88888,
        "account_item_id": 100,
        "tax_code": 21,
        "amount": 1980,
        "description": "JR東日本 モバイルSuica"
      }
    ],
    "payments": [
      {
        "id": 77777,
        "from_walletable_type": "bank_account",
        "from_walletable_id": 111,
        "date": "2026-03-15",
        "amount": 1980
      }
    ]
  }
}
```

#### deals API 補足

- **amount は常に正の値（絶対値）** を指定する。`type` フィールド (`expense` / `income`) で支出/収入を区別する
- **payments セクション**を含めると口座明細 (wallet_txns) との自動消込が行われる
  - 経費 (`expense`): `from_walletable_type` / `from_walletable_id` を使用
  - 収入 (`income`): `to_walletable_type` / `to_walletable_id` を使用
- **payments.amount の合計** = **details.amount の合計** でなければならない
- `partner_id` は任意だが、指定すると取引先レポートで集計可能

---

## 7. エラーレスポンス例

### 401 Unauthorized（認証エラー）

トークンが無効または期限切れの場合。

```json
{
  "status_code": 401,
  "errors": [
    {
      "type": "unauthorized",
      "messages": ["アクセストークンが無効です"]
    }
  ]
}
```

**対処**: `freee_authenticate` で再認証を行う。

### 400 Bad Request（リクエスト不正）

必須パラメータ不足、または不正な値の場合。

```json
{
  "status_code": 400,
  "errors": [
    {
      "type": "validation",
      "messages": ["tax_code は不正な値です"]
    }
  ]
}
```

```json
{
  "status_code": 400,
  "errors": [
    {
      "type": "validation",
      "messages": ["issue_date は必須です"]
    }
  ]
}
```

**対処**: リクエストパラメータを確認し、必須項目の漏れや不正な値を修正する。

### 403 Forbidden（権限エラー）

対象事業所への操作権限がない場合。

```json
{
  "status_code": 403,
  "errors": [
    {
      "type": "forbidden",
      "messages": ["この操作を行う権限がありません"]
    }
  ]
}
```

**対処**: `freee_list_companies` で利用可能な事業所を確認し、`freee_set_current_company` で正しい事業所を設定する。

### 404 Not Found（リソース不在）

指定したIDのリソースが存在しない場合。

```json
{
  "status_code": 404,
  "errors": [
    {
      "type": "not_found",
      "messages": ["指定されたリソースが見つかりません"]
    }
  ]
}
```

### 429 Too Many Requests（レート制限）

APIのレート制限に達した場合。

```json
{
  "status_code": 429,
  "errors": [
    {
      "type": "rate_limit",
      "messages": ["リクエスト数の上限に達しました。しばらく待ってから再試行してください"]
    }
  ]
}
```

**対処**: freee API のレート制限は 300回/5分（個人プラン）。一定時間待ってからリトライする。

---

## 共通注意事項

1. **company_id は全リクエストで必須** — `freee_get_current_company` で取得した値を使用する
2. **amount は常に正の値** — deals 登録時、`type` (`expense` / `income`) で方向を制御する
3. **payments セクションで自動消込** — 口座明細と取引を自動紐付けする重要な仕組み
4. **ページネーション** — `wallet_txns` は `offset` + `limit`、`partners` も同様。`meta.total_count` で全件数を確認
5. **税区分の選択** — `account_items` の `default_tax_code` を基本とし、軽減税率対象の場合は `code: 23` を使用
6. **日付形式** — すべて `YYYY-MM-DD` 形式
