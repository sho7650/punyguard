# コード分析の指摘への対応 計画

2026-10-22に`/sc:analyze`でコード全体を分析し、5件を指摘した。設計の詰め（2026-10-23）で、2件を直し、1件を受け入れて記録し、1件を構造の整理として行うと決めた。残る1件は、受け入れたことで不要になった。

- 用語: [CONTEXT.md](../CONTEXT.md)（プライベートIPアドレス、Service Workerが応答する遷移）
- 判断の記録: [docs/decisions.md](../docs/decisions.md)、[ADR-0004](../docs/adr/0004-content-script-blocks-service-worker-navigation.md)

## 指摘の扱い

| #   | 指摘                                                                | 扱い                                           |
| --- | ------------------------------------------------------------------- | ---------------------------------------------- |
| 1   | `storage.session`の容量を埋めると、リダイレクトへの対策をすり抜ける | 直さない。受け入れた理由を記録する（PR 1）     |
| 2   | 警告ページへ移す`executeScript`が、フレームの番号で相手を選んでいる | `documentIds`で選ぶ（PR 1）                    |
| 3   | タブを閉じたときの片付けが、記録の値まで全部読む                    | 作業なし。容量が埋まるときにしか問題にならない |
| 4   | 未指定アドレス`::`が、プライベートIPアドレスに入っていない          | 加える（PR 2）                                 |
| 5   | `meetsBlockReason`と`BLOCKED_PROTOCOLS`の置き場所                   | `blocking/block-reasons.ts`へ移す（PR 2）      |

## 決まったこと（2026-10-23、ユーザーと決定）

- **指摘1を受け入れる理由**: P4と同じ。PunyGuardの存在と中身を知った攻撃者は、`xn--`もユーザー情報もIPアドレスも使わない偽装に切り替えるほうが安い。容量を埋める攻撃は、利用者に攻撃者のページを開かせたままにし、iframeで容量を詰め、別にService Workerを登録させる必要がある。すり抜けた先も普通のホストで、アドレスバーにはそのホストが出る。利用者が増えて状況が変わったら見直す。
- **指摘1の記録の場所**: `docs/decisions.md`とADR-0004だけに書き、READMEには書かない。P4と同じ扱いにする。
- **プライベートIPアドレスの定義**: 「利用者の機器か、利用者のいるネットワークの中を指すIPアドレス。ループバック、プライベート網、リンクローカル、CGNAT、未指定アドレスの5種類」。CONTEXT.mdは書き換え済み（コミットはPR 2に含める）。文書用やベンチマーク用のアドレスは含めない。
- **単位**: プルリクエストは2つに分ける。PR 1は警告ページへの移し方と記録、PR 2は遮断の判定と構造。
- **検証用のworktree**: 実測の条件と数値を`docs/decisions.md`に書いたあとで、`.claude/worktrees/agent-afff7138e0afa0a51`とブランチ`worktree-agent-afff7138e0afa0a51`を消す。

## 実測の結果（指摘1、2026-10-23、headlessのChromium、拡張機能のservice workerは動作中）

- 遮断理由に当たるURLへ移るiframeは、DNRで転送される前の元のURLで、開始の記録を残した（2回中2回）。iframeを消しても、記録は残った（2回中2回）。
- パスが512KBの記録は19件まで入り、20件目の`set`が`Session storage quota bytes exceeded`で失敗した。
- 記録を段階的に小さくして31件書き、残りを48バイトにすると、Service Workerのリダイレクトは5回中0回しか警告ページへ移らなかった（陽性対照は5回中5回）。2回の実行で同じ結果だった。大きい記録だけで埋めると、約1MBの空きが残り、すり抜けは起きなかった。
- すでに別のページへ移った文書を`documentIds`で指定すると、`executeScript`は`No document with id <id> in tab with id <tabId>`で失敗した（2回中2回）。

## PR 1: 警告ページへの移し方と、受け入れた弱点の記録

ブランチ: `fix/target-committed-document`

### 受け入れ基準

