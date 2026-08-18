I made a script that downloads, installs and sets up both lunar-tear and lunar-base onto your pc.

- Place this setup-everything.ps1 file ( https://github.com/NMeliksah/lunar-base/blob/main/setup-everything.ps1 ) into a folder alongside with resource_dump_android.7z and 20240404193219.bin.e together,
- Open powershell and go to that folder.
- Then run this command below:
- powershell -ExecutionPolicy Bypass -File .\setup-everything.ps1

After everything is done, you still have to patch the game with Google Colab. Replace the patched 20240404193219.bin.e with the one in lunar-tear/assets/release and use the patched apk.

Hope that helps!