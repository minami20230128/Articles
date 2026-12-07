# Wineの仕組み
## 調べようと思ったきっかけ
現場でMacでWindowsアプリを動かすために使っており、仕組みが気になったから。

## 仕組み
Windowsアプリは.exe、.dllといったPE形式のファイルであり、起動時にWindows APIを呼ぶ。  
しかしLinuxアプリは基本的にELF形式であり、なおかつWindows APIがない。  
そのためWineはWindows APIを再実装している。
- kernel32.dll	
  ファイル操作・メモリ管理
- user32.dll
  ウィンドウ・キーボード・マウス
- gdi32.dll	
  2Dグラフィックス描画
- ntdll.dll	
  低レベルのOS機能
- ws2_32.dll	
  ネットワーク通信
- d3d11.dll	
  Direct3D 11  
また、PE形式のファイルの機械語をELF形式と同様に解釈（PEヘッダ解析、メモリに配置、呼ばれているWindows APIを上記DLLから探す）している。
