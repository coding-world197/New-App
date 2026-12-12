# ChatRewind

Simple app: ek input field, naam likho, Enter dabao, naam display ho jata hai.

## Signed release APK (Amazon Appstore ke liye)

### Step 1: Keystore banayein (sirf aik baar)
1. Repo ko GitHub par push karein.
2. Actions tab -> "Create keystore (run only ONCE)" -> Run workflow.
3. Run khatam hone par Artifacts se `chatrewind-keystore` download karein.
4. Is zip ki 3 files hain: chatrewind.keystore, keystore-base64.txt, secrets-info.txt.
   **chatrewind.keystore aur secrets-info.txt ka backup safe jagah rakhein. Ye khoyi to app update nahi ho sakegi.**

### Step 2: GitHub Secrets add karein
Repo -> Settings -> Secrets and variables -> Actions -> New repository secret. 4 secrets:
- KEYSTORE_BASE64 : keystore-base64.txt ka poora content
- KEY_ALIAS : chatrewind
- KEYSTORE_PASSWORD : secrets-info.txt mein likha password
- KEY_PASSWORD : wahi password

### Step 3: APK banayein
Actions -> "Build ChatRewind signed release APK" -> Run workflow.
Artifacts se `ChatRewind-signed-apk` download karein, andar ChatRewind-release.apk hai.
Ye Amazon Appstore par upload karein.

Repo private rakhein, aur keystore workflow dobara na chalayein (naya keystore = naya certificate).
