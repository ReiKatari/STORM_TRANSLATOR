<p align="center">
  <img src="logo.png" alt="STORM TRANSLATOR" width="128" height="128"/>
</p>

<h1 align="center">STORM TRANSLATOR</h1>

<p align="center">
  <img src="https://img.shields.io/badge/%D0%AF%D0%B7%D1%8B%D0%BA-Python-3b82f6?style=for-the-badge&logo=python&logoColor=white" alt="Язык Python"/>
  <img src="https://img.shields.io/badge/%D0%98%D0%BD%D1%82%D0%B5%D1%80%D1%84%D0%B5%D0%B9%D1%81-PyQt6_Fluent_UI-8b5cf6?style=for-the-badge" alt="Интерфейс PyQt6 Fluent UI"/>
  <img src="https://img.shields.io/badge/OCR-EasyOCR_%26_Tesseract-06b6d4?style=for-the-badge" alt="OCR EasyOCR & Tesseract"/>
  <img src="https://img.shields.io/badge/%D0%9A%D0%BE%D0%BC%D0%BF%D1%8C%D1%8E%D1%82%D0%B5%D1%80%D0%BD%D0%BE%D0%B5_%D0%B7%D1%80%D0%B5%D0%BD%D0%B8%D0%B5-OpenCV_%26_MSS-10b981?style=for-the-badge" alt="Компьютерное зрение OpenCV & MSS"/>
  <img src="https://img.shields.io/badge/%D0%9F%D0%B5%D1%80%D0%B5%D0%B2%D0%BE%D0%B4%D1%87%D0%B8%D0%BA%D0%B8-deep--translator_%26_translators-f59e0b?style=for-the-badge" alt="Переводчики deep-translator & translators"/>
  <img src="https://img.shields.io/badge/%D0%9F%D0%BB%D0%B0%D1%82%D1%84%D0%BE%D1%80%D0%BC%D0%B0-Windows_10_%2F_11-6366f1?style=for-the-badge" alt="Платформа Windows 10 / 11"/>
  <img src="https://img.shields.io/badge/%D0%AD%D0%BA%D0%BE%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-STORM_SOFT-ec4899?style=for-the-badge" alt="Экосистема STORM SOFT"/>
</p>

## Описание

**STORM TRANSLATOR** - специализированное настольное приложение на Python и PyQt6 для перевода субтитров, скриптов видеоигр, строковых ресурсов, файлов локализации и текста с экрана в реальном времени. Проект объединяет модули захвата области экрана через MSS, предобработки кадров на базе OpenCV, Pillow и NumPy, распознавания символов с помощью EasyOCR и Tesseract OCR, а также многопровайдерный машинный перевод через deep-translator и translators, дополняя их инструментами пакетной обработки и поддержки пользовательских глоссариев.

## Происхождение и форки

**Оригинальная разработка STORM SOFT**: проект **STORM TRANSLATOR** создается с нуля как самостоятельное приложение на Python в составе экосистемы **STORM SOFT** для задач локализации и экранного OCR-перевода.

## Описание технологического стека

- **Язык программирования**: Python (модульная структура: `stormtranslator.py`, каталоги `core`, `ui`, `resources`, `Sources`).
- **Графический интерфейс**: PyQt6 и PyQt6-Fluent-Widgets с конфигурацией приложения в `settings.json`.
- **Захват и обработка изображений**: MSS для захвата экрана, OpenCV, Pillow и NumPy для подготовки кадров.
- **Оптическое распознавание текста (OCR)**: EasyOCR и pytesseract (Tesseract OCR).
- **Движки перевода**: `deep-translator` и `translators` для доступа к нескольким сервисам машинного перевода.
- **Форматы файлов**: субтитры SRT и ASS, а также строковые ресурсы JSON, PO/POT, CSV, XML и INI.

## Ключевые возможности

