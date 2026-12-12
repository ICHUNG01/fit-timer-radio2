# V14 原始 MP3 版

七段 sounds/*.mp3 為使用者提供原始檔案，未重新編碼。
本機：python -m http.server 8000，開啟 http://localhost:8000/ 。
先按測試提示音，再播放電台及啟動計時器。
GitHub Pages：將此資料夾全部內容上傳至倉庫根目錄，包含 sounds。
電台預設 20%；提示音預設 100%，最高 200%，依原始峰值限制放大，避免提示音單獨削波。
iOS 可能忽略 HTMLAudioElement.volume，或因系統音訊政策中斷播放，需實機測試。
