# Win11-detach-onedrive-desktop
- This is shawn there! today i reset my windows on my laptop. And when i finally made it, the onedrive synchronization always redirect to my Desktop path `C:\Users\user\OneDrive\Desktop`.
- Therefore, I decided to create this repository to memorize that how i fix it.
<img width="915" height="127" alt="image" src="https://github.com/user-attachments/assets/10906f9d-4bf0-40dc-b38b-511664f2869a" />


### Step 1: To cancel the onedrive Synchronization
- you can see the onedirve sync icon is on the right side of your task bar.
<img width="328" height="55" alt="image" src="https://github.com/user-attachments/assets/c19d5996-8c84-46cc-8052-5800966d7bec" />

- click the pause syncing button to cancel the synchronization
- Right-click the onedrive sync icon. And just click the pause syncing button.
<img width="373" height="684" alt="image" src="https://github.com/user-attachments/assets/75ea4b3c-5c67-478f-b86a-6d41360b530b" />

- When you click the pause syncing button, it will show you the fuction you can choose. And click the `Quit Onedrive`.
<img width="210" height="181" alt="image" src="https://github.com/user-attachments/assets/48cd5679-571b-42bc-8450-adc3666aff13" />

- click the Quit Onedrive button again!
<img width="441" height="247" alt="image" src="https://github.com/user-attachments/assets/a686c165-f049-4bbf-a8f1-e41df33d5144" />


- You can see the icon is disapear now. it means that onedrive synchronization is paused seccessfully!
<img width="378" height="41" alt="image" src="https://github.com/user-attachments/assets/c9088565-c332-4f87-ac0a-d2502af0a7ec" />

### Step 2: To fix the quick link on explore window.
- The microsoft quick link on the left side of your explore window is based on the `desktop.ini`. So we need to figure it out to ensure everytime you click the quick link button on explore window is redirect to the right path `C:\Users\user\Desktop` not to `C:\Users\user\OneDrive\Desktop`.
- Press `win`+`r` to open the run dialog and press `enter`.
- Insert `regedit` and press the `enter` again!
  <img width="384" height="194" alt="image" src="https://github.com/user-attachments/assets/e3f02209-2cb7-4c7a-b0be-f698795096f4" />


- To go to the path of `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders`
- You can see the desktop on the right and click it twice to edit the link of it.
<img width="865" height="849" alt="image" src="https://github.com/user-attachments/assets/1dd07887-a4ca-4903-b4b7-6b4555e0249a" />

- To insert
```
%USERPROFILE%\Desktop
```
<img width="363" height="156" alt="image" src="https://github.com/user-attachments/assets/f082b9ca-d886-46b5-b0aa-6cf524b3d689" />


- To go to the path of `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders`
- You can see the desktop on the right and click it twice to edit the link of it.
<img width="827" height="743" alt="image" src="https://github.com/user-attachments/assets/a7993cda-65a6-4268-a3d1-113a912d4438" />

- To insert
```
C:\Users\[your user name]\Desktop
```
<img width="372" height="159" alt="image" src="https://github.com/user-attachments/assets/ff0831a9-af98-4d12-8b81-88e904bc584f" />

### Step 3: To refresh the explore application to apply the chage of `desktop.ini` we made.

- To search `powershell` using widnows search and click `Run as Admistrator.`
<img width="845" height="742" alt="image" src="https://github.com/user-attachments/assets/2ec28e97-1243-494d-958d-416f27933146" />
- To insert the command below:

```
$ini = "$env:USERPROFILE\Desktop\desktop.ini"
@"
[.ShellClassInfo]
LocalizedResourceName=@%SystemRoot%\system32\shell32.dll,-21769
IconResource=%SystemRoot%\system32\imageres.dll,-183
"@ | Set-Content -Path $ini -Encoding ASCII -Force
attrib +s +h $ini
attrib +r "$env:USERPROFILE\Desktop"
```

- if no error return it means that it works.
- And insert the command below to refresh the cache of explore force.

```
ie4uinit.exe -show
Stop-Process -Name explorer -Force
```

- In the end you can open your explore application on taskbar.
- Click the quick link icon of desktop on left side of your explore windows.
- You will see when you enter the the quick link icon of desktop is redirect to `C:\\Users\[your user name]\Desktop`.
- Nothing in there is normal! 
- <img width="867" height="352" alt="image" src="https://github.com/user-attachments/assets/2f80fed1-8803-47b9-89b9-39fd8cb51a12" />
