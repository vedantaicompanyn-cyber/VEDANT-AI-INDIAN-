# JARVIS AI Assistant (Flutter)

Ek futuristic AI voice assistant app. Isme alag-alag AI agents hain, har ek ka apna Orb, rang, awaaz aur bolne ka style hai. App Gemini API se chalta hai.

## Features

- **6 AI Agents:** VEDANT (VEDA, default), JARVIS, FRIDAY, VISION, ULTRON, KAREN
- **Alag Orb style:** har agent ka apna animated Orb (petals, rings, bars, spikes, gem, scan)
- **Voice:** mic dabao, bolo, agent jawab bolkar sunayega (Hindi, English, Hinglish)
- **5 tab navigation:** Home, Chat, Mic (beech me), Tools, History
- **Chat:** Gemini se baat, har agent ka alag prompt
- **Tools:** animated cards, App Builder, Website Builder (live preview), Open Apps, Smart Memory
- **History:** App History aur Smart Memory (phone me save hota hai)
- **Smart Memory:** "yaad rakh meri car red hai" bolo, agent yaad rakhega
- **Settings:** agent chuno, awaaz ki speed/pitch, jawab ki lambai, bhasha
- **Premium:** FRIDAY, VISION, ULTRON, KAREN, builders aur vision ke liye (abhi test unlock)

## Agents

| Agent | Style |
|---|---|
| VEDANT (VEDA) | Shant, samajhdar saathi (default) |
| JARVIS | Witty, smart, "Boss" |
| FRIDAY | Friendly aur fast |
| VISION | Gehri soch, shant swar |
| ULTRON | Dramatic, sarcastic |
| KAREN | Cheerful suit assistant |

## Folder structure

```
lib/
  main.dart
  theme.dart
  app_shell.dart
  models/        agents.dart, message.dart
  services/      gemini_service.dart, voice_service.dart
  state/         assistant_state.dart, chat_state.dart
  widgets/       orb.dart, premium_sheet.dart
  screens/       home, chat, tools, builder, history, settings, open_apps
.github/workflows/build.yml
pubspec.yaml
```

## APK banane ka tarika (GitHub Actions)

PC ki zarurat nahi. GitHub khud APK banata hai.

1. Repository ki **Settings > Secrets and variables > Actions** kholo.
2. **New repository secret** dabao. Naam `GEMINI_API_KEY` rakho aur apni Gemini API key paste karo.
3. **Actions** tab me **Build APK > Run workflow** dabao.
4. 5 se 10 minute baad run ke neeche **Artifacts** me `jarvis-apk-<number>` milega.
5. Use download karo, ZIP kholo aur `app-release.apk` install karo.

## Apne PC par chalana (optional)

```
flutter create --platforms=android .
flutter pub get
flutter run --dart-define=GEMINI_API_KEY=your_key
```

Android Manifest me INTERNET aur RECORD_AUDIO permission chahiye. Workflow ye apne aap jod deta hai.

## Zaruri baatein

- **API key:** key APK ke andar rehti hai, isliye use sirf apne istemaal ke liye rakho. Play Store par dalne se pehle key ko backend ke peeche rakho.
- **Voice language:** sunne ki bhasha ek samay me ek hoti hai (default Hindi, Settings me English). Bolne ki bhasha jawab ke akshar dekhkar apne aap chunti hai.
- **Offline:** voice recognition tabhi offline chalega jab phone me Google ki offline bhasha download ho. Gemini ka jawab internet ke bina nahi aata.
- **Premium:** abhi "Upgrade" sirf test unlock hai. Asli payment ke liye Google Play Billing judna baaki hai.

## Roadmap 

- Camera Vision (Gemini multimodal)
- Phone Control (Wi-Fi, brightness, DND) via Accessibility service
- Media control
- Wake word ("Hey Veda")
- Asli Premium billing
- Light theme

## License

Personal project. Apni zarurat ke hisaab se badlo. VADAENT INDIA 
