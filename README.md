# Belge Secure Encryptor

**Windows x64 · Alpha 1** · [Download the standalone Encryptor (.zip)](https://github.com/OnayGencturk/belge-secure-encryptor/releases/download/v0.1.16-alpha.1/BelgeSecure-Encryptor-Alpha-1-Windows-x64.zip) · [Installation guide](docs/INSTALLATION.md)

**Protect your documents, photos and other files with Bsecure encryption.**

Encrypt documents, photos, videos, archives and even ISO images, with support for individual files up to 16 GiB. Keep the processing on your computer and the source file intact. Use it independently or open it from the Office start screen.

> **Development preview — not a finished product.** This software is still being designed and developed. It may contain defects or security vulnerabilities and may lose data or produce incorrect results. It is provided as is, without warranties or legal assurance to the extent permitted by law. Assess suitability, keep independent backups and verify important results. Read the [licence and development-stage terms](LICENSE) before accepting them or exercising the licensed permissions. Mandatory legal rights remain protected.

[Open the illustrated Encryptor guide](docs/STEP-BY-STEP.md) to encrypt and recover a file with a password or a key file. Available in English, Türkçe, Français, Nederlands (BE) and Deutsch.

## Explore the workspace

Part of the Belge Secure family. [Explore the shared Office workspace and its working views](https://github.com/OnayGencturk/belge-secure-office/blob/main/docs/WORKSPACE-VIEWS.md).

![Belge Secure Encryptor, light interface](docs/images/encryptor-windows.jpg)

The standalone Encryptor showing both encryption options: enter your own password or generate a `.bkey` file.

<details>
<summary>Encryptor: dark interface</summary>

![Belge Secure Encryptor, dark interface](docs/images/encryptor-windows-dark.jpg)

</details>

### Choose your installation

[Windows installation and upgrade guide](docs/INSTALLATION.md) · English, Türkçe, Français, Nederlands (BE), Deutsch.

Use the complete Windows x64 **Alpha 1** ZIP from the [Alpha 1 release](https://github.com/OnayGencturk/belge-secure-encryptor/releases/tag/v0.1.16-alpha.1). The included setup EXE and its `payloads` folder belong together. The guide covers the SHA-256 check, first installation and upgrades.

![Encryptor setup, light](docs/images/installer-encryptor-light.jpg)

<details>
<summary>Encryptor installer: dark interface</summary>

![Encryptor setup, dark](docs/images/installer-encryptor-dark.jpg)

</details>

## A small document or a large disk image.

Choose a file or drop it into the window. Encryptor processes it in segments, so the complete file does not have to fit in RAM. Follow processing progress and cancel while the file is being prepared.

The current limit is 16 GiB per individual file, about 17.2 GB. The same Bsecure format covers small everyday files and larger files that you want to keep protected locally.

![Belge Secure promotional diagram or header](docs/images/encryptor-en.png)

## The content is encrypted.

Bsecure stores encrypted file content. Opening the container as text, or renaming its extension, does not turn it into the original document. To decrypt it, use the same password or key file you used to encrypt it.

Credential and content validation must succeed before the operation is reported as successful. The source is kept, the result is separate, and an existing output file is not overwritten.

Choose a Bsecure password from **12 to 1,024 characters**. To restore the original file format, open the `.bsecure` file in Encryptor and enter the same password.

Encryptor can generate a **cryptographically random 1,024-character `.bkey` file**. Select the matching key file to open the `.bsecure` file. Previously created `.txt` keys are also accepted when decrypting. Keep the key file in a secure location separate from the `.bsecure` file.

**If you lose the key file and every copy, Encryptor cannot open the `.bsecure` file.** Keep an unchanged backup on an encrypted external drive with restricted access, separate from the `.bsecure` file.

Key loss and backup steps in [English](docs/STEP-BY-STEP.md#lost-keys-and-secure-backups) · [Türkçe](docs/STEP-BY-STEP.md#anahtar-kayb%C4%B1-ve-g%C3%BCvenli-yedekleme) · [Français](docs/STEP-BY-STEP.md#perte-de-cl%C3%A9-et-sauvegarde-s%C3%A9curis%C3%A9e) · [Nederlands (BE)](docs/STEP-BY-STEP.md#sleutelverlies-en-veilige-back-up) · [Deutsch](docs/STEP-BY-STEP.md#schl%C3%BCsselverlust-und-sichere-backups).

## The same format, with or without Office.

A recipient can decrypt a Bsecure copy prepared in Office using the independent Encryptor. The restored file keeps its original type and can be opened in the appropriate application.

The reverse workflow is available too: protect a supported document with Encryptor, then open it in Office with the correct password. Prepare a fresh protected copy after editing when you need one.

![Belge Secure promotional diagram or header](docs/images/encrypted-cycle-en.png)

## Use the same protection beyond Office files.

Choose Encryptor when you want the same local file protection beyond the Office document formats, or when someone only needs to decrypt a shared file. No Belge account or complete Office installation is required for this standalone task.

## A familiar setup, a focused daily tool.

The graphical setup introduces the Office family and lets you review language, appearance and installation choices before starting. Office includes Encryptor infrastructure; the independent setup remains available without the Office editors.

In the application, choose or drop a file, select Encrypt or Decrypt and follow progress. Decryption preserves the original file type. Settings are grouped into General, Work and security, About and License, with language, appearance, project and voluntary-support links together. There is no Library account requirement for this local file-protection task.

[Settings and appearance](https://github.com/OnayGencturk/belge-secure-office/blob/main/docs/SETTINGS.md).

## Part of the Belge Secure family

Use Belge Secure Encryptor on its own or alongside the [Office workspace](https://github.com/OnayGencturk/belge-secure-office). Encryptor opens as a separate utility.

Office includes Encryptor as a required component; the standalone Encryptor installer is also available without the Office editors. When both are installed for the same Windows user, they use one shared Bsecure engine. Compatible engine updates serve both applications, and uninstalling one keeps the engine while another installed application still needs it.

![Encryptor settings in the light appearance](docs/images/encryptor-settings-light.jpg)

<details>
<summary>Settings in the dark appearance</summary>

![Encryptor settings in the dark appearance](docs/images/encryptor-settings-dark.jpg)

</details>

## What Encryptor protects

Encryptor processes individual files locally. Bsecure uses the shared Office engine with Scrypt and AES-256-GCM with STREAM to encrypt and authenticate file contents. Decryption checks integrity before publishing the recovered copy. A wrong password or key file, altered content or an incomplete file fails verification. Encryptor preserves the source and uses a separate output path. Keep the password or key file available for recovery, and keep an independent backup. Some format metadata remains visible.

[How protection works across the Belge Secure family](https://github.com/OnayGencturk/belge-secure-office/blob/main/docs/SECURITY-AND-PRIVACY.md).

## Before you rely on it

Review important imported documents and exported results before sharing them. Installers are distributed separately.

<details>
<summary>Scope, protection and compatibility</summary>

### How is the content protected?

The shared Bsecure engine derives a key with Scrypt and uses AES-256-GCM with STREAM to encrypt and authenticate segments. Fresh random values are generated for each encryption; the password itself is not stored in the header.

### What happens if the password or key file is lost, or the encrypted file changes?

Lost passwords and key files cannot be recovered by Encryptor. Incorrect passwords or key files, altered content and truncation are rejected. Keep an independent backup. Some format metadata, such as type and length, remains visible.

### Are folders supported?

The current interface processes one file at a time, not a folder tree. An existing archive can be encrypted as a file. Supported storage and sufficient disk space are required; not every filesystem or network provider supports the protected publication mechanism.

### Is this the same limit as editing in Office?

No. Standalone encryption admits files up to 16 GiB. Office’s Bsecure document-saving workflow has its own 150 MiB plaintext-document limit. Processing time depends on file size and available hardware.

### Is this an independent security-audit claim?

No. Functional checks and the use of established cryptographic components do not constitute an independent audit of the application. File encryption does not protect an already-compromised computer or plaintext in an open application’s memory.

</details>

## Use and support

Free for personal, professional and internal business use. Covered original code may be inspected, modified and redistributed only under the licence: attribution and the free distribution chain must be preserved. Selling it, charging for access or incorporating covered code into a paid product or service is prohibited. See [LICENSE](LICENSE), the [English copy](licenses/LICENSE.en.txt) and the [governing Turkish text](licenses/LICENSE.tr.txt). Third-party components retain their own licence terms.

If this is the kind of software you want to see grow, you can buy me a coffee. Support is voluntary and never a condition of using the software.

[Buy me a coffee](https://buymeacoffee.com/onaygencturk)
