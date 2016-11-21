leo editor
for i in range(5): ............迴圈
ctrol+b            ............執行
@language md
Title: W10 Brython 繪圖範例
Date: 2016-11-14 12:00
Category: Course
Tags: Brython
Author: yen

Brython 繪圖

<!-- PELICAN_END_SUMMARY -->

繪圖流程, 導入程式庫, 啟動, 然後利用各種模組開始繪圖

<!-- 導入 Brython 標準程式庫 -->
<script type="text/javascript" 
    src="https://cdn.rawgit.com/brython-dev/brython/master/www/src/brython_dist.js">
</script>

<!-- 啟動 Brython -->
<script>
window.onload=function(){
brython(1);
}
</script>

<!-- 以下實際利用  Brython 畫一條直線 -->
<canvas id="japanflag1" width="600" height="250"></canvas>
<script type="text/python3">
from browser import document as doc
import math
# 準備繪圖畫布
canvas = doc["japanflag1"]
ctx = canvas.getContext("2d")
 
# 以下可以利用 ctx 物件進行畫圖
# 先畫一條直線
ctx.beginPath()
# 設定線的寬度為 1 個單位
ctx.lineWidth = 1
# 將畫筆移動到 (0, 0) 座標點
ctx.moveTo(100, 100)
# 然後畫直線到 (200, 200) 座標點
ctx.lineTo(150, 200)
# 設定顏色為藍色, 也可以使用 "rgb(0, 0, 255)" 字串設定顏色值
ctx.strokeStyle = "blue"
# 實際執行畫線
ctx.stroke()
ctx.closePath()

ctx.moveTo(150, 100)
# 然後畫直線到 (200, 200) 座標點
ctx.lineTo(100, 200)
# 設定顏色為藍色, 也可以使用 "rgb(0, 0, 255)" 字串設定顏色值
ctx.strokeStyle = "green"
# 實際執行畫線
ctx.stroke()
ctx.closePath()
</script>
透過程式的設定,可以在網頁上輕易地畫出叉叉,而且還可以任意更改線的顏色
在學習中也知道了,為何在畫第二條線時無法顯示出來,原來是因為</script>在
更改後已經可以正常顯示,不過也發現再從近端推回遠端時仍有困難,需要再加強