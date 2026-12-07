# Belge Secure Encryptor

[English](#en) · [Türkçe](#tr) · [Français](#fr) · [Nederlands (BE)](#nl-be) · [Deutsch](#de)

<a name="en"></a>

## English

### Encrypt and reopen a file in Encryptor

Protect a sample file locally as .bsecure. Use the same password to restore a separate copy to its original format.

#### 1. Select the source file

Choose the source file in Encryptor or drag it into the window. Select Encrypt mode. The limit is 16 GiB per file.

![Selected source file, Encrypt mode and the 12–1,024 character password range in Encryptor.](images/step-by-step/en-select.webp)

#### 2. Save an encrypted copy

Choose a password of 12–1,024 characters and enter it again in the confirmation field. Select Encrypt and save a separate .bsecure file. The source remains in place.

![Encryptor shows that a separate .bsecure copy was created.](images/step-by-step/en-encrypted.webp)

#### 3. Open the encrypted file again

Select the .bsecure file you created. Choose Decrypt mode and enter the password used to encrypt the file.

![Selected .bsecure file and Decrypt mode in Encryptor.](images/step-by-step/en-unlock.webp)

#### 4. Check the decrypted copy

Choose a separate output location and complete the operation. Open the resulting file in its original app and check its contents. The encrypted copy remains in place.

![Encryptor shows the completed copy in the original file format.](images/step-by-step/en-recovered.webp)

### Encrypt and open files with a key file

These steps apply to Encryptor builds that show the key-file option.

Encryptor lets you choose your own password or generate a 1,024-character .bkey key. Encryptor generates each key using a cryptographically secure random number generator. Keep the .bkey key in a secure location separate from the .bsecure file. This walkthrough uses the generated key to encrypt and recover a file. Previously created `.txt` keys can still be used to decrypt files.

#### 1. Generate a key file

Choose the source file. In Encrypt mode, select the option to generate a 1,024-character key file and click Encrypt.

![Encryptor with the generate key file option selected.](images/step-by-step/en-key-create.webp)

#### 2. Save the encrypted copy and key

Choose where to save the `.bsecure` copy, then where to save the `.bkey` key. The key is plain text. Keep it in a secure location separate from the encrypted copy.

![Encryptor confirms that the encrypted .bsecure copy was saved.](images/step-by-step/en-key-saved.webp)

#### 3. Open the encrypted file with its key

Select the `.bsecure` file, choose the key-file option and click Decrypt. When prompted, select the matching `.bkey` key.

![Encryptor with the .bsecure file and the key-file option selected.](images/step-by-step/en-key-open.webp)

#### 4. Check the recovered file

Choose an output location. Open the file shown in the result in its original format.

![Encryptor shows the name of the recovered file in its original format.](images/step-by-step/en-key-restored.webp)

#### Lost keys and secure backups

If the original `.bkey` key is lost and you have no copy, you cannot open the `.bsecure` file encrypted with it. Encryptor cannot recover a lost key. A newly generated key cannot open the existing file.

1. Back up the `.bkey` key without changing its contents.
2. Keep the copy separate from the `.bsecure` file on an encrypted external drive with restricted access.
3. Verify the backup by opening the `.bsecure` file in Encryptor with the backed-up `.bkey` key.

<a name="tr"></a>

## Türkçe

### Encryptor’da dosyayı şifreleyin ve geri açın

Örnek bir dosyayı yerelde .bsecure biçiminde koruyun. Aynı parolayla ayrı bir kopyayı özgün biçimine döndürün.

#### 1. Kaynak dosyayı seçin

Encryptor’da kaynak dosyayı seçin veya pencereye sürükleyin. Şifrele modunu seçin. Tek dosya sınırı 16 GiB’dir.

![Encryptor’da kaynak dosya, şifreleme modu ve 12–1.024 karakter parola aralığı.](images/step-by-step/tr-select.webp)

#### 2. Şifreli kopyayı kaydedin

12–1.024 karakter aralığında bir parola seçin ve doğrulama alanına yeniden girin. Şifrele’yi seçin ve ayrı bir .bsecure dosyası kaydedin. Kaynak dosya aynı konumda kalır.

![Encryptor şifreli .bsecure kopyasının oluşturulduğunu gösteriyor.](images/step-by-step/tr-encrypted.webp)

#### 3. Şifreli dosyayı geri açın

Oluşturduğunuz .bsecure dosyasını seçin. Şifreyi çöz modunu kullanın ve şifrelerken belirlediğiniz parolayı girin.

![Encryptor’da .bsecure dosyası seçili ve şifre çözme modu açık.](images/step-by-step/tr-unlock.webp)

#### 4. Çözülen kopyayı kontrol edin

Çıktı için ayrı bir konum seçip işlemi tamamlayın. Sonuçtaki dosyayı özgün uygulamasında açıp içeriğini kontrol edin. Şifreli kopya da yerinde kalır.

![Encryptor özgün dosya biçimindeki çözülen kopyanın oluştuğunu gösteriyor.](images/step-by-step/tr-recovered.webp)

### Anahtar dosyasıyla şifreleyin ve açın

Bu adımlar, Encryptor’un anahtar dosyası seçeneğini gösteren sürümleri için geçerlidir.

Encryptor’da kendi parolanızı seçebilir veya 1.024 karakterlik bir .bkey anahtarı oluşturabilirsiniz. Encryptor her anahtarı kriptografik olarak güvenli bir rastgele sayı üreteciyle oluşturur. .bkey anahtarını .bsecure dosyasından ayrı ve güvenli bir yerde saklayın. Bu örnekte, oluşturduğunuz anahtarla bir dosyayı şifreleyip geri açacaksınız. Daha önce oluşturulan `.txt` anahtarlarıyla da dosya açabilirsiniz.

#### 1. Anahtar dosyasını oluşturun

Kaynak dosyayı seçin. Şifreleme modunda 1.024 karakterlik anahtar dosyası oluşturma seçeneğini işaretleyin ve Şifrele’ye basın.

![Encryptor’da anahtar dosyası oluşturma seçeneği seçili.](images/step-by-step/tr-key-create.webp)

#### 2. Şifreli kopyayı ve anahtarı kaydedin

Önce `.bsecure` kopyası, ardından `.bkey` anahtarı için bir kayıt konumu seçin. Anahtar düz metindir. Anahtarı şifreli kopyadan ayrı, güvenli bir konumda saklayın.

![Encryptor şifreli .bsecure kopyasının kaydedildiğini gösteriyor.](images/step-by-step/tr-key-saved.webp)

#### 3. Şifreli dosyayı anahtarla açın

`.bsecure` dosyasını seçin, anahtar dosyasıyla açma seçeneğini işaretleyin ve Şifreyi çöz’e basın. İstendiğinde ilgili `.bkey` anahtarını seçin.

![Encryptor’da .bsecure dosyası ve anahtar dosyasıyla açma seçeneği seçili.](images/step-by-step/tr-key-open.webp)

#### 4. Geri açılan dosyayı kontrol edin

Çıktıyı kaydedeceğiniz konumu seçin. Sonuçta gösterilen dosyayı özgün biçiminde açın.

![Encryptor, özgün biçimine geri açılan dosyanın adını gösteriyor.](images/step-by-step/tr-key-restored.webp)

#### Anahtar kaybı ve güvenli yedekleme

Özgün `.bkey` anahtarı kaybolursa ve bir kopyası yoksa, o anahtarla şifrelenen `.bsecure` dosyası açılamaz. Encryptor kayıp anahtarı geri getiremez. Yeni bir anahtar mevcut dosyayı açmaz.

1. `.bkey` anahtarını içeriğini değiştirmeden yedekleyin.
2. Kopyayı `.bsecure` dosyasından ayrı, erişimi kısıtlı şifreli bir harici sürücüde saklayın.
3. Yedeği doğrulamak için Encryptor’da `.bsecure` dosyasını yedek `.bkey` anahtarını seçerek açın.

<a name="fr"></a>

## Français

### Chiffrer et rouvrir un fichier dans Encryptor

Protégez un exemple de fichier en local au format .bsecure. Utilisez le même mot de passe pour rétablir une copie distincte dans son format d’origine.

#### 1. Sélectionner le fichier source

Choisissez le fichier source dans Encryptor ou faites-le glisser dans la fenêtre. Sélectionnez le mode de chiffrement. La taille limite est de 16 Gio par fichier.

![Fichier source sélectionné, mode de chiffrement et mot de passe de 12 à 1 024 caractères dans Encryptor.](images/step-by-step/fr-select.webp)

#### 2. Enregistrer une copie chiffrée

Choisissez un mot de passe de 12 à 1 024 caractères et confirmez-le. Lancez le chiffrement et enregistrez un fichier .bsecure distinct. Le fichier source reste en place.

![Encryptor indique qu’une copie .bsecure distincte a été créée.](images/step-by-step/fr-encrypted.webp)

#### 3. Rouvrir le fichier chiffré

Sélectionnez le fichier .bsecure créé. Choisissez le mode de déchiffrement et saisissez le mot de passe utilisé pour chiffrer ce fichier.

![Fichier .bsecure sélectionné et mode de déchiffrement dans Encryptor.](images/step-by-step/fr-unlock.webp)

#### 4. Vérifier la copie déchiffrée

Choisissez un autre emplacement de sortie et terminez l’opération. Ouvrez le résultat dans l’application d’origine et vérifiez son contenu. La copie chiffrée reste en place.

![Encryptor affiche le résultat dans le format du fichier d’origine.](images/step-by-step/fr-recovered.webp)

### Chiffrer et ouvrir un fichier avec un fichier clé

Ces étapes s’appliquent aux versions d’Encryptor qui proposent l’option de fichier clé.

Encryptor vous permet de choisir votre mot de passe ou de générer une clé .bkey de 1 024 caractères. Encryptor génère chaque clé à l’aide d’un générateur de nombres aléatoires cryptographiquement sûr. Conservez la clé .bkey en lieu sûr, séparément du fichier .bsecure. Cet exemple vous montre comment chiffrer puis récupérer un fichier avec la clé générée. Les anciennes clés `.txt` restent utilisables pour déchiffrer les fichiers.

#### 1. Générer un fichier clé

Sélectionnez le fichier source. En mode Chiffrer, choisissez l’option de génération d’un fichier clé de 1 024 caractères, puis lancez le chiffrement.

![Option de génération du fichier clé sélectionnée dans Encryptor.](images/step-by-step/fr-key-create.webp)

#### 2. Enregistrer la copie chiffrée et la clé

Choisissez où enregistrer la copie `.bsecure`, puis la clé `.bkey`. La clé est en texte brut. Conservez-la en lieu sûr, séparément de la copie chiffrée.

![Encryptor confirme l’enregistrement de la copie chiffrée .bsecure.](images/step-by-step/fr-key-saved.webp)

#### 3. Ouvrir le fichier chiffré avec sa clé

Sélectionnez le fichier `.bsecure` et l’option d’ouverture avec un fichier clé, puis lancez le déchiffrement. À l’invite, sélectionnez la clé `.bkey` correspondante.

![Fichier .bsecure et option d’ouverture avec un fichier clé sélectionnés dans Encryptor.](images/step-by-step/fr-key-open.webp)

#### 4. Vérifier le fichier récupéré

Choisissez l’emplacement de sortie. Ouvrez le fichier indiqué dans le résultat dans son format d’origine.

![Encryptor affiche le nom du fichier récupéré dans son format d’origine.](images/step-by-step/fr-key-restored.webp)

#### Perte de clé et sauvegarde sécurisée

Si la clé `.bkey` d’origine est perdue et que vous n’en avez aucune copie, le fichier `.bsecure` chiffré avec cette clé ne peut plus être ouvert. Encryptor ne peut pas récupérer une clé perdue. Une nouvelle clé ne permet pas d’ouvrir le fichier existant.

1. Sauvegardez la clé `.bkey` sans en modifier le contenu.
2. Conservez la copie séparément du fichier `.bsecure`, sur un disque externe chiffré à accès restreint.
3. Vérifiez la sauvegarde en ouvrant le fichier `.bsecure` dans Encryptor avec la copie de la clé `.bkey`.

<a name="nl-be"></a>

## Nederlands (BE)

### Een bestand versleutelen en openen in Encryptor

Bescherm een voorbeeldbestand lokaal als .bsecure. Zet met hetzelfde wachtwoord een aparte kopie terug naar de oorspronkelijke indeling.

#### 1. Het bronbestand kiezen

Kies het bronbestand in Encryptor of sleep het naar het venster. Selecteer de versleutelmodus. De limiet bedraagt 16 GiB per bestand.

![Bronbestand, versleutelmodus en wachtwoordvereiste van 12 tot 1.024 tekens in Encryptor.](images/step-by-step/nl-BE-select.webp)

#### 2. Een versleutelde kopie opslaan

Kies een wachtwoord van 12 tot 1.024 tekens en bevestig het. Kies Versleutelen en sla een apart .bsecure-bestand op. Het bronbestand blijft staan.

![Encryptor toont dat een aparte .bsecure-kopie is gemaakt.](images/step-by-step/nl-BE-encrypted.webp)

#### 3. Het versleutelde bestand openen

Selecteer het .bsecure-bestand dat u hebt gemaakt. Kies de ontsleutelmodus en voer het wachtwoord in waarmee u het bestand hebt versleuteld.

![Geselecteerd .bsecure-bestand en ontsleutelmodus in Encryptor.](images/step-by-step/nl-BE-unlock.webp)

#### 4. De ontsleutelde kopie controleren

Kies een aparte uitvoerlocatie en rond de bewerking af. Open het resultaat in de oorspronkelijke toepassing en controleer de inhoud. De versleutelde kopie blijft staan.

![Encryptor toont de kopie in de oorspronkelijke bestandsindeling.](images/step-by-step/nl-BE-recovered.webp)

### Bestanden versleutelen en openen met een sleutelbestand

Deze stappen gelden voor versies van Encryptor met de optie voor een sleutelbestand.

Met Encryptor kiest u zelf een wachtwoord of maakt u een .bkey-sleutel van 1.024 tekens. Encryptor genereert elke sleutel met een cryptografisch veilige toevalsgenerator. Bewaar de .bkey-sleutel op een veilige plek, apart van het .bsecure-bestand. In dit voorbeeld gebruikt u de gegenereerde sleutel om een bestand te versleutelen en weer te openen. Eerder gemaakte `.txt`-sleutels blijven bruikbaar om bestanden te ontsleutelen.

#### 1. Maak een sleutelbestand

Kies het bronbestand. Selecteer in de modus Versleutelen de optie om een sleutelbestand van 1.024 tekens te maken en klik op Versleutelen.

![In Encryptor is de optie om een sleutelbestand te maken geselecteerd.](images/step-by-step/nl-BE-key-create.webp)

#### 2. Bewaar de versleutelde kopie en sleutel

Kies eerst waar u de `.bsecure`-kopie bewaart en daarna waar u de `.bkey`-sleutel bewaart. De sleutel is platte tekst. Bewaar die op een veilige plek, apart van de versleutelde kopie.

![Encryptor bevestigt dat de versleutelde .bsecure-kopie is opgeslagen.](images/step-by-step/nl-BE-key-saved.webp)

#### 3. Open het versleutelde bestand met de sleutel

Selecteer het `.bsecure`-bestand, kies de optie voor een sleutelbestand en klik op Ontsleutelen. Selecteer de bijbehorende `.bkey`-sleutel wanneer Encryptor erom vraagt.

![In Encryptor zijn het .bsecure-bestand en de optie voor een sleutelbestand geselecteerd.](images/step-by-step/nl-BE-key-open.webp)

#### 4. Controleer het ontsleutelde bestand

Kies waar u de uitvoer bewaart. Open het bestand dat in het resultaat wordt weergegeven in de oorspronkelijke indeling.

![Encryptor toont de naam van het ontsleutelde bestand in de oorspronkelijke indeling.](images/step-by-step/nl-BE-key-restored.webp)

#### Sleutelverlies en veilige back-up

Als de oorspronkelijke `.bkey`-sleutel verloren gaat en u geen kopie hebt, kunt u het ermee versleutelde `.bsecure`-bestand niet openen. Encryptor kan een verloren sleutel niet herstellen. Met een nieuwe sleutel kunt u het bestaande bestand niet openen.

1. Maak een back-up van de `.bkey`-sleutel zonder de inhoud te wijzigen.
2. Bewaar de kopie apart van het `.bsecure`-bestand op een versleutelde externe schijf met beperkte toegang.
3. Controleer de back-up door het `.bsecure`-bestand in Encryptor te openen met de bewaarde `.bkey`-sleutel.

<a name="de"></a>

## Deutsch

### Dateien in Encryptor ver- und entschlüsseln

Schützen Sie eine Beispieldatei lokal als .bsecure. Stellen Sie mit demselben Passwort eine separate Kopie im Originalformat wieder her.

#### 1. Quelldatei auswählen

Wählen Sie die Quelldatei in Encryptor aus oder ziehen Sie sie ins Fenster. Wählen Sie den Verschlüsselungsmodus. Pro Datei sind bis zu 16 GiB möglich.

![Quelldatei, Verschlüsselungsmodus und Passwortbereich von 12 bis 1.024 Zeichen in Encryptor.](images/step-by-step/de-select.webp)

#### 2. Verschlüsselte Kopie speichern

Wählen Sie ein Passwort mit 12 bis 1.024 Zeichen und bestätigen Sie es. Starten Sie die Verschlüsselung und speichern Sie eine separate .bsecure-Datei. Die Quelldatei bleibt erhalten.

![Encryptor meldet die Erstellung einer separaten .bsecure-Kopie.](images/step-by-step/de-encrypted.webp)

#### 3. Verschlüsselte Datei erneut öffnen

Wählen Sie die erstellte .bsecure-Datei aus. Wechseln Sie zur Entschlüsselung und geben Sie das Passwort ein, mit dem die Datei verschlüsselt wurde.

![Ausgewählte .bsecure-Datei und Entschlüsselungsmodus in Encryptor.](images/step-by-step/de-unlock.webp)

#### 4. Entschlüsselte Kopie prüfen

Wählen Sie einen separaten Ausgabeort und schließen Sie den Vorgang ab. Öffnen Sie die Datei im ursprünglichen Programm und prüfen Sie den Inhalt. Die verschlüsselte Kopie bleibt erhalten.

![Encryptor zeigt die entschlüsselte Kopie im ursprünglichen Dateiformat.](images/step-by-step/de-recovered.webp)

### Dateien mit einer Schlüsseldatei verschlüsseln und öffnen

Diese Schritte gelten für Encryptor-Versionen mit der Option für eine Schlüsseldatei.

In Encryptor können Sie ein eigenes Passwort wählen oder einen .bkey-Schlüssel mit 1.024 Zeichen erzeugen. Encryptor erzeugt jeden Schlüssel mit einem kryptografisch sicheren Zufallszahlengenerator. Bewahren Sie den .bkey-Schlüssel an einem sicheren Ort getrennt von der .bsecure-Datei auf. In diesem Beispiel verschlüsseln und öffnen Sie eine Datei mit dem erzeugten Schlüssel. Früher erstellte `.txt`-Schlüssel können weiterhin zum Entschlüsseln verwendet werden.

#### 1. Schlüsseldatei erzeugen

Wählen Sie die Quelldatei. Aktivieren Sie im Verschlüsselungsmodus die Option für eine Schlüsseldatei mit 1.024 Zeichen und klicken Sie auf Verschlüsseln.

![In Encryptor ist die Option zum Erzeugen einer Schlüsseldatei ausgewählt.](images/step-by-step/de-key-create.webp)

#### 2. Verschlüsselte Kopie und Schlüssel speichern

Wählen Sie zuerst den Speicherort für die `.bsecure`-Kopie und dann den für den `.bkey`-Schlüssel. Der Schlüssel liegt als Klartext vor. Bewahren Sie ihn an einem sicheren Ort getrennt von der verschlüsselten Kopie auf.

![Encryptor bestätigt, dass die verschlüsselte .bsecure-Kopie gespeichert wurde.](images/step-by-step/de-key-saved.webp)

#### 3. Verschlüsselte Datei mit dem Schlüssel öffnen

Wählen Sie die `.bsecure`-Datei und die Option zum Öffnen mit einer Schlüsseldatei. Klicken Sie auf Entschlüsseln und wählen Sie bei Aufforderung den passenden `.bkey`-Schlüssel.

![In Encryptor sind die .bsecure-Datei und das Öffnen mit einer Schlüsseldatei ausgewählt.](images/step-by-step/de-key-open.webp)

#### 4. Entschlüsselte Datei prüfen

Wählen Sie den Ausgabeordner. Öffnen Sie die im Ergebnis angezeigte Datei in ihrem Originalformat.

![Encryptor zeigt den Namen der entschlüsselten Datei im Originalformat an.](images/step-by-step/de-key-restored.webp)

#### Schlüsselverlust und sichere Backups

Wenn der ursprüngliche `.bkey`-Schlüssel verloren geht und keine Kopie vorhanden ist, lässt sich die damit verschlüsselte `.bsecure`-Datei nicht mehr öffnen. Encryptor kann einen verlorenen Schlüssel nicht wiederherstellen. Ein neu erzeugter Schlüssel öffnet die vorhandene Datei nicht.

1. Sichern Sie den `.bkey`-Schlüssel, ohne seinen Inhalt zu verändern.
2. Bewahren Sie die Kopie getrennt von der `.bsecure`-Datei auf einem verschlüsselten externen Laufwerk mit beschränktem Zugriff auf.
3. Prüfen Sie die Sicherung, indem Sie die `.bsecure`-Datei in Encryptor mit der gesicherten `.bkey`-Datei öffnen.
