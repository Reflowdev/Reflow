# Reflow (formerly ShyFlow) — Privacy Policy / Политика конфиденциальности

_Last updated / Обновлено: 2026-12-20_

## English

Reflow (formerly ShyFlow) is an island for Windows. It runs entirely on your computer. **Reflow has no accounts, no analytics and no ads. It sends something to the developer only when you write to support yourself (see "Support chat" below).**

**What stays on your computer.** Settings, pocket files and notes, clipboard history, the card collection, listening statistics and lyrics cache are stored only in Reflow's own folder on your PC. You can delete them at any time (Settings → System → Reflow folder).

**What Reflow reads locally to work:** the track that is playing (Windows media controls), system volume and brightness, Windows notifications (to show them in the island), which apps use the microphone or camera, the active window title (for the "context" feature), the clipboard (for the pocket), and audio output levels (for the equalizer). None of this leaves your computer.

**When Reflow goes online, and what it sends:**
- **Song lyrics:** the track title and artist are sent to lyrics services (lrclib.net, lyrics.ovh, Genius and, if you turn it on, NetEase and Kugou) to find lyrics.
- **Lyrics and text translation:** if you turn it on, lyrics lines or the text you translate are sent to Google Translate; if it does not respond, to Microsoft Translator (edge.microsoft.com) or Yandex Translate (translate.yandex.net).
- **Weather:** your city is sent to open-meteo.com. If the city is empty, your approximate location is first looked up by IP address at ipwho.is.
- **Link previews:** if you turn it on, when you copy a link Reflow opens that page to read its title and icon (off by default; local addresses are never opened).
- **Updates:** the version from GitHub checks api.github.com (or github.com) for new releases and downloads them from github.com. The Microsoft Store version is updated by the Store.
- **Discord:** if you turn on "Show in Discord", the track you're listening to is shown in your Discord profile through the Discord app on your PC. If you also turn on the track cover, the track title and artist are sent to Apple's iTunes Search (itunes.apple.com) to find the cover.
- **Sharp covers:** if you turn it on, the track title and artist are sent to Apple's iTunes Search (itunes.apple.com) and Deezer (api.deezer.com) to find a larger version of the same cover (off by default).
- **Twitch streamer mode:** if you turn it on, Reflow reads the public chat of the channel you specify, anonymously.
- **File to phone by QR:** the file you choose is shared only on your local network, for 10 minutes, with a random token.
- **Media downloads by link:** if you use this window, the yt-dlp tool (and, if you choose, ffmpeg) is downloaded from github.com on first use, and the link you paste is opened on the site it points to. YouTube is not supported. yt-dlp updates itself from GitHub.
- **Image search:** when you search the area you outlined on the screen with Google Lens, that picture is uploaded to Google Lens through your browser.
- **Support chat:** when you write to support from Reflow, your message, the app version, your PC name and, if you enter it, your Telegram username are sent to the developer's support bot (a Cloudflare Worker on workers.dev), which forwards them to the developers in Telegram. Your copy of Reflow is identified by a random ID; while the support window is open and for two weeks after your last message, Reflow checks for replies, sending only this ID.

These services have their own privacy policies. Reflow sends them only what is listed above.

**Children.** Reflow is not directed at children and does not knowingly collect personal information from them.

**Contact.** Questions: open an issue at https://github.com/Reflowdev/Reflow or write to support from the app.

## Русский

Reflow (раньше ShyFlow) — остров для Windows. Он работает целиком на твоём компьютере. **У Reflow нет аккаунтов, аналитики и рекламы. Разработчику что-то уходит, только когда ты сам пишешь в поддержку (см. «Поддержка» ниже).**

**Что остаётся на компьютере.** Настройки, файлы и заметки кармана, история буфера, коллекция карточек, статистика прослушиваний и кэш текстов песен хранятся только в папке Reflow на твоём компьютере. Их можно удалить в любой момент (Настройки → Система → Папка Reflow).

**Что Reflow читает на компьютере, чтобы работать:** что сейчас играет (медиа-управление Windows), громкость и яркость, уведомления Windows (чтобы показать их в острове), какие программы используют микрофон и камеру, название активного окна (для функции «контекст»), буфер обмена (для кармана) и уровень звука (для эквалайзера). Ничего из этого не покидает компьютер.

**Когда Reflow выходит в интернет и что отправляет:**
- **Тексты песен:** название трека и исполнитель уходят в сервисы текстов (lrclib.net, lyrics.ovh, Genius и, если включить, NetEase и Kugou), чтобы найти слова.
- **Перевод:** если включить, строки песни или переводимый текст уходят в Google Translate, а если он не отвечает — в переводчик Microsoft (edge.microsoft.com) или Яндекс (translate.yandex.net).
- **Погода:** твой город уходит на open-meteo.com. Если город не указан, примерное место сначала определяется по IP-адресу через ipwho.is.
- **Превью ссылок:** если включить, при копировании ссылки Reflow открывает эту страницу, чтобы взять заголовок и значок (по умолчанию выключено; адреса в локальной сети не открываются).
- **Обновления:** версия с GitHub проверяет новые выпуски на api.github.com (или github.com) и скачивает их с github.com. Версию из Microsoft Store обновляет сам Store.
- **Discord:** если включить «Показывать в Discord», трек виден в твоём профиле Discord через приложение Discord на компьютере. Если включить ещё и «Обложку трека», название и исполнитель уходят в поиск iTunes от Apple (itunes.apple.com), чтобы найти обложку.
- **Чёткие обложки:** если включить, название и исполнитель уходят в поиск iTunes от Apple (itunes.apple.com) и в Deezer (api.deezer.com), чтобы найти ту же обложку в большом размере (по умолчанию выключено).
- **Режим стримера Twitch:** если включить, Reflow анонимно читает открытый чат указанного канала.
- **Файл на телефон по QR:** выбранный файл раздаётся только в твоей локальной сети, 10 минут, по случайному токену.
- **Загрузка медиа по ссылке:** если пользуешься этим окном, при первом запуске с github.com скачивается программа yt-dlp (и, по желанию, ffmpeg), а вставленная ссылка открывается на своём сайте. YouTube не поддерживается. yt-dlp обновляется с GitHub.
- **Поиск по картинке:** когда ищешь обведённый кусок экрана через Google Lens, эта картинка загружается в Google Lens через твой браузер.
- **Поддержка:** когда пишешь в поддержку из Reflow, твоё сообщение, версия программы, имя компьютера и, если укажешь, имя в Telegram уходят боту поддержки разработчика (Cloudflare Worker на workers.dev), а он пересылает их разработчикам в Telegram. Твоя копия Reflow опознаётся случайным id; пока открыто окно поддержки и две недели после твоего последнего сообщения Reflow проверяет ответы, отправляя только этот id.

У этих сервисов свои правила конфиденциальности. Reflow отправляет им только то, что перечислено выше.

**Дети.** Reflow не рассчитан на детей и сознательно не собирает их личные данные.

**Связь.** Вопросы: issue на https://github.com/Reflowdev/Reflow или в поддержку из программы.