- [x] `onCommitted`の`documentId`を使い、`executeScript`の対象を`{ tabId, documentIds: [documentId] }`にする。`frameIds`は指定しない（両方は指定できない。公式ドキュメント）
- [x] 確定した文書がもうないときは、`executeScript`が失敗し、今の`catch`がログに出す。利用者が別のページへ移っていても、そのページは警告ページに置き換わらない
- [x] 既存のE2E（`service-worker-redirect.spec.ts`ほか、Service Workerのリダイレクトを扱うもの）が通る
- [x] `docs/decisions.md`に、指摘1を受け入れた項目（P7）を書く。成立の条件、実測の結果、受け入れる理由、見直す条件を含める
- [x] ADR-0004の「Consequences」に、記録が溜まりうることと、容量を埋めればすり抜けることを一行足し、P7を指す
- [x] `direnv exec . pnpm run check`が通る
- [x] P7をコミットした後で、検証用のworktree（`.claude/worktrees/agent-afff7138e0afa0a51`）とブランチ（`worktree-agent-afff7138e0afa0a51`）を消す。`git worktree list`と`git branch --list 'worktree-agent-*'`に出ないことを確かめる

### 含まないもの

- 利用者が、確定の直後に同じフレームで別のページへ移る場合のE2E。その時機をテストで安定して作れないため。対象の文書がないときに`executeScript`が失敗することは、上の実測で確かめた
- 容量の上限、件数の上限、URLの縮め方（受け入れたので作らない）

## PR 2: 未指定アドレスの追加と、遮断の判定の置き場所

ブランチ: `fix/unspecified-address-is-private`

### 受け入れ基準

- [x] CONTEXT.mdの定義の変更をコミットする
- [x] `ip-address.ts`のIPv6のプライベートIPアドレスに`::`を加える。プライベートIPアドレスを除外する設定のとき、`http://[::]/`は遮断されず、`http://[::2]/`は遮断される
- [x] 遮断ルール（`block-rules.test.ts`のプライベートIPアドレスの一覧）と、URLでの判定（`block-reasons.test.ts`）のテストに、`[::]`がプライベートIPアドレスとして扱われる場合を足す。実装する前に、この2つが落ちることを確かめる
- [x] 両者の一致のテスト（`block-rules-agreement.test.ts`）には、`[::]`がすでにある（45行目）。期待値を`findBlockReasons`から作るので、実装の前後どちらでも通る。手を加えず、実装の後も通ることだけを確かめる
- [x] `ip-address.ts`のプライベートIPアドレスの説明のコメント（15行目、「Addresses with no route on the internet」）を、新しい定義に合わせる
- [x] すべてのルールを`isRegexSupported`で確かめる既存のE2Eが通る
- [x] README.mdとREADME.ja.mdの58行目を、新しい定義の言葉に直し、`::`を範囲の一覧に加える
- [x] `meetsBlockReason`（`service-worker-navigation/warning-target.ts`）と`BLOCKED_PROTOCOLS`（`blocking/password-mask.ts`）を`blocking/block-reasons.ts`へ移す。振る舞いは変えない。このコミットでは、テストの中身を変えずに通ることを確かめる
- [x] `direnv exec . pnpm run check`が通る

### 含まないもの

- ~~`http://[::]/`へ実際に遷移するE2E~~ 実装中に確かめると、Chromeは遷移を許した。そのため足した（下の「結果」）
- 文書用・ベンチマーク用のアドレスの扱いの変更（定義で含めないと決めた）

## 確かめ方

- コミットごとに`direnv exec . pnpm run check`を流す
- E2Eはheadlessで流す。流す前に、起動回数の目安を伝える
- マージとpullはしない。PRを作ったところで止める

## 結果（2026-10-23）

- PR 1: #19（`fix/target-committed-document`）。`pnpm run check`は326件が通過。E2Eは138件が通過し、3件はLinuxだけで動くテストなので飛ばした。検証用のworktreeとブランチは消した。消したworktreeには、計測用の`e2e/verify-quota.spec.ts`（未コミット）だけがあった
- PR 2: #20（`fix/unspecified-address-is-private`）。単体テストの2件は、実装の前に落ちることを確かめた。`pnpm run check`は330件が通過。E2Eは139件が通過し、3件を飛ばした
- `[::]`のE2E: 既定の設定では、Chromeは`http://[::]/`への遷移を遮断ルールまで通し、警告ページへ移した。除外する設定では、警告ページへは移らず、接続が拒否された（`ERR_CONNECTION_REFUSED`）。テストを足し、`::`を外すと落ち、戻すと通ることを確かめた
- 計画からのずれ: E2Eの件数を69件と伝えたが、パラメーター付きのテストを数えておらず、実際は141件だった。`[::]`の確かめでは、別にChromiumを3回起動した（headless）
- マージとpullはしていない
