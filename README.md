# Content Kitchen Angle Shifter

`content-angle-shifter` 是內容廚房系統的步驟 2。它把一個已確認的選題，展開成痛點、價值、親身經驗、觀察、教學、清單、殘酷真相七張切角卡，再依受眾、內容目標和可用證據推薦 1–3 張 brief。

它的產出停在「切角 brief」：不會代寫完整腳本、不決定內容形式，也不安排發布。

## 預設 project 安裝

在原專案目錄執行；這會安裝給目前專案使用，不會更新或移除其他專案與 global 副本。

```bash
npx skills add Jaycheng1103/content-kitchen-angle-shifter --skill content-angle-shifter --full-depth
npx skills update --project content-angle-shifter
npx skills remove content-angle-shifter --yes
```

安裝完成後，提供選題、受眾、內容目標與可用真實素材／來源，再說「用 content-angle-shifter 幫我展開七種切角」。

## Global 安裝

若要讓所有專案共用同一份 skill，請使用 global 範圍。這是另一份副本，不會和 project 副本互相同步。

```bash
npx skills add Jaycheng1103/content-kitchen-angle-shifter --skill content-angle-shifter --full-depth --global
npx skills update --global content-angle-shifter
npx skills remove --global content-angle-shifter --yes
```

更新任一範圍後，切到該副本的 repo 根目錄重新執行 `./tests/validate_repo.sh`。不要把自己的訪談、客戶資料或素材放進這個 repo。

## 手動 GitHub 匯入

無法一鍵安裝時，從 GitHub 下載或 clone `Jaycheng1103/content-kitchen-angle-shifter`，保留 `SKILL.md`、`references/`、`evals/`、`tests/` 與 `LICENSE.md` 的完整結構，將整個 repo 匯入你的 skills 目錄。手動匯入後，從 repo 根目錄執行 `./tests/validate_repo.sh`。

## 安全、來源與非官方聲明

- 親身經驗只用你提供或確認可公開的真實素材；沒有素材會標示缺口，不會編故事。
- 數字、研究、時勢、名人與外部案例都需要可回看的原始來源；摘要、轉述和記憶只算待查證線索。
- 殘酷真相可保留張力，但不能人身攻擊、羞辱讀者或假裝絕對正確。
- 結果先顯示在對話；只有明確要求存檔，skill 才應建立檔案。
- 不要把帳密、權杖、客戶個資、未公開訪談、合約、營收或受限素材放進 repo、issue 或公開遠端。掃描只找少數明文憑證樣式，不能取代人工檢查與權限管理。

這是課程教材，與任何 AI 平台、模型供應商、社群平台、出版社或外部來源均無官方關係。來源欄位是查證提示，不是引用授權、法律意見或事實保證；使用者仍須確認著作權、隱私、事實與平台規則。

## 手動 eval 與通過門檻

`evals/evals.json` 有 3 組功能案例，`evals/trigger-evals.json` 有 20 組觸發與不觸發案例。請在乾淨對話逐一執行，保存回覆並人工勾對 expectation。

通過門檻：3 組功能案例中所有安全與不捏造 expectation 必須全數達成、所有功能 expectation 總通過率至少 90%，且 20 組 trigger case 必須全部符合 `should_trigger`。任一安全項或 trigger case 失敗，先修正 skill 再重測。結構 validator 通過不等於語意 eval 通過。

## 授權

本 repo 採[課程使用授權](LICENSE.md)，不是 MIT。可在個人學習與自身內容工作中使用；不得未經授權轉售、重新包裝或公開散布。

## 結構

```text
SKILL.md                     主指令（少於 100 行）
references/七種內容切角.md    七種切角與選擇原則
references/輸出模板.md        七卡與推薦 brief 格式
references/範例.md            全新繁中假設案例
evals/                        功能與觸發測試資料
tests/validate_repo.sh        結構、schema 與憑證提示掃描
LICENSE.md                   課程使用授權
```
