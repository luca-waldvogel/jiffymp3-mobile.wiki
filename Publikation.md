# `.aab` - Production Profile für den Play Store
1. Expo Account erstellen
2. `bundleIdentifier` in `app.json` ergänzen
3. `eas-cli` installieren und über `eas login` anmelden
4. `eas build:configure` und `eas build` um die Aufsetzung zu starten - mit diesem Build wird automatisch das `--profile production` gewählt und es wird eine `.aab` Datei erzeugt, keine `.apk` Datei
5. _Um die App für den App Store bereitzustellen muss man sich mit einem kostenpflichtigen Apple Developer Account anmelden, daher wird dies übersprungen_
6. Für Android, Android auswählen, und anschliessend wird der Build gestartet, dieser kann über das Expo Login verfolgt werden
7. Nach Abschluss wird eine `.aab` Datei erzeugt
8. Die `.aab` Datei kann über `eas submit --platform android` im Google Play Store hochgeladen werden

# `.apk` - Preview Profile für den direkten Download
1. Expo Account erstellen
2. `bundleIdentifier` in `app.json` ergänzen
3. `eas-cli` installieren und über `eas login` anmelden
4. `eas build --platform android --profile preview` um die Aufsetzung zu starten
5. _Um die App für den App Store bereitzustellen muss man sich mit einem kostenpflichtigen Apple Developer Account anmelden, daher wird dies übersprungen_
6. Der Build startet, dieser kann über das Expo Login verfolgt werden
7. Nach Abschluss wird eine `.apk` Datei erzeugt
8. Die `.apk` Datei kann auf Android Geräten direkt heruntergeladen werden