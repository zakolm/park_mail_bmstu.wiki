# Создание merge requet в github
* [Создаем новую ветку]()
* [Переключаемся на новую ветку]()
* [Смотрим изменения и фиксируем их]()
* [Создаем commit]()
* [Заливаем изменения]()
* [Проверка состояния отправки]()
* [Переходите во вкладку *Pull Requests*]()
* [Выбираем откуда идут изменения]()
* [Делаем описание нашей ветки, и проделанной вами работы]()
* [Поздравляю]()
* [Можно посмотреть кол-во merge requests]()
## Создаем новую ветку
![Картинка1](https://github.com/zakolm/park_mail_bmstu/blob/name_test/test/Снимок%20экрана%20(469).png)
```git branch {название_ветки}```
## Переключаемся на новую ветку
![Картинка2](https://github.com/zakolm/park_mail_bmstu/blob/name_test/test/Снимок%20экрана%20(470).png)
```git checkout {название_ветки}```
## Смотрим изменения и фиксируем их
![Картинка3](https://github.com/zakolm/park_mail_bmstu/blob/name_test/test/Снимок%20экрана%20(471).png)
```git status```- посмотреть изменения

```git add {название_файлов}```- зафиксировать изменения
## Создаем commit
![Картинка4](https://github.com/zakolm/park_mail_bmstu/blob/name_test/test/Снимок%20экрана%20(472).png)
```git commit -m {комментарий_для_коммита}```
## Заливаем изменения
![Картинка5](https://github.com/zakolm/park_mail_bmstu/blob/name_test/test/Снимок%20экрана%20(474).png)
```git push --set-upstream origin {название_ветки}```- если первый раз "пушите" с этой ветки

```git push```- остальное время
## Проверка состояния отправки
![Картинка6](https://github.com/zakolm/park_mail_bmstu/blob/name_test/test/Снимок%20экрана%20(475).png)
Так примерно должен выглядеть репозиторий

**P.S.** Вообще уже здесь можно нажать **Compare & pull request** и перескочить следующий пункт.
## Переходите во вкладку *Pull Requests*
![Картинка7](https://github.com/zakolm/park_mail_bmstu/blob/name_test/test/Снимок%20экрана%20(476).png)
Нажимаете кнопку **New Pull Request**
## Выбираем откуда идут изменения
![Картинка8](https://github.com/zakolm/park_mail_bmstu/blob/name_test/test/Снимок%20экрана%20(477).png)
В *master* из *new_test*

Нажимаем кнопку **Create pull request**
## Делаем описание нашей ветки, и проделанной вами работы
![Картинка9](https://github.com/zakolm/park_mail_bmstu/blob/name_test/test/Снимок%20экрана%20(478).png)
Используем язык разметки **Markdown** он очень прост в освоении.

Нажимаем **Create pull request**
## Поздравляю
![Картинка10](https://github.com/zakolm/park_mail_bmstu/blob/name_test/test/Снимок%20экрана%20(479).png)
Все готово.
## Можно посмотреть кол-во merge requests
![Картинка11](https://github.com/zakolm/park_mail_bmstu/blob/name_test/test/Снимок%20экрана%20(480).png)