- **Экранный захват и двойной OCR**: быстрый захват выбранной области экрана с помощью MSS, предобработка изображений через OpenCV, Pillow и NumPy и распознавание текста движками EasyOCR и Tesseract OCR.
- **Многопровайдерный перевод**: подключение нескольких движков онлайн-перевода через библиотеки deep-translator и translators для гибкого выбора качества и языковых пар.
- **Двухоконный редактор строк**: синхронный просмотр оригинала и перевода с контролем спецсимволов, переменных и тегов форматирования.
- **Пользовательские глоссарии**: автоматическая подстановка фиксированных терминов, названий и имен собственных для сохранения единого стиля локализации.
- **Пакетная обработка ресурсов**: перевод субтитров, игровых скриптов и массивов локализационных файлов с сохранением исходной структуры разметки.
- **Современный Fluent-интерфейс**: нативное окно на базе PyQt6 и PyQt6-Fluent-Widgets с гибкой конфигурацией параметров в `settings.json`.

## Поддерживаемые платформы и форматы

- **Операционные системы**: Windows 10, Windows 11 (x64, ARM64).
- **Окружение запуска**: интерпретатор Python с установленным пакетом зависимостей из `requirements.txt` и системным движком Tesseract OCR для режима `pytesseract`.

## Установка и запуск

- **Готовые сборки (Releases)**: скачайте инсталлятор `STORM_TRANSLATOR_Setup.exe` или портативный архив `STORM_TRANSLATOR_Portable.zip` со страницы релизов на GitHub, установите или распакуйте и запустите приложение.
- **Запуск из исходного кода**: клонируйте репозиторий, установите зависимости командой `pip install -r requirements.txt` и убедитесь, что в системе доступен бинарный пакет Tesseract OCR при использовании `pytesseract`.
- **Старт приложения**: запустите главный модуль `python stormtranslator.py` из корневого каталога проекта; пользовательские настройки сохраняются в `settings.json`.

## Благодарности

- **Программы и утилиты**: Tesseract OCR для оптического распознавания печатного и экранного текста, а также инструментарий сообщества игровых переводчиков и локализаторов.
- **Технологии и библиотеки**: Python, PyQt6 и PyQt6-Fluent-Widgets для интерфейса, OpenCV, Pillow и NumPy для обработки изображений, EasyOCR, pytesseract и MSS для захвата экрана и OCR, deep-translator и translators для машинного перевода.
- **Форматы и сервисы**: стандарты локализации GNU gettext (PO/POT), форматы субтитров SRT/ASS, структурированные ресурсы JSON, CSV, XML, INI и поддерживаемые онлайн-сервисы перевода.
- **Дизайн-система и экосистема**: единая визуальная архитектура и стандарты приложений STORM SOFT.

## Локализация и описание на 16 языках

<details>
<summary><strong>Deutsch</strong></summary>

<div>

**Python- und PyQt6-Desktop-Werkzeug zur Uebersetzung von Untertiteln, Spielskripten, Lokalisierungsdateien und Bildschirmtexten per OCR.**

- Schnelle Bildschirmbereichserfassung mit MSS sowie Bildvorverarbeitung ueber OpenCV, Pillow und NumPy.
- Duale Texterkennung per OCR mit EasyOCR und Tesseract OCR fuer Spieltext und Oberflaechen.
- Flexible Uebersetzung ueber mehrere Dienste durch deep-translator und translators.
- Zweispaltiger Zeileneditor, benutzerdefinierte Glossare und Stapelverarbeitung fuer Untertitel und Lokalisierungsdateien.
- Moderne Desktop-Oberflaeche auf Basis von PyQt6 und PyQt6-Fluent-Widgets mit settings.json.

Laden Sie Setup.exe oder Portable.zip aus den GitHub Releases herunter oder installieren Sie requirements.txt per pip und starten Sie stormtranslator.py.

</div>

</details>

<details>
<summary><strong>English</strong></summary>

<div>

**Python and PyQt6 desktop translator for subtitles, game scripts, localization files, and real-time screen OCR text.**

