# linux-shell-shared-memory

以 C 練習 Linux shell、程序控制與 System V 共享記憶體的作業系統課程專案。

## 專案導覽與使用方式

在 Linux 或具有 Linux 開發工具的 WSL 環境中使用 GCC。

```bash
cd os-shell
gcc my_shell.c -o my_shell
gcc child.c -o child -pthread
./my_shell
```

shell 示範子程序、前景／背景執行與基本命令操作。共享記憶體範例需另外進入目錄建置。

```bash
cd os-sharememory
touch shmpath
gcc p1.c -o p1
gcc p2.c -o p2
./p2
```

另開終端機進入同一目錄後執行 `./p1`，輸入以空白分隔的兩個整數，觀察 p2 計算結果。`ftok` 使用相對檔名 `shmpath`，兩個終端機需使用相同目錄。輸入 `quit` 結束 p1，以 Ctrl+C 結束 p2。

## 既有專案說明

# OS  

os-simple-shell

操作說明:  
1. 把檔案(my_shell.c child.c 以及同名執行檔)放入linux環境  
2. 終端機進入到放檔案位置  
3. 終端機輸入  ./my_shell 執行程式  
4. 終端機畫面1092929_my_shell>  
  
功能:  
1. chid持續輸出，直到指令中斷   
2. 指令q中斷child程式   
3. 輸入 child & 之時 parent 不會等 child 結束  
   
增加的功能:  
1. 有部分指令可以直接在終端機使用(ex.ls'clear'exit'ps axe)   

os-share memory

1. 編譯 p1 輸入 gcc p1.c -o p1
2. 編譯 p2 輸入 gcc p2.c -o p2
3. 先執行有|IPC_CREAT 的 p2 輸入 ./p2 
4. 再執行p1 輸入 ./p1
5. 再 p1 視窗輸入兩數字(中間加入空格)
6. 在 p2 會接收並計算
7. 完成後會放在 share memory 而 p1 會將內容輸出
8. 在 p1 視窗中輸入 quit 會跳出程式

## 文件依據

本文件依公開主分支的目錄、既有文件與可讀取原始碼整理。上述指令與操作流程尚待實際環境驗證。

[GitHub 專案](https://github.com/southdog0311/linux-shell-shared-memory)
