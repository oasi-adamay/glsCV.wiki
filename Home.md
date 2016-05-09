# 設計memo
## 概要
OpenGL/OpenGLSLで記述した、OpenCV　Likeなライブラリ  
cv::gpu　と同じようなインターフェース  
OpenGL　3.3 core profileを使用  

## glsMat
openGLのtextureをラップしたもの  
Matとの相互変換(upload/download)  
参照カウンタによる、textureの管理

## test方針
VCのunittestを使用  





