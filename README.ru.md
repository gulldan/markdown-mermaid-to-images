[English](README.md) · **Русский**

# Диаграммы Mermaid как вложения Markdown

Это копия [конвертера Markdown от hmajid2301](https://gitlab.com/hmajid2301/markdown-mermaid-to-images) на GitHub. Исходная утилита превращает каждый блок кода с пометкой `mermaid` в PNG. Я [доработал формат вывода для конвертера mark](https://github.com/gulldan/markdown-mermaid-to-images/commit/c82887d76f35b146316f0adfe8abda6db10e405a), чтобы он мог подхватить изображения как вложения.

Вот PNG, который конвертер создал из [примера в репозитории](tests/data/example.md). Обмен сообщениями можно увидеть и в редакторе без поддержки Mermaid.

<img src="docs/preview/request.png" width="380" alt="Клиент отправляет POST-запрос. Flask отвечает кодом 400 с ошибкой проверки данных.">

## Что меняется в файле

В [примере Markdown](tests/data/example.md) есть два графа, диаграмма последовательности и блок JSON. Конвертер создаёт три изображения, а JSON оставляет в виде кода.

Для каждого изображения [скрипт на Python](src/markdown_mermaid_to_images/cli.py#L256-L275) добавляет объявление вложения в начало документа и вставляет ссылку на место диаграммы. Для наглядности здесь сокращено имя файла.

```markdown
<!-- Attachment: output/diagram.png -->

![Image](attachment://output/diagram.png)
```

На практике утилита генерирует случайные имена. В [исходном примере для тестов](tests/data/expected/example.md) остались обычные пути к PNG. Для отображения вложений нужна программа с поддержкой ссылок `attachment://`.

## Как преобразовать пример

Возьмите чистую копию репозитория. Понадобятся [uv](https://docs.astral.sh/uv/), Pandoc и Mermaid CLI (`mmdc`) в пути поиска команд. Запускайте из корня проекта. Утилита записывает и удаляет временный файл `input.mmd` в текущем каталоге. Если она не найдёт `mmdc`, то попытается установить его через npm в домашний каталог.

```bash
mkdir output
uv run --no-project --with . markdown_mermaid_to_images --file tests/data/example.md --output output
```

В каталоге `output/` должны появиться `example.md` и три PNG. Для каждого запуска лучше выбирать отдельный каталог. При обработке целой папки структура подкаталогов теряется, поэтому одноимённые файлы могут перезаписать друг друга.

При сборке [setup.py](setup.py) берёт исходное описание пакета из [README.rst](README.rst). [Лицензия Apache 2.0](LICENSE)
