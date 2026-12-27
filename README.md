# browser-key-vault

ブラウザ鍵生成の試作アプリ。みんな使ってよい公開アプリです。

- WebAuthn PRF拡張でパスキーから暗号鍵を導出（HKDF-SHA256 → AES-GCM-256）
- WebCryptoの非抽出鍵（ECDH P-256、extractable: false）をIndexedDBに保存
- 偽のテスト秘密だけを扱います。実パスワードは入れないでください
- 外部通信・サーバー保存なし。全てブラウザ内で完結します

注意: パスキーは配信ドメイン（RP ID）に束縛されます。iframe内では登録が
NotAllowedErrorで塞がれるため、トップレベルで開いてください。
