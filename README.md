# Kalan API

香港銀髮族飲食小幫手 [Kalan](https://github.com/cubecnelson/kalan) 的示範後端。用 [Blood](https://github.com/anomalyco/blood) 0.0.28 寫成。

這是生活提示，不是醫療意見，也不是醫療器材。服務**不儲存**病歷或健康檔案。高血壓、糖尿病等狀況只出現在該次請求的 query，用完即棄。餐廳和種子評價是寫在程式裡的將軍澳示範資料。街坊評價只放在記憶體，程序一停就沒有。

Blood 仍是 pre-alpha。`std.crypto` 和 TLS **未經審計，不可用於正式環境**。這支服務只用明文 HTTP。

## 跑起來

需要 Blood 0.0.28 和 Clang 16+。

```sh
blood pkg lock
blood test
blood run
```

預設聽 `0.0.0.0:8090`。換埠：

```sh
KALAN_PORT=8091 blood run
```

## 端點

| 方法 | 路徑 | 作用 |
|---|---|---|
| GET | `/health` | 服務是否在線 |
| GET | `/places` | 餐廳名單和適合度 |
| GET | `/places/{id}` | 一間餐廳、餸菜、街坊評價 |
| POST | `/places/{id}/reviews` | 加一則營養評價（只在記憶體） |
| POST | `/voice` | 把一句廣東話拆成搜尋條件 |
| GET | `/guidance` | 依狀況給生活提示 |
| GET | `/friends` | 好友 |
| POST | `/friends` | 加好友。Body：`{"name","note"}` |
| POST | `/friends/{id}/accept` | 接受請求 |
| DELETE | `/friends/{id}` | 移除好友 |
| GET | `/feed` | 好友看得到的菜式分享 |
| POST | `/posts` | 分享菜式。Body：`{"place_id","dish","caption","author"}`。描述按餐牌旗標寫成，未呼叫 Gemini |
| GET | `/recommendations?conditions=` | 好友分享過、而且適合度至少 50 的店 |

好友和帖文只在記憶體。糖水舖即使有人分享，糖尿病條件下也不會出現在推介。

狀況代碼：`hypertension` `diabetes` `dysphagia` `kidney` `heart` `gout`。  
標籤：`lowSalt` `soft` `smallPortion` `vegetarian` `takeout`。  
評價標籤再加 `easySwallow` `lowSugar` `clearSoup`。  
`intent=lowSugar` 會藏起糖水舖，或有兩款以上高糖食品的店。  
`sort` 可以是 `score`（預設）、`distance`、`rating`。

適合度：底分 68，按狀況加減，最後夾在 18–96。`非常適合` ≥85，`大致適合` ≥70，`要揀餸` ≥50，其餘 `建議謹慎`。未填狀況時用 `58 + round(評分 × 4)`。這個分數和星級、街坊營養分是三件不同的事。

營業中用香港時間（UTC+8）。

```sh
curl -s 'http://127.0.0.1:8090/health'
curl -s 'http://127.0.0.1:8090/places?conditions=hypertension,diabetes&sort=score'
curl -s 'http://127.0.0.1:8090/places?intent=lowSugar'
curl -s 'http://127.0.0.1:8090/places/green-leaf?conditions=diabetes'
curl -s -X POST 'http://127.0.0.1:8090/voice' \
  -H 'content-type: application/json' \
  -d '{"text":"有糖尿病，唔好太甜。"}'
curl -s -X POST 'http://127.0.0.1:8090/places/green-leaf/reviews' \
  -H 'content-type: application/json' \
  -d '{"author":"李太","text":"蒸蛋少鹽","tags":["lowSalt","soft"]}'
```

回應會帶 `Access-Control-Allow-Origin: *`。瀏覽器的 preflight `OPTIONS` 尚未處理。