- Fast screen-region capture via MSS combined with OpenCV, Pillow, and NumPy image preprocessing.
- Dual OCR text recognition powered by EasyOCR and Tesseract OCR for on-screen and game UI text.
- Multi-provider translation backends integrated through deep-translator and translators.
- Dual-pane line editor, custom terminology glossaries, and batch translation for subtitles and localization files.
- Native Fluent desktop interface built with PyQt6 and PyQt6-Fluent-Widgets with settings stored in settings.json.

Download Setup.exe or Portable.zip from GitHub Releases, or run pip install -r requirements.txt and launch python stormtranslator.py.

</div>

</details>

<details>
<summary><strong>Español</strong></summary>

<div>

**Herramienta de escritorio en Python y PyQt6 para traducir subtitulos, guiones de videojuegos, archivos de localizacion y texto OCR en pantalla.**

- Captura rapida de pantalla con MSS y preprocesamiento de imagen mediante OpenCV, Pillow y NumPy.
- Reconocimiento optico dual (OCR) con EasyOCR y Tesseract OCR para texto en pantalla y videojuegos.
- Traduccion multiproveedor integrada con deep-translator y translators.
- Editor de doble panel, glosarios de terminos personalizados y procesamiento por lotes para subtitulos y recursos.
- Interfaz Fluent nativa en PyQt6 y PyQt6-Fluent-Widgets con configuracion en settings.json.

Descarga Setup.exe o Portable.zip desde GitHub Releases, o ejecuta pip install -r requirements.txt e inicia python stormtranslator.py.

</div>

</details>

<details>
<summary><strong>Français</strong></summary>

<div>

**Outil bureautique Python et PyQt6 pour traduire sous-titres, scripts de jeux, fichiers de localisation et texte capture par OCR.**

- Capture rapide de zone d'ecran via MSS avec pretraitement d'image par OpenCV, Pillow et NumPy.
- Double reconnaissance optique de caracteres (OCR) avec EasyOCR et Tesseract OCR.
- Traduction multi-fournisseurs assuree par deep-translator et translators.
- Editeur a double volet, glossaires personnalises et traitement par lots pour sous-titres et fichiers de localisation.
- Interface Fluent native sous PyQt6 et PyQt6-Fluent-Widgets avec configuration dans settings.json.

Telechargez Setup.exe ou Portable.zip depuis GitHub Releases, ou executez pip install -r requirements.txt puis python stormtranslator.py.

</div>

</details>

<details>
<summary><strong>Italiano</strong></summary>

<div>

**Strumento desktop in Python e PyQt6 per tradurre sottotitoli, script di videogiochi, file di localizzazione e testo OCR su schermo.**

- Acquisizione rapida dello schermo con MSS e pre-elaborazione delle immagini tramite OpenCV, Pillow e NumPy.
- Doppio motore OCR con EasyOCR e Tesseract OCR per il testo su schermo e nelle interfacce di gioco.
- Traduzione multi-provider integrata tramite deep-translator e translators.
- Editor a doppio pannello, glossari terminologici personalizzati ed elaborazione batch per sottotitoli e file di localizzazione.
- Interfaccia Fluent nativa realizzata con PyQt6 e PyQt6-Fluent-Widgets e configurazione in settings.json.

Scarica Setup.exe o Portable.zip da GitHub Releases, oppure esegui pip install -r requirements.txt e avvia python stormtranslator.py.

</div>

</details>

<details>
<summary><strong>Português (Brasil)</strong></summary>

<div>

**Aplicativo desktop em Python e PyQt6 para traduzir legendas, scripts de jogos, arquivos de localizacao e texto OCR na tela.**

- Captura rapida de area de tela com MSS e pre-processamento de imagem via OpenCV, Pillow e NumPy.
- Reconhecimento optico duplo (OCR) com EasyOCR e Tesseract OCR para textos na tela e jogos.
- Traducao multi-provedor integrada por meio de deep-translator e translators.
- Editor em painel duplo, glossarios personalizados e processamento em lote para legendas e arquivos de localizacao.
- Interface Fluent nativa com PyQt6 e PyQt6-Fluent-Widgets e configuracoes salvas em settings.json.

