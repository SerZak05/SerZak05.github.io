---
title: Руководство по pytorch
---

# Руководство по обучению нейросетей с помощью библиотеки pytorch

## Основы pytorch

### Тензоры

Тензоры в pytorch - аналог численных массивов в numpy с дополнительными функциями.

Во-первых, операции с тензорами строят вычислительный граф: каждый тензор запоминает, с помощью какой операции из каких тензоров он был получен, а также имеет возможность хранить свой градиент (тензор такого же размера, изначально установлен в None). После всех операций у последнего элемента-числа в графе можно вызвать метод `.backward()`, который вычислит все градиенты последнего элемента по тензорам в графе, начиная с конца графа (метод обратного распространения ошибки, backpropagation).

```Python
import torch

x = torch.tensor([1, 2, 3, 4], dtype=torch.float32)
y = torch.tensor([4, 3, 2, 1], dtype=torch.float32)

z = x * y
z.backward()
print(x.grad)
print(y.grad)
```

Во-вторых, pytorch имеет возможность проделывать вычисления с тензорами на gpu. У каждого тензора есть свойство `.device`, принимающее значения `cpu` или `cuda:N` (`N=0,1,...`). Для выполнения операций тензоры должны быть на одном устройстве!

```Python
x = torch.tensor([1, 2, 3, 4])
x.to("cuda") # или x.cuda()
# Вычисления на gpu
x.to("cpu") # или x.cpu()
```

### Модули

Нейросети (и не только) определяются как *модули* в pytorch. У модуля есть параметры, а также возможность делать `forward` (прямое вычисление результата) и `backward` (вычисление градиентов по параметрам). Модули необязательно определять самостоятельно - в библиотеке уже есть модуль линейного отображения `nn.Linear`; функции активации `nn.ReLU`, `nn.Sigmoid`, `nn.Tanh`; лосс-функции `nn.CrossEntropyLoss`, `nn.MSELoss` и другие.

Пример:

```Python
import torch.nn as nn

class MultilayerPerceptron(nn.Module):
    def __init__(self):
        super().__init__()

        self.layer_1 = nn.Linear(4, 4)
        self.activation = nn.ReLU()
        self.layer_2 = nn.Linear(4, 3)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        x = self.layer_1(x)
        x = self.activation(x)
        x = self.layer_2(x)
        return x

mlp = MultilayerPerceptron()
y_pred = mlp.forward(x) # или mlp(x)
```

Для последовательного соединения модулей в pytorch есть специальный модуль `nn.Sequential`. Аналогичный пример:

```Python
mlp = nn.Sequential(
    nn.Linear(4, 4),
    nn.ReLU(),
    nn.Linear(4, 3)
)
y_pred = mlp(x)
```

## Обучение нейросети

Обучение нейросети состоит из нескольких компонентов:

1. Загрузка и предобработка данных
2. Архитектура нейросети
3. Лосс функция и оптимизатор
4. Цикл обучения
5. Итоговая валидация/выдача ответа на тесте

### 1. Загрузка и предобработка данных

В pytorch работа данными абстрагирована в двух классах: torch.utils.data.Dataset и torch.utils.data.DataLoader. Вот туториал на примере FashionMNIST: https://docs.pytorch.org/tutorials/beginner/basics/data_tutorial.html

```Python
from torch.utils.data import Dataset, DataLoader

class CustomDataset(Dataset):
    def __init__(self, data: list, targets: list):
        self.data = data
        self.targets = targets

    def __len__(self):
        return len(self.data)

    def __getitem__(self, idx):
        x = self.data[idx]
        y = self.targets[idx]
        return x, y

train_dataset = CustomDataset(data=...)
train_dataloader = DataLoader(train_dataset, batch_size=10, shuffle=True)
```

### 2. Архитектура нейросети

Архитектуру нейросети можно определить как собственный модуль (наследник `nn.Module`) или, например, как `nn.Sequential`.

```Python
mlp = nn.Sequential(
    nn.Linear(4, 4),
    nn.ReLU(),
    nn.Linear(4, 3)
)
```

### 3. Лосс функция и оптимизатор

Лосс функцию (loss function, criterion) можно определить как функцию над тензорами, как модуль или просто вычислять в строке:

```Python
def mseloss(preds: torch.Tensor, targets: torch.Tensor) -> torch.Tensor:
    return (preds - targets).mean(axis=-1)

cross_entropy = nn.CrossEntropyLoss()
```

Оптимизатор задаёт реализацию градиентного спуска. Пример:

```Python
optim = torch.optim.Adam(mlp.parameters(), lr=1e-3)
```

## 4. Цикл обучения

```Python
NUM_EPOCHS = 5

for i in range(NUM_EPOCHS):
    print(f"Training epoch {i}...")
    for batch, target in train_dataloader:
        optim.zero_grad()
        preds = mlp(batch)
        loss = lossfn(preds, target)
        loss.backward()
        optim.step()
```

Тот же цикл на GPU:

```Python
NUM_EPOCHS = 5
mlp.to("cuda")

for i in range(NUM_EPOCHS):
    print(f"Training epoch {i}...")
    for batch, target in train_dataloader:
        optim.zero_grad()
        preds = mlp(batch.cuda())
        loss = lossfn(preds, target.cuda())
        loss.backward()
        optim.step()
```

## 5. Итоговая валидация/выдача ответа на тесте

```Python
val_dataset = CustomDataset(data=..., targets=...)
val_dataloader = DataLoader(val_dataset, batch_size=10, shuffle=False)

# Лосс на валидации
val_loss = 0.0
for batch, target in val_dataloader:
    preds = mlp(batch)
    loss = lossfn(preds, target)
    val_loss += loss.item()
print(f"Validation loss: {val_loss / len(val_dataloader)}")

test_dataset = CustomDataset(data=..., targets=...)
test_dataloader = DataLoader(test_dataset, batch_size=10, shuffle=False)

# Выдача ответа на тесте
for batch, target in test_dataloader:
    preds = mlp(batch)
    print(preds) # Можно сохранять в итоговую таблицу или массив
```
