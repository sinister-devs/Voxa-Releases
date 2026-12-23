# Установка Voxa Dev 27.148

[Скачать Mac Dev beta](https://github.com/sinister-devs/Voxa-Releases/releases/download/v27.148-macos-dev-beta.1/Voxa-27.148-universal.dmg)

Требуется macOS 14 или новее. Один DMG поддерживает Apple Silicon и Intel. Это Dev-версия с личным OpenAI API-ключом и отдельной оплатой API. Для входа через аккаунт выберите [Voxa Prod](INSTALL-PROD.ru.md).

[Промпт для установки и обновления через Codex](INSTALL-PROMPT.ru.md)

При обновлении сначала завершите запись, сохраните черновики и закройте Voxa. Сделайте локальную резервную копию старого приложения, папки `~/Library/Application Support/Voxa` и настроек `com.voxa.app`. Срок хранения записей может привести к очистке старого аудио при запуске. Не удаляйте профиль и ключ из Связки ключей.

1. Сверьте SHA256 файла с SHA256SUMS.txt на [странице релиза](https://github.com/sinister-devs/Voxa-Releases/releases/tag/v27.148-macos-dev-beta.1).
2. Откройте DMG. При первой установке скопируйте приложение в Applications под именем Voxa Dev.app. При обновлении замените старую Dev в прежней папке. Не заменяйте Prod или более новую версию. Приложение называется Voxa Dev.
3. Запустите его из Applications и настройте API-ключ, микрофон, Accessibility и шорткаты.

Magic включается в Settings → Shortcuts → Magic Shortcut. Можно сказать команду и продолжить говорить либо просто диктовать без команды. Для перевода выбранного сообщения сначала выделите текст. Live Dictation включается отдельно и зависит от редактора. Готовый текст диктовки также попадает в буфер обмена.

Beta подписана Apple Development сертификатом; Developer ID и нотариализации нет. macOS может заблокировать первый запуск. После проверки источника и контрольной суммы разрешите запуск через System Settings → Privacy & Security → Open Anyway. Не выключайте Gatekeeper.

Приложение использует прежний идентификатор Mac beta. Вставка и обучение исправлениям зависят от того, как редактор раскрывает текст через Accessibility. Проверяйте полученный текст перед отправкой.

Ключ сохраняется в macOS Keychain. При запрошенной AI-обработке необходимые аудио и текст отправляются провайдеру. Не публикуйте ключи, личные тексты, историю или записи в GitHub. Для прежней Windows 0.2.1 beta см. [отдельную инструкцию](INSTALL-Windows.ru.md). Android-приложение пока отсутствует.

Архив Windows 0.2.1 без изменений — [установщик x64](https://github.com/sinister-devs/Voxa-Releases/releases/download/v0.2.1-windows-beta.1/Voxa-0.2.1-Windows-x64-Setup.exe) · [Portable ZIP](https://github.com/sinister-devs/Voxa-Releases/releases/download/v0.2.1-windows-beta.1/Voxa-0.2.1-Windows-x64-Portable.zip).
