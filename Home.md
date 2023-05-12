# Stable Diffusion 向け Inpaint マスク生成ツール

![outline](https://github.com/natukin1978/mask-creator-for-inpainting/blob/main/images/outline.png)

## 簡単に使いたい人向け

こちらのページにWindows用の実行ファイル形式で配布してあります。

https://github.com/natukin1978/mask-creator-for-inpainting/releases

zipファイルをダウンロードしたら解凍してください。

マスク画像を作りたい場合は、`main.exe`に画像ファイル(*.png, *.jpg)が入ったフォルダをドラッグアンドドロップしてください。

正常に動作したら画像ファイルのフォルダ直下に`mask_inpaint_face`というサブフォルダが作られて、
そこにマスク画像が作られます。

Stable Diffusion WebUI (Automatic1111)で使う場合は、以下のような設定になると思います。

![image](https://github.com/natukin1978/mask-creator-for-inpainting/assets/84857153/2fa2c83d-f457-4a9e-9f1d-8af17e037eae)

デフォルトの「ノイズ除去強度」は`0.75`になってますが、これだとちょっと高いので`0.5`前後に変更しましょう。

## 注意点

現状、このツールはお一人様用で一人分だけのマスク画像が作られます。
Inpaintは分断されたマスクだと上手く処理できないみたいなので、あえて1箇所に絞っています。