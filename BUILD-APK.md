# APK banane ke steps
1. GitHub par naya repo banao, is folder ki saari files upload karo (.github folder bhi).
2. Repo -> Settings -> Secrets and variables -> Actions -> New secret:
   SUPABASE_URL aur SUPABASE_ANON_KEY (anon/publishable key, service_role kabhi nahi).
3. Actions tab -> "Build APK" -> Run workflow (ya main par push karo).
4. 5-8 minute baad run khologe to neeche Artifacts mein liquid-notes-apk milega. Download karke zip kholo, app-debug.apk phone par install karo.
