---
description: "Файл-задание для второй половины установки: агент сам записывает на сервер ключ модели и токен бота, поднимает Telegram и проверяет. Перетащить в OpenCode, дописать сообщение бота тренинга с ключом, токен бота и свой Telegram-ID."
---
# Задание агенту: доведи Hermes на сервере до работающего бота

Агент, это задание от меня, владельца сервера. Прочитай целиком и сразу начинай.

## Правило изменилось 12.10

- Старое правило «ключи и токены участник вставляет руками через nano» отменено для любых ключей: модели, бота, Groq, Exa и других. Ключи я даю тебе в этом сообщении, как раньше пароль root. Записываешь их на сервер сам. Общий принцип - https://raw.githubusercontent.com/altbar/jarvis/main/AGENTS.md, раздел 6.
- Свежие правила: https://raw.githubusercontent.com/altbar/jarvis/main/ustanovka/hermes-na-vps.md (шаги 3, 4, 6) и https://raw.githubusercontent.com/altbar/jarvis/main/ustanovka/server-dostup.md. Читал их раньше в этом разговоре - перечитай, они обновлены. Локальная копия базы у меня на диске могла устареть.
- Значения ключа и токена не повторяй в ответах и не пиши в файлы волта. `~/.hermes/.env` целиком не выводи. Токен бота я перевыпущу завтра на аудите.
- Интерактивное не запускай: мастер `hermes setup`, `hermes setup gateway`, nano и чат `hermes` ждут клавиатуру, а окна для ввода у тебя нет. Только команды ниже.

## Что сделать

На сервер ходи как раньше - по ключу, пользователем `agent` (алиас `ssh jarvis`, если он есть). Перед каждым шагом - одна фраза: что делаешь и зачем.

1. Проверь, что Hermes стоит: `hermes --version`. Нет - поставь по шагу 2 урока, сначала `sudo apt-get install -y git libatomic1 ffmpeg ripgrep`.
2. Модель и ключ - эти команды, с моим ключом и моделью из сообщения бота вместо `МОЙ_КЛЮЧ` и `МОЯ_МОДЕЛЬ` (вида `seat07`):
   ```
   hermes config set LLM_GATEWAY_KEY МОЙ_КЛЮЧ
   hermes config set providers.gateway.api https://llm.tardigradesync.com/v1
   hermes config set providers.gateway.key_env LLM_GATEWAY_KEY
   hermes config set model.provider gateway
   hermes config set model.default МОЯ_МОДЕЛЬ
   hermes config set tts.provider edge
   hermes config set onboarding.profile_build off
   hermes config set timezone Asia/Novosibirsk
   hermes config set stt.language ru
   hermes tools disable computer_use
   hermes tools disable --platform telegram computer_use
   chmod 600 ~/.hermes/.env
   ```
   Часовой пояс - моего города (Москва - `Europe/Moscow`), без него «в 9:00» значит 9:00 по часам сервера. Экрана на сервере нет, поэтому управление экраном выключаем: в Гермесе 1.0 оно включено по умолчанию.
   Раньше ставил `model.provider custom`, `custom_providers` или другой адрес - эти команды всё исправят. Имя переменной `LLM_GATEWAY_KEY` не меняй.
3. Проверь модель: `hermes -z "привет, какая у тебя модель?"`. Ответил - дальше. Ошибка - покажи текст и чини, к боту не переходи.
4. Telegram - с моим токеном и ID:
   ```
   hermes config set TELEGRAM_BOT_TOKEN МОЙ_ТОКЕН
   hermes config set TELEGRAM_ALLOWED_USERS МОЙ_ID
   hermes config set TELEGRAM_HOME_CHANNEL МОЙ_ID
   sed -i '/^HERMES_ALLOWED_USERS=/d' ~/.hermes/.env
   sudo loginctl enable-linger agent
   hermes gateway install --start-now --start-on-login
   systemctl --user is-active hermes-gateway
   grep -i telegram ~/.hermes/logs/gateway.log | tail -3
   ```
   Должно быть `active` и строка `Connected to Telegram (polling mode)`. `token … was rejected` - токен вставлен не целиком.
   Список разрешённых - только `TELEGRAM_ALLOWED_USERS`. Под другим именем Hermes его не читает, и бот открыт всем. Проверка: `grep -c '^TELEGRAM_ALLOWED_USERS=.' ~/.hermes/.env` даёт 1.
   Служба должна быть одна. Уже стоит системная (`systemctl status hermes-gateway`) - пользовательскую не ставь, сделай `hermes gateway restart`.
5. Попроси меня написать боту «привет» с телефона. Ответил - `sudo reboot`, через минуту я снова пишу боту. Ответил после перезагрузки - готово.
6. Дальше по уроку - волт (шаг 5), личность (шаг 7), задача по расписанию (шаг 8), когда я скажу.

## Мои данные

Сообщение бота тренинга с ключом (`sk-…`), адресом и моделью, токен бота от @BotFather и мой числовой Telegram-ID - в этом же сообщении, ниже. Чего-то не хватает - спроси одним сообщением.

Начинай с шага 1.
