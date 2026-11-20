# Belge Secure Encryptor

**Protect more than Office documents.**

Encrypt documents, photos, videos, archives and even ISO images, with support for individual files up to 16 GiB. Keep the processing on your computer and the source file intact. Use it independently or open it from the Office start screen.



> **Development preview — not a finished product.** This software is still being designed and developed. It may contain defects or security vulnerabilities and may lose data or produce incorrect results. It is provided as is, without warranties or legal assurance to the extent permitted by law. Assess suitability, keep independent backups and verify important results. Read the [licence and development-stage terms](LICENSE) before accepting them or exercising the licensed permissions. Mandatory legal rights remain protected.


## See the current Windows interface

Actual native Windows application captures from the runtime prepared for Office 0.4.56 and Encryptor 0.1.10. Document contents are synthetic examples. Light and dark views are shown; explanatory diagrams below are separate.

![Belge Secure Encryptor, light interface](docs/images/encryptor-windows.jpg)

The independent Encryptor, ready to encrypt or decrypt a file.

<details>
<summary>Encryptor: dark interface</summary>

![Belge Secure Encryptor, dark interface](docs/images/encryptor-windows-dark.jpg)

</details>

### The installer design

Non-installing native previews matching the current installer design. These captures show the welcome screen; no installation was performed for these images.

![encryptor installer design, light](docs/images/installer-encryptor-light.jpg)

<details>
<summary>Encryptor installer: dark interface</summary>

![encryptor installer design, dark](docs/images/installer-encryptor-dark.jpg)

</details>

## A small document or a large disk image.

Choose a file or drop it into the window. Encryptor processes it in segments, so the complete file does not have to fit in RAM. Follow processing progress and cancel while the file is being prepared.

The current limit is 16 GiB per individual file, about 17.2 GB. The same Bsecure format covers small everyday files and larger files that you want to keep protected locally.

![Belge Secure promotional diagram or header](docs/images/encryptor-en.png)

## The content is encrypted.

Bsecure stores encrypted file content. Opening the container as text, or renaming its extension, does not turn it into the original document. The correct password is required to decrypt it.

Password and content validation must succeed before the operation is reported as successful. The source is kept, the result is separate, and an existing output file is not overwritten.

## The same format, with or without Office.

A recipient can decrypt a Bsecure copy prepared in Office using the independent Encryptor. The restored file keeps its original type and can be opened in the appropriate application.

The reverse workflow is available too: protect a supported document with Encryptor, then open it in Office with the correct password. Prepare a fresh protected copy after editing when you need one.

![Belge Secure promotional diagram or header](docs/images/encrypted-cycle-en.png)

## Use the same protection beyond Office files.

Choose Encryptor when you want the same local file protection beyond the Office document formats, or when someone only needs to decrypt a shared file. No Belge account or complete Office installation is required for this standalone task.

## Part of the Belge Secure family

Use Belge Secure Encryptor on its own or alongside the [Office workspace](https://github.com/OnayGencturk/belge-secure-office). Encryptor opens as a separate utility.

Office includes Encryptor as a required component; the standalone Encryptor installer is also available without the Office editors. When both are installed for the same Windows user, they use one shared Bsecure engine. Compatible engine updates serve both applications, and uninstalling one keeps the engine while another installed application still needs it.

## Before you rely on it

Current prepared Windows packages: **Office 0.4.56** and **Encryptor 0.1.10**, using the shared **Bsecure 0.2.3** engine. These are development builds; review important imported documents and exported results. Installers are distributed separately. This repository currently contains product information and images, not application source or installer downloads.

<details>
<summary>Scope, protection and compatibility</summary>

### How is the content protected?

The shared Bsecure engine derives a key with Scrypt and uses AES-256-GCM with STREAM to encrypt and authenticate segments. Fresh random values are generated for each encryption; the password itself is not stored in the header.

### What happens if the password is lost or the file changes?

There is no password recovery. Incorrect passwords, altered content or truncation are rejected. Keep a strong password and a separate backup. Some format metadata, such as type and length, remains visible.

### Are folders supported?

The current interface processes one file at a time, not a folder tree. An existing archive can be encrypted as a file. Supported storage and sufficient disk space are required; not every filesystem or network provider supports the protected publication mechanism.

### Is this the same limit as editing in Office?

No. Standalone encryption admits files up to 16 GiB. Office’s Bsecure document-saving workflow has its own 150 MiB plaintext-document limit. The stated maximum is an enforced limit, not a full-size performance-benchmark claim.

### Is this an independent security-audit claim?

No. Functional checks and the use of established cryptographic components do not constitute an independent audit of the application. File encryption does not protect an already-compromised computer or plaintext in an open application’s memory.

</details>

## Use and support

Free for personal, professional and internal business use. Covered original code may be inspected, modified and redistributed only under the licence: attribution and the free distribution chain must be preserved. Selling it, charging for access or incorporating covered code into a paid product or service is prohibited. See [LICENSE](LICENSE), the [English copy](licenses/LICENSE.en.txt) and the [governing Turkish text](licenses/LICENSE.tr.txt). Third-party components retain their own licence terms.

If this is the kind of software you want to see grow, you can buy me a coffee. Support is voluntary and never a condition of using the software.

[Buy me a coffee](https://buymeacoffee.com/onaygencturk)
