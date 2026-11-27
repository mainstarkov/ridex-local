# RideX — локальный магазин велосипедов

Регистрация, вход, профиль и выход. Аккаунты сохраняются в SQLite,
пароли — PBKDF2-SHA256. Сайт доступен на ноутбуке и в его локальной сети.

## Скачать и запустить одной командой

Windows 10/11 x64 (Intel/AMD). Открой PowerShell и вставь строку целиком:

```powershell
$ErrorActionPreference='Stop'; $d=Join-Path ([Environment]::GetFolderPath('LocalApplicationData')) ('RideX-'+[guid]::NewGuid().ToString('N')); New-Item -ItemType Directory -Path $d | Out-Null; $z=Join-Path $d 'RideX.zip'; Invoke-WebRequest 'https://github.com/mainstarkov/ridex-local/releases/download/v1.0.0/RideX_Windows_LAN.zip' -OutFile $z -UseBasicParsing; Expand-Archive -LiteralPath $z -DestinationPath $d; Start-Process -FilePath (Join-Path $d 'RideX_Windows\START_RideX.bat') -WorkingDirectory (Join-Path $d 'RideX_Windows'); explorer.exe (Join-Path $d 'RideX_Windows')
```

Команда создаёт отдельную папку, скачивает готовый релиз и запускает сайт.
Проводник откроет папку проекта: сохрани её или создай ярлык на START_RideX.bat.
**Для последующих запусков используй этот файл**: повторное выполнение команды
скачивания создаст новую копию с отдельной базой аккаунтов.

Устанавливать Python/Node.js не нужно: Windows-архив включает переносимый Python.
Распакованный проект работает без интернета.
При запросе брандмауэра разреши доступ только к частным сетям.
На ноутбуке: http://localhost:8765. Для другого устройства в том же Wi-Fi
используй адрес, который выведет окно сервера. Оставь окно сервера открытым.

## Исходники

В репозитории нет Windows runtime и пользовательской базы данных.
Полный комплект для запуска находится в Releases. Для запуска из исходников
нужен Python 3.13+: `python server.py`. Проверка: `python tests/test_auth.py`.

Подробности и резервное копирование: README.txt.
Корзина и избранное сохраняются в браузере; заказы демонстрационные.
HTTP не шифруется: используй доверенную сеть и учебные пароли.
Для публикации в интернете требуется отдельная подготовка.

## Демо и адрес запуска

[Открыть GitHub Pages](https://mainstarkov.github.io/ridex-local/).

Откройте http://localhost:8765.

```sh
python server.py
```
