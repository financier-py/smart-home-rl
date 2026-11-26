# Smart Home RL Optimizer

[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io)

Тут мы интерактивно исследуем **марковский процесс принятия решений** и решение задачи при помощи динамического программирования.

## Матмодель

Решаем уравнение оптимальности Беллмана:

$$V(s) \leftarrow \max_a \sum_{s', r} p(s', r | s, a) [r + \gamma V(s')]$$

## Как запустить

Я использую `uv`.

```bash
git clone https://github.com/financier-py/smart-home-rl.git
cd smart-home-rl
uv sync
uv run streamlit run main.py
```