Baixe Setup.exe ou Portable.zip em GitHub Releases, ou execute pip install -r requirements.txt e inicie python stormtranslator.py.

</div>

</details>

<details>
<summary><strong>Tiếng Việt</strong></summary>

<div>

**Cong cu desktop bang Python va PyQt6 de dich phu de, kich ban tro choi, tep ban dia hoa va van ban OCR tren man hinh.**

- Chup nhanh vung man hinh bang MSS va tien xu ly anh voi OpenCV, Pillow va NumPy.
- Nhan dang ky tu quang hoc kep (OCR) bang EasyOCR va Tesseract OCR cho van ban tren man hinh va tro choi.
- Ho tro da nha cung cap dich thuat thong qua deep-translator va translators.
- Trinh chinh sua hai khung, tu dien thuat ngu tuy chinh va xu ly hang loat cho phu de va tep ban dia hoa.
- Giao dien Fluent hien dai tren nen PyQt6 va PyQt6-Fluent-Widgets voi cau hinh luu trong settings.json.

Tai Setup.exe hoac Portable.zip tu GitHub Releases, hoac chay pip install -r requirements.txt roi khoi dong python stormtranslator.py.

</div>

</details>

<details>
<summary><strong>Беларуская</strong></summary>

<div>

**Праграма на Python і PyQt6 для перакладу субцітраў, гульнявых скрыптоў, файлаў лакалізацыі і экраннага тэксту праз OCR.**

- Хуткі захоп вобласці экрана праз MSS і папярэдняя апрацоўка кадраў з дапамогай OpenCV, Pillow і NumPy.
- Двайное распазнаванне тэксту (OCR) на базе рухавікоў EasyOCR і Tesseract OCR.
- Шматправайдэрны машынны пераклад праз бібліятэкі deep-translator і translators.
- Двухаконны рэдактар радкоў, карыстальніцкія гласарыі тэрмінаў і пакетны пераклад субцітраў і гульнявых рэсурсаў.
- Сучасны інтэрфейс Fluent на базе PyQt6 і PyQt6-Fluent-Widgets з канфігурацыяй у settings.json.

Спампуйце Setup.exe або Portable.zip з Releases на GitHub, альбо ўсталюйце залежнасці праз pip install -r requirements.txt і запусціце python stormtranslator.py.

</div>

</details>

<details>
<summary><strong>Русский</strong></summary>

<div>

**Инструмент на Python и PyQt6 для перевода субтитров, скриптов видеоигр, файлов локализации и экранного текста через OCR.**

- Быстрый захват области экрана через MSS с предобработкой изображений на базе OpenCV, Pillow и NumPy.
- Двойное оптическое распознавание текста (OCR) на движках EasyOCR и Tesseract OCR.
- Гибкий выбор провайдеров машинного перевода через библиотеки deep-translator и translators.
- Двухоконный редактор строк, пользовательские глоссарии и пакетная обработка субтитров и файлов локализации.
- Нативный интерфейс Fluent на PyQt6 и PyQt6-Fluent-Widgets с хранением параметров в settings.json.

Скачайте Setup.exe или Portable.zip из GitHub Releases, либо установите зависимости через pip install -r requirements.txt и запустите python stormtranslator.py.

</div>

</details>

<details>
<summary><strong>Українська</strong></summary>

<div>

**Інструмент на Python і PyQt6 для перекладу субтитрів, ігрових скриптів, файлів локалізації та екранного тексту через OCR.**

