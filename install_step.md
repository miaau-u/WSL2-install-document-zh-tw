# WSL2 安裝步驟

## 1. 以系統管理員身分開啟 **Windows PowerShell**
   在 Windows 開始功能表搜尋「Powershell」
   找到 Windows PowerShell 後，滑鼠「右鍵」點擊開啟選單，選擇以系統管理員身分執行。
   以系統管理員身分開啟的 PowerShell 會有類似這樣的標題：
   ```text
   Administrator: Windows PowerShell
   ```
   
## 2. 安裝 WSL2
   在 PowerShell 中輸入安裝指令，並按下 Enter：
   ```powershell
   wsl --install
   ```
   安裝過程可能會需要一段時間。
   安裝完成後可能會要求電腦重啟。如果出現類似訊息，請重啟電腦。

## 3. Linux 帳號設定
   安裝 WSL2 時預設會一起安裝 Ubuntu。在第一次安裝 Ubuntu 時，可能會自動跳出一個黑色的 Ubuntu 視窗。
   
   如果沒有跳出黑色視窗，暫時跳過這一步，先看下面的步驟。
   如果有，你會看到：
   ```text
   Installing, this may take a few minutes...
   ```
   接著會要求你建立 Linux 使用者，例如：
   ```text
   Enter new UNIX username:
   ```
   輸入完名稱之後，它會繼續要求密碼：
   ```text
   New password:
   ```
   注意：輸入 Linux 密碼時，畫面上通常完全不會顯示 `*` 或其他字元。

   **特別注意：此密碼一定要記下來！** 使用系統指令（`sudo`）時會需要輸入密碼。輸入完按 Enter 即可。

## 4. 確認 WSL2 是否下載 Ubuntu
   在 PowerShell 中輸入這行確認（不用系統管理員身分）：
   ```powershell
   wsl -l -v
   ```

   如果出現：
   ```text
   Windows Subsystem for Linux has no installed distributions.
   ```

   代表沒有安裝 Ubuntu（或其他 Linux 系統），需要自行安裝。

## 5. 下載 Ubuntu

   開啟 PowerShell（不用系統管理員身分）之後，輸入：
   ```powershell
   wsl --install -d Ubuntu
   ```

   這會直接將 Ubuntu 安裝到你目前的 WSL 環境中。安裝完成後，請回到「Linux 帳號設定」步驟完成帳號設定。

## 6. 開啟／關閉 WSL2（Linux 環境）

   下載完 Ubuntu 並完成初始設定之後，PowerShell 會留在 Ubuntu 系統中。可以輸入這行指令退出 WSL2：
   ```bash
   exit
   ```

   如果要重新開啟 Linux 終端機：

   1. 在 Windows 開始選單中搜尋「Ubuntu」並點擊，就能開啟 Linux 終端機視窗。
   2. 也可以在 PowerShell 中輸入：
      ```powershell
      wsl ~
      ```

      這會直接進入你的預設 Linux 發行版，也就是目前的 Ubuntu。如果想明確指定 Ubuntu，就輸入：
      ```powershell
      wsl -d Ubuntu
      ```

   備註：以第 2 種方式開啟 Ubuntu 時，可能不會切換目前路徑（如果未加波浪號）。建議進入 Linux 環境後輸入這行指令，切換到 Linux 的主要資料夾：

   ```bash
   cd ~
   ```

   切換後可以輸入指令確認路徑：

   ```bash
   pwd
   ```

   正常會顯示類似以下路徑：

   ```text
   /home/<你的Linux使用者名稱>
   ```

## Microsoft 官方文件

[WSL 基本命令](https://learn.microsoft.com/zh-tw/windows/wsl/basic-commands?utm_source=chatgpt.com)
