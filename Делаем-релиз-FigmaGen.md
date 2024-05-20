### Релиз **`FigmaGen`**

Для того чтобы создать релиз **`FigmaGen`** нужно:

#### 1. Создать ветку -> release/версия_figmagen

```sh
git checkout release/2.0.0-beta.номер_релиза
```

#### 2. Поменять версию FigmaGen в Makefile

```sh
vi Makefile
....
....
PRODUCT_VERSION=2.0.0-beta.номер_релиза
```

#### 3. Выполнить `make release`

> После выполнения ``make release`` в корне проекта будет готовый архив figmagen-2.0.0-beta.номер_релиза.zip

#### 4. Делаем прку в `develop` 

#### 5. Создаем релиз

- Переходим в Git -> Releases -> Draft new Release
- Кликаем Generate Release Notes
- Добавляем title
- Прикрепляем созданный архив в пункте 3
- Устанавливаем pre-release

_Tag создается автоматически_

#### 6. Обновить версию в brew

- Обновляем в https://github.com/hhru/homebrew-tap
 версию FigmaGen и sha256 в FigmaGen.rb 
- Для создания суммы используем команду:
```bash
curl -sSL url_указанный_в_FigmaGen.rb_с_обновленным_значением_версии | shasum -a 256
```