- Швидке захоплення ділянки екрана через MSS із попередньою обробкою зображень на базі OpenCV, Pillow і NumPy.
- Подвійне оптичне розпізнавання тексту (OCR) на рушіях EasyOCR і Tesseract OCR.
- Гнучкий вибір сервісів машинного перекладу через бібліотеки deep-translator і translators.
- Двовіконний редактор рядків, користувацькі глосарії термінів і пакетна обробка субтитрів та файлів локалізації.
- Сучасний інтерфейс Fluent на базі PyQt6 і PyQt6-Fluent-Widgets зі збереженням налаштувань у settings.json.

Завантажте Setup.exe або Portable.zip із GitHub Releases, або встановіть залежності через pip install -r requirements.txt і запустіть python stormtranslator.py.

</div>

</details>

<details>
<summary><strong>اردو</strong></summary>

<div dir="rtl">

**سب ٹائٹلز، گیم اسکرپٹس، لوکلائزیشن فائلوں اور اسکرین OCR متن کے ترجمے کے لیے Python اور PyQt6 پر مبنی ڈیسک ٹاپ ٹول۔**

- MSS کے ذریعے تیز اسکرین کیپچر اور OpenCV، Pillow اور NumPy کی مدد سے تصویر کی پری پروسیسنگ۔
- EasyOCR اور Tesseract OCR انجنوں کے ساتھ دوہرا آپٹیکل کریکٹر ریکگنیشن (OCR)۔
- deep-translator اور translators لائبریریوں کے ذریعے متعدد ترجمہ انجنوں کی سہولت۔
- سب ٹائٹلز، گیم اسکرپٹس اور لوکلائزیشن فائلوں کے لیے دو پین والا ایڈیٹر، کسٹم لغات اور بیچ پروسیسنگ۔
- PyQt6 اور PyQt6-Fluent-Widgets پر مبنی جدید Fluent ڈیسک ٹاپ انٹرفیس اور settings.json کنفیگریشن۔

GitHub Releases سے Setup.exe یا Portable.zip ڈاؤن لوڈ کریں، یا pip install -r requirements.txt چلا کر python stormtranslator.py شروع کریں۔

</div>

</details>

<details>
<summary><strong>العربية</strong></summary>

<div dir="rtl">

**أداة سطح مكتب بلغة Python وPyQt6 لترجمة النصوص والترجمات والملفات النصية للألعاب والتعرف الضوئي على الشاشة.**

- التقاط سريع للشاشة عبر MSS ومعالجة مسبقة للصور باستخدام OpenCV وPillow وNumPy.
- التعرف الضوئي المزدوج على النصوص عبر محركي EasyOCR وTesseract OCR.
- ترجمة متعددة المحركات عبر مكتبتي deep-translator وtranslators لدعم أزواج لغوية واسعة.
- محرر نصوص مزدوج العرض مع قواميس مصطلحات مخصصة ومعالجة دفعية لملفات الترجمة والترجمات النصية.
- واجهة مكتبية حديثة مبنية على PyQt6 وPyQt6-Fluent-Widgets مع حفظ الإعدادات في settings.json.

قم بتنزيل حزمة Setup.exe أو Portable.zip من صفحة الإصدارات، أو ثبّت الحزم عبر pip install -r requirements.txt وشغّل stormtranslator.py.

</div>

</details>

<details>
<summary><strong>हिन्दी</strong></summary>

<div>

**सबटाइटल, गेम स्क्रिप्ट, लोकलाइज़ेशन फ़ाइलों और स्क्रीन OCR टेक्स्ट के अनुवाद के लिए Python और PyQt6 आधारित डेस्कटॉप टूल।**

- MSS के साथ तेज़ स्क्रीन कैप्चर और OpenCV, Pillow तथा NumPy द्वारा इमेज प्री-प्रोसेसिंग।
- EasyOCR और Tesseract OCR इंजन के साथ ड्यूल ऑप्टिकल कैरेक्टर रिकग्निशन (OCR)।
- deep-translator और translators लाइब्रेरी के माध्यम से मल्टी-इंजन अनुवाद सहायता।
- सबटाइटल, गेम स्क्रिप्ट और लोकलाइज़ेशन फ़ाइलों के लिए ड्यूल-पेन एडिटर, कस्टम ग्लॉसरी और बैच प्रोसेसिंग।
- PyQt6 और PyQt6-Fluent-Widgets पर आधारित आधुनिक Fluent डेस्कटॉप इंटरफ़ेस और settings.json कॉन्फ़िगरेशन।

