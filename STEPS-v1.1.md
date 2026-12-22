# Calls v1.1.0 update (mobile)

## 1. Supabase edge function (naya code)
Edge Functions -> clever-responder -> Code tab -> index.ts ka poora text hata kar
livekit-token.ts ka naya text paste -> Deploy updates.
(JWT toggle OFF hi rehne do.)

## 2. Auto notes ke liye free Groq key
1. console.groq.com -> sign up (free) -> API Keys -> Create API Key -> copy.
2. Supabase -> Edge Functions -> Secrets -> add:  GROQ_API_KEY = <wo key>

## 3. GitHub
1. Repo -> calls-source.zip file kholo -> upar ... menu -> Delete file -> Commit.
   (ya Add file -> Upload files me naya calls-source.zip daalo, same naam se purana replace ho jaata hai)
2. Commit hote hi Actions me Build APK chalega (10-14 min). Artifact download -> naya app-debug.apk install.
   Purana app uninstall karne ki zaroorat nahi, upar se install ho jaata hai.

## 4. Agar build red aaye
Failed step ka screenshot/log bhejo. Android screen share wala hissa (Kotlin + LiveKit Android) naya hai;
usse hata kar bina-screen-share version turant de dunga.
