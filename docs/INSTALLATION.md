# Install Belge Secure Encryptor

[English](#english) · [Türkçe](#türkçe) · [Français](#français) · [Nederlands (BE)](#nederlands-be) · [Deutsch](#deutsch)

## English

The standalone Windows x64 Alpha 1 preview is not yet available for public download. When it is published, use the ZIP and SHA-256 checksum listed on the [official Releases page](https://github.com/OnayGencturk/belge-secure-encryptor/releases). Encryptor is a development preview. Read the [licence and preview terms](../LICENSE) before installing.

1. Use 64-bit Windows 10 or later. Encryptor uses Microsoft Edge WebView2. You can install it without the Office editors or a Belge account.
2. Before extracting the ZIP, run `Get-FileHash -LiteralPath 'PATH-TO-THE-ZIP' -Algorithm SHA256` in PowerShell and compare the entire result with the SHA-256 published for that exact file. If they differ, download a fresh copy from the official release.
3. Extract the entire ZIP into a new folder. Keep the `payloads` folder next to the setup EXE supplied in that ZIP. Start the EXE from the extracted folder, review the installation location and choices, and complete setup.
4. To upgrade, use the complete ZIP for the newer version. Close Encryptor before starting setup and keep the existing installation location. Keep independent copies of your encrypted files and keys before upgrading.
5. Launch Encryptor from the Windows Start menu. Try encrypting and reopening a non-sensitive test file before relying on it for important documents. With a build that supports `.bkey`, you can create a new `.bkey` or open with a previously generated `.txt` key. Keep the key and its backup separate from the encrypted file.

[Illustrated workflow and key backup steps](STEP-BY-STEP.md#english)

## Türkçe

Bağımsız Windows x64 Alpha 1 paketi henüz genel indirmeye açık değil. Yayımlandığında [resmî Sürümler sayfasındaki](https://github.com/OnayGencturk/belge-secure-encryptor/releases) ZIP’i ve SHA-256 özetini kullanın. Encryptor geliştirme önizlemesidir. Kurulumdan önce [lisans ve önizleme koşullarını](../LICENSE) okuyun.

1. 64 bit Windows 10 veya üzerini kullanın. Encryptor, Microsoft Edge WebView2 kullanır. Office düzenleyicileri veya Belge hesabı gerekmez.
2. ZIP’i çıkarmadan önce PowerShell’de `Get-FileHash -LiteralPath 'ZIP-DOSYASININ-YOLU' -Algorithm SHA256` komutunu çalıştırın. Sonucun tamamını o dosya için yayımlanan SHA-256 ile karşılaştırın. Fark varsa resmî sürüm sayfasından yeniden indirin.
3. ZIP’in tamamını yeni bir klasöre çıkarın. Paketteki `payloads` klasörü kurulum EXE’sinin yanında kalsın. EXE’yi bu klasörden çalıştırın, kurulum konumunu ve seçenekleri inceleyip kurulumu tamamlayın.
4. Yükseltme için yeni sürümün tam ZIP paketini kullanın. Kurucuyu çalıştırmadan önce Encryptor’u kapatın ve mevcut kurulum konumunu kullanın. Yükseltmeden önce şifreli dosyalarınızın ve anahtarlarınızın ayrı yedeklerini alın.
5. Encryptor’u Windows Başlat menüsünden açın. Önemli dosyalara geçmeden önce hassas olmayan bir dosyayı şifreleyip geri açın. `.bkey` desteği olan sürümde yeni `.bkey` oluşturabilir, eski `.txt` anahtarıyla dosya açabilirsiniz. Anahtarı ve yedeğini şifreli dosyadan ayrı saklayın.

[Görselli kullanım ve anahtar yedekleme kılavuzu](STEP-BY-STEP.md#türkçe)

## Français

La préversion autonome Alpha 1 pour Windows x64 n’est pas encore proposée au téléchargement public. Lors de sa publication, utilisez le ZIP et la somme SHA-256 de la [page officielle des versions](https://github.com/OnayGencturk/belge-secure-encryptor/releases). Encryptor est une préversion en développement. Consultez la [licence et les conditions](../LICENSE) avant l’installation.

1. Utilisez Windows 10 ou une version ultérieure en 64 bits. Encryptor s’appuie sur Microsoft Edge WebView2. Les éditeurs Office et un compte Belge sont facultatifs.
2. Avant d’extraire le ZIP, exécutez `Get-FileHash -LiteralPath 'CHEMIN-DU-ZIP' -Algorithm SHA256` dans PowerShell. Comparez le résultat complet à la somme publiée pour ce fichier. En cas de différence, téléchargez de nouveau le ZIP depuis la page officielle.
3. Extrayez tout le ZIP dans un nouveau dossier. Laissez le dossier `payloads` à côté de l’EXE d’installation fourni. Lancez cet EXE depuis le dossier extrait, vérifiez l’emplacement et les options, puis terminez l’installation.
4. Pour une mise à niveau, utilisez le ZIP complet de la nouvelle version. Fermez Encryptor avant de lancer l’installation et conservez l’emplacement existant. Sauvegardez séparément vos fichiers chiffrés et vos clés.
5. Lancez Encryptor depuis le menu Démarrer. Chiffrez puis ouvrez un fichier d’essai non sensible. Avec une version compatible `.bkey`, vous pouvez créer une clé de ce type ou ouvrir un fichier avec une ancienne clé `.txt`. Gardez la clé et sa sauvegarde séparées du fichier chiffré.

[Guide illustré et sauvegarde des clés](STEP-BY-STEP.md#français)

## Nederlands (BE)

De zelfstandige Alpha 1-preview voor Windows x64 is nog niet openbaar beschikbaar. Gebruik na publicatie het ZIP-bestand en de SHA-256-controlesom op de [officiële releasepagina](https://github.com/OnayGencturk/belge-secure-encryptor/releases). Encryptor is een ontwikkelpreview. Lees vóór installatie de [licentie en voorwaarden](../LICENSE).

1. Gebruik 64-bits Windows 10 of hoger. Encryptor gebruikt Microsoft Edge WebView2. Office-editors en een Belge-account zijn niet vereist.
2. Voer vóór het uitpakken `Get-FileHash -LiteralPath 'PAD-NAAR-ZIP' -Algorithm SHA256` uit in PowerShell. Vergelijk het volledige resultaat met de gepubliceerde controlesom voor dat bestand. Download het ZIP-bestand opnieuw van de officiële release als de waarden verschillen.
3. Pak het volledige ZIP-bestand uit in een nieuwe map. Laat de map `payloads` naast het bijgeleverde installatieprogramma staan. Start het EXE-bestand vanuit de uitgepakte map, controleer de installatielocatie en de opties en voltooi de installatie.
4. Gebruik bij een upgrade het volledige ZIP-bestand van de nieuwe versie. Sluit Encryptor vóór de installatie en behoud de bestaande installatielocatie. Maak eerst aparte back-ups van uw versleutelde bestanden en sleutels.
5. Open Encryptor vanuit het Windows-startmenu. Versleutel en open eerst een niet-gevoelig testbestand. Met een versie die `.bkey` ondersteunt, kunt u een nieuwe sleutel maken of een eerdere `.txt`-sleutel gebruiken. Bewaar de sleutel en de back-up apart van het versleutelde bestand.

[Geïllustreerde handleiding en sleutelback-ups](STEP-BY-STEP.md#nederlands-be)

## Deutsch

Die eigenständige Alpha-1-Vorschau für Windows x64 steht noch nicht öffentlich zum Download bereit. Verwenden Sie nach der Veröffentlichung die ZIP-Datei und die SHA-256-Prüfsumme auf der [offiziellen Release-Seite](https://github.com/OnayGencturk/belge-secure-encryptor/releases). Encryptor ist eine Entwicklungsvorschau. Lesen Sie vor der Installation die [Lizenz- und Vorschaubedingungen](../LICENSE).

1. Verwenden Sie 64-Bit-Windows 10 oder neuer. Encryptor verwendet Microsoft Edge WebView2. Die Office-Editoren und ein Belge-Konto sind nicht erforderlich.
2. Führen Sie vor dem Entpacken in PowerShell `Get-FileHash -LiteralPath 'PFAD-ZUR-ZIP' -Algorithm SHA256` aus. Vergleichen Sie das vollständige Ergebnis mit der veröffentlichten Prüfsumme für genau diese Datei. Laden Sie bei einer Abweichung die Datei erneut von der offiziellen Release-Seite herunter.
3. Entpacken Sie die gesamte ZIP-Datei in einen neuen Ordner. Lassen Sie den Ordner `payloads` neben der mitgelieferten Setup-EXE. Starten Sie die EXE aus dem entpackten Ordner, prüfen Sie Installationspfad und Optionen und schließen Sie die Installation ab.
4. Verwenden Sie für ein Upgrade die vollständige ZIP-Datei der neuen Version. Schließen Sie zuvor Encryptor und behalten Sie den vorhandenen Installationspfad bei. Sichern Sie Ihre verschlüsselten Dateien und Schlüssel vor dem Upgrade separat.
5. Starten Sie Encryptor aus dem Windows-Startmenü. Verschlüsseln und öffnen Sie zuerst eine unkritische Testdatei. Mit einer Version, die `.bkey` unterstützt, können Sie eine neue Schlüsseldatei erstellen oder eine frühere `.txt`-Schlüsseldatei verwenden. Bewahren Sie den Schlüssel und seine Sicherung getrennt von der verschlüsselten Datei auf.

[Illustrierte Anleitung und Schlüsselsicherung](STEP-BY-STEP.md#deutsch)
