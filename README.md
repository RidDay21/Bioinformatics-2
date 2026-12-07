# Assignment 5: Предсказание и структурное выравнивание белка

## 1. Цель и исходные данные
Предсказание 3D-структуры белка (100 а.о.) двумя методами, их парное выравнивание и визуализация.

>target_sequence
MAEAAAAAGGTGLGAGASYGSAADRDRDPDPDRAGRRLRVLSGHLLGRPREALSTNECKARRAASAATAAPTATPAAQESGTIPKKRQEVMKWNGWGYND

## 2. Инструменты
* **Предсказание структур:** ESMFold и RoseTTAFold2 на платформе Tamarind Bio (изначально пробовал запустить расчёты в Google Colab, но были проблемы с библиотеками в окружении, поэтому перенёс вычисления на облачную платформу).
* **Структурное выравнивание:** CLICK.
* **Визуализация:** Mol* 3D Viewer.

## 3. Результаты выравнивания (CLICK)

| Метрика | Значение |
| :--- | :---: |
| **Structure Overlap** | 27.00% |
| **RMSD ($C_\alpha$)** | 1.84 Å |
| **Fragment Score** | 0.93 |
| **Topology Score** | 1.00 |
| **Match Size** | 27 / 100 а.о. |
| **Identical Residues** | 10 |

![Визуализация наложения моделей](alignment_view.png)

## 4. Выводы
* **Локальное сходство:** На участке из 27 остатков (область $\alpha$-спирали, позиции 17–47) модели совпадают с высокой точностью (**RMSD = 1.84 Å**, **Topology Score = 1.00**).
* **Глобальные различия:** Общее перекрытие составило **27.00%**, так как последовательность богата аланином, глицином и пролином, что формирует подвижные неупорядоченные петли (IDR), которые алгоритмы укладывают по-разному.

## 5. Файлы в репозитории
* `README.md` — отчёт.
* `alignment_view.png` — скриншот 3D-выравнивания (зелёный и оранжевый — ESMFold и RoseTTAFold2).
* `alignment_session.molj` — сессия Mol*.
* `models/` — исходные модели (`esmfold_model.pdb`, `rosettafold2_model.pdb`).
* `results/` — файлы выравнивания CLICK (`aligned_click.pdb`, `alignment_pir.txt`, `matched_pairs.txt`, `click_results.png`).