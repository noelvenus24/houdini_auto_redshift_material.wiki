# Houdini Auto-Create Redshift material
目前設計供夢想動畫公司內部流程使用


## Features
* 自動產生Redshift材質球並連結資料夾路徑內的貼圖


## Getting Started
1. 在 Menu / MoonShine / Auto-create Redshift Material 點選開啟工具視窗
* Asset Model :　用 "Select Asset Node" 按鈕選擇當前材質對應的asset模型
* Textures Path : 用 "Browse" 按鈕選擇材質貼圖所在路徑資料夾。選擇完後篩選到可以使用的貼圖便會呈現在 "Textures in Folder" 欄位內。預設讀取檔案名稱格式為 `$AssetName.$TextureSetPart.$Channel.$FileType` 。若檔名格式為其他情況則需勾選 "Custom Name Selection"，手動填入 `$AssetName+$TextureSetPart` 名稱於 "Asset Name and Texture Set"欄位，輸入完後按下 "Reload Textures" 按鈕更新。
* Create Shader : 產生材質球於 SOP/obj 階層，並以Asset model名稱命名。


## Example
範例一 : 貼圖檔名依據 `$AssetName.$TextureSetPart.$Channel.$FileType` 規則 (Ex: car_1_body.BaseColor.png )
1. Asset Model : car_1
2. Textures Path : D:\redshift_shader\asset\car_1\texture\RS_car_1_body
3. Create Shader

範例二 : 貼圖檔名沒有依據 `$AssetName.$TextureSetPart.$Channel.$FileType` 規則 (Ex: car_1_RS_car_body_BaseColor.png )
1. Asset Model : car_1
2. Textures Path : D:\redshift_shader\asset\car_1\texture\RS_car_1_body
3. 勾選 "Custom Name Selection"
4. 在 "Asset Name and Texture Set" 填入 car_1_RS_car_body
5. Reload Textures
6. Create Shader


## 測試環境
* Houdini 18.0.287
* Redshift 3.0.13
