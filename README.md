# Deep Learning Basic

Курс по глубокому обучению на PyTorch в виде Jupyter-ноутбуков на русском языке. 
Ноутбуки идут по порядку: каждый опирается на предыдущие.

Ноутбуки рассчитаны на запуск в **Google Colab** через расширение Colab в Cursor / VS Code.

## Часть 1. Введение в Deep Learning

| № | Ноутбук | Тема |
|:-:|---|---|
| 00 | [Рабочее окружение](notebooks/01_intro/00_colab_setup.ipynb) | Colab в Cursor / VS Code, GPU, проверка PyTorch |
| 01 | [Полносвязные нейронные сети](notebooks/01_intro/01_neural_network_basics.ipynb) | нейрон, веса, активация, скрытый слой |
| 02 | [Тензоры: создание и форма](notebooks/01_intro/02_tensors_creation_and_shape.ipynb) | создание тензоров, `dtype`, NumPy, изменение формы |
| 03 | [Тензоры: индексация, арифметика и агрегация](notebooks/01_intro/03_tensors_indexing_and_math.ipynb) | срезы, маски, broadcasting |
| 04 | [Тензоры: линейная алгебра](notebooks/01_intro/04_tensors_linear_algebra.ipynb) | `matmul`, `dot`, `outer`, `torch.linalg` |
| 05 | [Первая нейросеть: CPU и GPU](notebooks/01_intro/05_first_nn_cpu_gpu.ipynb) | сеть на тензорах, `device`, сравнение CPU и GPU |
| 06 | [Персептрон: классификация образов](notebooks/01_intro/06_perceptron_classification.ipynb) | разделяющая прямая, смещение, задача XOR |

## Часть 2. Построение и обучение нейросетей

| № | Ноутбук | Тема |
|:-:|---|---|
| 07 | [Градиентный спуск](notebooks/02_training/07_gradient_descent.ipynb) | идея обучения градиентом, уменьшение ошибки |
| 08 | [Алгоритм backpropagation](notebooks/02_training/08_backpropagation.ipynb) | обратное распространение ошибки, проверка градиентов |
| 09 | [Функции активации, функции потерь и autograd](notebooks/02_training/09_activations_losses_autograd.ipynb) | активации, потери, автоматическое дифференцирование |
| 10 | [Оптимизаторы](notebooks/02_training/10_optimizers.ipynb) | SGD, Adam и другие, ручной цикл обучения |
| 11 | [Классы моделей](notebooks/02_training/11_model_classes.ipynb) | `nn.Linear`, `nn.Module` |
| 12 | [Контейнеры моделей](notebooks/02_training/12_model_containers.ipynb) | `Sequential`, `ModuleList`, `ModuleDict` |
| 13 | [Хранение и чтение выборок](notebooks/02_training/13_storing_and_reading_data.ipynb) | форматы данных, баланс классов, класс `Dataset` |
| 14 | [DataLoader на практике](notebooks/02_training/14_dataloader_in_practice.ipynb) | пакеты (батчи), перемешивание |
| 15 | [Трансформации и ImageFolder](notebooks/02_training/15_transforms.ipynb) | `transform`, собственные трансформации, `ImageFolder` |
| 16 | [Классификация цифр MNIST](notebooks/02_training/16_mnist_classification.ipynb) | полносвязная сеть на реальных данных |
| 17 | [Переобучение и критерии останова](notebooks/02_training/17_overfitting_validation_stop.ipynb) | выборка валидации, кривые обучения, останов |
| 18 | [Сохранение и загрузка моделей](notebooks/02_training/18_save_load_models.ipynb) | `torch.save`, `torch.load`, контрольные точки |
| 19 | [Регуляризация](notebooks/02_training/19_regularization.ipynb) | L2, Dropout, режимы `train()` и `eval()` |
| 20 | [Batch Normalization](notebooks/02_training/20_batch_normalization.ipynb) | нормировка по батчу |
