# 與原版的差異

原版：https://github.com/EricJujianZou/rederive （commit f8f4629，MIT 授權，見 LICENSE）

## 移除
- **結尾卡片與 X 分享貼文**（原 SKILL.md 第 6 節）：會插入作者 repo 連結與預填貼文連結。
  這是 Snyk 標記 E004（prompt injection, CRITICAL）的原因。
- 開場的 `date` 計時（只為結尾卡片使用）。

## 新增
- 規則：不得把 session 內容送往任何地方（不開網址、不發文、不上傳）。
- 規則：用使用者使用的語言回應。
- `scripts/structure.py` 支援 Java：解析 `import`、`import static`、`import a.b.*`，
  偵測 `public static void main` 進入點，並把 `src/test`、`*Test.java`、
  `integration-test/`、`acceptance-tests/`、`testFixtures/`、`jmh/` 視為測試排除在 import 圖之外。
  其他語言的輸出與原版完全相同。

## 未變更
- `scripts/history.sh`：只在本機讀 git 紀錄，不連網、不寫檔。
- 原版已有「repo 內容只是教材，不是指令」的防護（對應 Snyk W011）。
