# Push this personal Mimi build + keep official updates

## Important
The in-app update checker still points to the **original author’s repo**:
https://github.com/tamtom/phonedive

So when your friend publishes a new version there, this app will still detect and download it.

Your repo (Sanket3yoprogrammer/mimi) is only for sharing your modified version.

## 1. Restore large assets (needed for a working APK)

From your original zip:

```bash
unzip -o mimi-updated.zip \
  'phonedive-main/android/app/src/main/assets/vad/*' \
  'phonedive-main/android/app/src/main/assets/wakeword/*' \
  'phonedive-main/docs/assets/*' \
  -d /tmp/restore

cp -a /tmp/restore/phonedive-main/android/app/src/main/assets/vad \
      /tmp/restore/phonedive-main/android/app/src/main/assets/wakeword \
      mimi-final/android/app/src/main/assets/

cp -a /tmp/restore/phonedive-main/docs/assets mimi-final/docs/ 2>/dev/null || true
```

## 2. Create the repo on GitHub
Name: **mimi** under user **Sanket3yoprogrammer** (public).

## 3. Push from Termux

```bash
unzip mimi-ready.zip
cd mimi-final
# (restore assets first)

git init
git add .
git commit -m "Personal Mimi build (updater still points to upstream tamtom/phonedive)"

git branch -M main
git remote add origin https://github.com/Sanket3yoprogrammer/mimi.git
git push -u origin main
```

(Use a Personal Access Token with `repo` scope when asked for password.)

## 4. Publishing your own APK (optional)
If you want to share *your* modified APK:

```bash
cd android
./gradlew assembleRelease
# rename the output to Mimi.apk
# then create a Release on GitHub and attach Mimi.apk
```

Or push a tag `v1.0.11` and let the GitHub Action try to build it.

## Summary of update behaviour
- Check for updates → looks at **tamtom/phonedive** (your friend’s official releases)
- Official APK name stays **PhoneDive.apk**
- Your personal repo can still host your own builds as **Mimi.apk** if you want
