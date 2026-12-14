# 零界：生存協議｜美術素材

《零界：生存協議》（Zero Boundary）是手機橫式的多人即時生存對戰網頁遊戲。這個倉庫只放遊戲網頁用到的**美術圖檔**，透過 GitHub Pages 提供給遊戲讀取。

- 遊戲網址：<https://zero-boundary-a3fa9.web.app>
- 圖檔網址根目錄：<https://seanhhhhh.github.io/zero-boundary/>

> 遊戲程式與設計文件不在這裡；這裡只有壓縮後的圖。

## 內容總覽

共 202 張 WebP 圖，約 4.7 MB。

| 資料夾 | 內容 | 數量 | 尺寸 |
|---|---|---|---|
| `c/` | 角色頭像 `Cxx_avatar.webp` | 14 | 64 × 64 |
| `c/` | 角色半身 `Cxx_half.webp` | 14 | 320 × 320 |
| `c/` | 角色全身 `Cxx_fullbody.webp` | 14 | 400 × 600 |
| `c/` | 角色受傷、受擊半身 `Cxx_injured.webp`、`Cxx_hit.webp` | 28 | 320 × 320 |
| `i/` | 道具圖 `<物品 ID>.webp` | 74 | 128 × 128 |
| `s/` | 區域背景 `<區域 ID>.webp`（A01～A22） | 22 | 1280 × 720 |
| `s/` | 共用背景：`AS01-01` 準備區、`AS01-02` 大廳、`AS01-03` 結算、`AS02-01` 灰港底圖 | 4 | 1280 × 720 |
| `m/` | 地圖地標 `<區域 ID>.webp` | 22 | 160 × 160 |
| `n/` | 生物 `N01`～`N08` | 8 | 256 × 256 |
| `n/` | 屍體標記：`AS04-01` 玩家屍體、`AS04-02` 生物屍體 | 2 | 128 × 128 |

## 命名規則

- 角色：`C01`～`C14`，後面接 `_avatar`、`_half`、`_fullbody`、`_injured`、`_hit`。
- 區域背景與地標：檔名是區域 ID（`A01`～`A22`）。
- 生物：檔名是生物 ID（`N01`～`N08`）；屍體標記用素材編號 `AS04-01`、`AS04-02`。
- 道具：檔名就是遊戲內的物品 ID（例如 `HP01.webp`、`BLA1.webp`）。只收有正式圖的道具，其餘在遊戲中以文字呈現。

## 使用方式

圖檔網址＝根目錄＋路徑，例如：

```
https://seanhhhhh.github.io/zero-boundary/c/C01_fullbody.webp
https://seanhhhhh.github.io/zero-boundary/i/HP01.webp
```

## 版權

圖檔為《零界：生存協議》專用素材，僅供該遊戲使用；未經同意請勿轉載、修改或另作他用。
