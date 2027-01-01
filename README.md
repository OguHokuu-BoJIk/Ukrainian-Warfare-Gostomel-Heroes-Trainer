<p align="center"><img src="images/cover.jpg" alt="Ukrainian Warfare: Gostomel Heroes Trainer 1.0" width="900"></p>

# Трейнер и спаунер для «Гостомельских богатырей»

[Русский](#русский) · [English](#english) · [Скачать / Download](../../releases/latest) · [Лицензия / Licence](LICENSE.md)

## Русский

Программа для одиночных миссий Ukrainian Warfare: Gostomel Heroes. Четыре режима для ваших юнитов и создание пехоты, техники и вертолётов прямо во время миссии.

**Нужно:** Windows 10 или 11, версия игры из Steam. Проверено на сборке Steam 25955358. Если игра обновилась и версия не подходит, трейнер сообщит об этом, а режимы не включатся.

### Возможности

- **Бессмертие:** ваша пехота и техника не получают урон.
- **Бесконечная мораль:** она не падает ниже полной, новые подавление и паника не начинаются.
- **Бесконечная выносливость.**
- **Бесконечная амуниция:** запас пополняется до полного, перезарядка остаётся.
- **Режимы включаются и выключаются во время миссии** клавишами или галочками и действуют только на юниты игрока.
- **Спаунер:** 208 строк в списке, в том числе 35 вариантов с другим вооружением, снаряжением или защитой. Можно создать от 1 до 10 юнитов за раз.
- **Поиск, выбор стороны и типа, избранное**, перекрестие и название юнита поверх игры.

### Как установить и запустить

1. Закройте игру и сделайте копию сохранений.
2. Скачайте `Ukrainian_Warfare_Gostomel_Heroes_Trainer_1.0.zip` в разделе [Releases](../../releases/latest).
3. Распакуйте папки `data` и `Trainer` в папку игры, туда, где лежит папка `bin`. Если у вас уже есть `data\frontedge_data\basis\userexec.lua` от другого мода, сначала сохраните его копию: он будет заменён.
4. Запустите `Trainer\GostomelTrainer.exe` и игру в любом порядке. Дождитесь зелёной надписи «Игра подключена».
5. В миссии включите NumLock и нажимайте клавиши. Не закрывайте трейнер во время игры: при закрытии режимы выключаются.

| Клавиша | Действие |
|---|---|
| Num 1 | Бессмертие |
| Num 2 | Бесконечная мораль |
| Num 3 | Бесконечная выносливость |
| Num 4 | Бесконечная амуниция |
| Insert | Создать выбранный юнит |
| PageUp / PageDown | Предыдущий / следующий юнит |
| Home | Открыть окно трейнера |

**Удаление:** закройте игру, удалите папку `Trainer` и файлы `mod_spawner.lua`, `spawner_cmd.lua`, `userexec.lua` из `data\frontedge_data\basis`.

### Важно знать

- Только для одиночной игры.
- Режимы меняют память запущенной игры. Файлы в папке `bin` не изменяются.
- У файла нет цифровой подписи, поэтому Windows может предупредить о неизвестном издателе. Трейнер меняет память игры, и антивирус может принять это за угрозу. Контрольная сумма SHA-256 указана на странице выпуска.
- Бессмертие отменяет урон, но не гибель по сценарию миссии.
- Перекрестие не видно в полноэкранном режиме. Включите режим окна или окна без рамки. Клавиши работают и без него.
- Проверено на одном компьютере в кампании и в одной миссии дополнения «Неоконченное сражение». Другие карты дополнения и вооружение большинства вариантов пехоты не проверялись.

## English

A trainer and unit spawner for single player missions in Ukrainian Warfare: Gostomel Heroes. Four toggles for your own units, plus infantry, vehicles and helicopters created on the spot during a mission.

**The interface is in Russian only.** A translation of the buttons is given below.

**Requirements:** Windows 10 or 11 and the Steam version of the game. Tested with Steam build 25955358. If the game has been updated and the version is not supported, the trainer tells you so and the toggles stay off.

### Features

- **Immortality:** your infantry and vehicles take no damage.
- **Unlimited morale:** it stays at full, and no new suppression or panic starts.
- **Unlimited stamina.**
- **Unlimited ammo:** supplies are refilled; you still reload.
- **Toggles work during a mission**, by hotkey or checkbox, and affect the player's units only.
- **Spawner:** 208 list entries, including 35 variants with different weapons, equipment or protection. Create 1 to 10 units at a time.
- **Search, side and type filters, favourites**, and an on-screen crosshair with the unit name.

### How to install and run

1. Close the game and back up your saves.
2. Download `Ukrainian_Warfare_Gostomel_Heroes_Trainer_1.0.zip` from [Releases](../../releases/latest).
3. Unpack the `data` and `Trainer` folders into the game folder, next to the `bin` folder. If another mod already added `data\frontedge_data\basis\userexec.lua`, back it up first, because it will be replaced.
4. Run `Trainer\GostomelTrainer.exe` and the game in any order. Wait for the green text «Игра подключена» ("Game connected").
5. In a mission, turn NumLock on and use the hotkeys. Keep the trainer open while you play: closing it turns the toggles off.

### Buttons and keys

| In the trainer | Meaning | Key |
|---|---|---|
| Бессмертие | Immortality: your infantry and vehicles take no damage | Num 1 |
| Бесконечная мораль | Morale stays at full | Num 2 |
| Бесконечная выносливость | Unlimited stamina | Num 3 |
| Бесконечная амуниция | Unlimited ammo; you still reload | Num 4 |
| Создать юнит | Create the selected unit | Insert |
|  | Previous / next unit in the list | PageUp / PageDown |
|  | Open the trainer window | Home |
| Поиск / Сторона / Тип | Search / Side / Type |  |
| Количество | Number of units, 1 to 10 |  |
| Место | Where to create: «В центре экрана» is the centre of the screen, «Рядом с выбранным юнитом» is next to the selected unit |  |
| Поворот / Поправка высоты | Rotation / Height correction |  |
| В избранное / Только избранное | Add to favourites / Favourites only |  |
| Показывать перекрестие… | Show the crosshair and unit name over the game |  |

**To remove it:** close the game, delete the `Trainer` folder and the files `mod_spawner.lua`, `spawner_cmd.lua` and `userexec.lua` from `data\frontedge_data\basis`.

### Good to know

- Single player only.
- The toggles change the memory of the running game. Files in the `bin` folder are not modified.
- The file is not digitally signed, so Windows may warn about an unknown publisher. The trainer edits game memory, which an antivirus may flag. The SHA-256 checksum is on the release page.
- Immortality stops damage, but not deaths scripted in a mission.
- The crosshair is not visible in exclusive full screen mode. Use windowed or borderless mode. The hotkeys work without it.
- Tested on one PC in the campaign and in one mission of the Battle Unfinished DLC. Other DLC maps and the weapons of most infantry variants have not been tested.

## Снимки / Screenshots

| | |
|---|---|
| ![Режимы в бою / Toggles in battle](images/modes-in-battle.jpg) | ![Группа юнитов / Group spawn](images/spawn-group.jpg) |

![Окно трейнера / Trainer window](images/main-window.png)

## Автор и права / Author and rights

Автор / Author: **OguHokuu BoJIk**. Код, значок и тексты созданы с помощью ИИ (Perplexity Computer) по заданию автора. The code, icon and texts were generated with AI (Perplexity Computer) to the author's specification.

Бесплатно для личного использования. Коммерческое использование и изменение без письменного разрешения автора запрещены. Free for personal use. Commercial use and modification without the author's written permission are prohibited. [Полный текст / Full text](LICENSE.md)

Неофициальная программа, не связана с Cats Who Play. Unofficial; not affiliated with Cats Who Play.
