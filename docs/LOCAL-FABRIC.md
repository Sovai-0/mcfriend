# Боря 1.0.1-local

Основа — [norwenkenji/mcfriend](https://github.com/norwenkenji/mcfriend/tree/d0dff76). Поведение оригинала можно сверить с [runtime-git/borya](https://github.com/runtime-git/borya/tree/ae34d74).

Идея примирения взята из [ReunionMemory.gift в Borya Reborn](https://github.com/MrGlany/myfriend-Borya-reborn/blob/9072e0f/src/net/donila/friend/entity/ReunionMemory.java). Здесь она привязана к конкретному игроку, на которого Боря дуется.

## Сборка из корня репозитория в PowerShell

```powershell
cd loaders/fabric-1.21.1
.\gradlew.bat build
```

Для Minecraft 1.21.1 нужны Java 21, Fabric Loader 0.16.14 и Fabric API 0.116.15+1.21.1.
В отдельный тестовый профиль положи Fabric API и `build/libs/mcfriend-1.0.1-local.jar`. Должна быть только одна версия Бори. Используй новый мир или копию сохранения.

## Проверка в игре

1. Столкни Борю в воду и дождись, когда он выберется и обидится.
2. Дай ему обычный предмет. Реакции примирения быть не должно.
3. Дай яблоко или одуванчик. При получении Боря скажет «Ладно… Я уже меньше злюсь». Остаток минуты сократится вдвое.
4. До окончания обиды перезайди и повтори подарок. Время обиды не должно сократиться повторно, а реплика не должна появиться снова.
5. При новой обиде проверь подарок другого игрока. Примириться может только тот, на кого Боря дуется.
