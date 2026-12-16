# Refer for Windows

Find a reference image when you remember the lighting or the materials but have forgotten the filename. Describe the scene or drop in an image to search your own library.

[Windows release and setup notes](https://github.com/rmatveichuk/Refer/releases/latest) · [Search tests](tests/test_search.py) · [По-русски](#на-русском)

![Refer shows a gallery of architectural images alongside the search box, tag filters and catalogue tree.](docs/research/refer-unified-interface.png)

*The gallery above shows 400 results from a library of 71,909 images. The collection belongs to the user and is separate from the installer.*

## A search from a studio brief

1. Start with a description such as *a limestone courtyard with patterned shadows*.
2. Narrow the results to a catalogue or use tags to include and exclude materials.
3. Drag a promising image into the search panel to look for similar compositions in the library.

## How search works

- [SigLIP 2](ai/engine.py) maps images and text into the same vector space. [The index worker](ai/index_worker.py) processes images for search.
- [FAISS](database/faiss_manager.py) ranks nearby vectors. [The search repository](database/search_repository.py) applies catalogue and metadata filters.
- [SQLite](database/db_manager.py) stores the catalogue. The [PyQt6 interface](ui/main_window.py) brings the gallery, search field and filters together.

The model and index run locally. Initial setup can download model files. Importing content from websites also requires a connection.

## Get started

For Windows, open [Releases](https://github.com/rmatveichuk/Refer/releases/latest) and follow the notes for the installer. The v1.1.0 notes explain how the packaged build differs from the source tag.

For development, use a dedicated Python 3.12 environment. The [dependency list](requirements.txt) pins CUDA 12.1 builds of PyTorch and torchvision. Install those two packages from the [PyTorch wheel index](https://pytorch.org/get-started/previous-versions/#v251) first.

```powershell
git clone https://github.com/rmatveichuk/Refer.git
cd Refer
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install torch==2.5.1 torchvision==0.20.1 --index-url https://download.pytorch.org/whl/cu121
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\run.cmd
```

[Search and filter tests](tests/test_search.py) cover cases such as excluding tags, ranking filtered results and keeping an empty source selection empty. See also the [agent guide](AGENTS.md) and [roadmap](ROADMAP.md).

## На русском

**Refer** помогает найти изображение в локальной библиотеке по описанию или похожей картинке. Например, для проекта двора можно искать светлый камень и узорные тени, ограничить поиск выбранным каталогом, а затем перетащить подходящий кадр в поле поиска и посмотреть похожие композиции.

[Установщик для Windows и примечания к выпуску](https://github.com/rmatveichuk/Refer/releases/latest) · [Демонстрация версии 1.0](https://www.youtube.com/watch?v=Xj3BkS9Mx-A)

При первой настройке может потребоваться загрузка модели. Поиск по проиндексированной библиотеке выполняется на компьютере. Для запуска из исходников используй отдельное окружение Python 3.12 и `run.cmd`. Команды приведены выше.

## About the project

I’m [Roman Matveichuk](https://github.com/rmatveichuk), an architectural visualizer. I designed the search workflow, defined how filters should behave and checked results against my own reference library. I used AI assistants to write and revise the code.