GitHub Releases से Setup.exe या Portable.zip डाउनलोड करें, या pip install -r requirements.txt चलाकर python stormtranslator.py शुरू करें।

</div>

</details>

<details>
<summary><strong>বাংলা</strong></summary>

<div>

**সাবটাইটেল, গেম স্ক্রিপ্ট, লোকালাইজেশন ফাইল এবং স্ক্রিন OCR টেক্সট অনুবাদের জন্য Python ও PyQt6 ভিত্তিক ডেস্কটপ টুল।**

- MSS ব্যবহার করে দ্রুত স্ক্রিন ক্যাপচার এবং OpenCV, Pillow ও NumPy দিয়ে ছবির প্রি-প্রসেসিং।
- EasyOCR এবং Tesseract OCR ইঞ্জিনের মাধ্যমে দ্বৈত টেক্সট রিকগনিশন (OCR)।
- deep-translator ও translators লাইব্রেরির মাধ্যমে একাধিক অনলাইন অনুবাদ ইঞ্জিনের সহায়তা।
- সাবটাইটেল, গেম স্ক্রিপ্ট ও লোকালাইজেশন ফাইলের জন্য ডুয়াল-পেন এডিটর, কাস্টম গ্লসারি ও ব্যাচ প্রসেসিং।
- PyQt6 এবং PyQt6-Fluent-Widgets ভিত্তিক আধুনিক ফ্লুয়েন্ট ডেস্কটপ ইন্টারফেস ও settings.json কনফিগারেশন।

Releases থেকে Setup.exe বা Portable.zip ডাউনলোড করুন, অথবা pip install -r requirements.txt চালিয়ে python stormtranslator.py দিয়ে শুরু করুন।

</div>

</details>

<details>
<summary><strong>日本語</strong></summary>

<div>

**字幕、ゲームスクリプト、ローカライズファイル、画面 OCR テキストを翻訳するための Python・PyQt6 製デスクトップツール。**

- MSS による高速な画面キャプチャと OpenCV、Pillow、NumPy を用いた画像前処理に対応。
- EasyOCR と Tesseract OCR の2つのエンジンによる高精度な画面テキスト認識 (OCR)。
- deep-translator と translators を統合したマルチプロバイダ対応の機械翻訳。
- 2ペイン文字列エディタ、用語集グロッサリ、字幕およびローカライズファイルの一括翻訳機能を搭載。
- PyQt6 と PyQt6-Fluent-Widgets によるネイティブ Fluent UI と settings.json による設定管理。

GitHub Releases から Setup.exe または Portable.zip を取得するか、pip install -r requirements.txt を実行後に python stormtranslator.py を起動します。

</div>

</details>

<details>
<summary><strong>简体中文</strong></summary>

<div>

**基于 Python 与 PyQt6 的桌面翻译工具，支持字幕、游戏脚本、本地化文件及屏幕 OCR 文本翻译。**

- 基于 MSS 的快速屏幕区域捕获，并结合 OpenCV、Pillow 与 NumPy 进行图像预处理。
- 集成 EasyOCR 与 Tesseract OCR 双引擎，实现屏幕与游戏界面文字的光学字符识别。
- 通过 deep-translator 与 translators 接入多引擎机器翻译服务。
- 提供双栏对照编辑器、自定义术语表以及面向字幕与本地化文件的批量翻译处理。
- 基于 PyQt6 与 PyQt6-Fluent-Widgets 构建现代化 Fluent 桌面界面，并在 settings.json 中保存配置。

从 GitHub Releases 下载 Setup.exe 或 Portable.zip，或执行 pip install -r requirements.txt 后运行 python stormtranslator.py。

</div>

</details>
