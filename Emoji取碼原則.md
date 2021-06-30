# Emoji取碼原則

- Emoji按分類編成兩碼或三碼
- 首碼為第一層分類，按官方類別順序編到大階`A`-`L`行
- 第二碼為第二層分類，按官方類別順序，編到大階`A`-`Z`字母順序
- 第三碼為膚色碼（現時只有在People & Body一類才會出現）
    - 沒有膚色碼則為原生膚色
    - 膚色碼從淺到深順序編到大階`A`-`G`行
        - 如emoji涉及多於一種膚色（如family類emoji），則只編首膚色碼（不排除日後增加第二膚色碼）
- 一般情況不為emoji編單碼按鍵，讓rime逐鍵提示功能在用家輸入emoji第一碼後順序列出及提示用戶第二及第三分類的按鍵，讓用家更易了解各類emoji的精準鍵碼
- 旗幟類特別機制：按旗幟本身兩碼簡稱作第二、三碼（例如🇭🇰取碼為`LHK`、🇹🇼為`LTW`）。非國家旗幟因數量甚少，全部編到單碼L

## 例子

- 😂 - AA
- 😍 - AB
- 👋 - SA
- 👋🏼 - SAS
- 🇹🇼 - LTW
- 🇭🇰 - LHK

## 分類

第一層分類（首碼）如下：

- `A`: 表情符號 Smileys & Emotion
- `S`: 人物及身體 People & Body
- `D`: 動物及自然界 Animals & Nature
- `F`: 食物及飲料 Food & Drink
- `G`: 旅行及地點 Travel & Places
- `H`: 活動 Activities
- `J`: 物件Objects
- `K`: 圖標符號 Symbols
- `L`: 旗織 Flags

第二層分類請參考[官方文檔](https://unicode.org/emoji/charts/emoji-list.html)。