# Домашнее задание: Вычислительные мощности. Балансировщики нагрузки - Выполнил Shestovskikh Daniil

## Описание проекта

В рамках домашнего задания создана инфраструктура в Yandex Cloud с использованием Terraform:

- **Object Storage**: бакет с публично доступной картинкой
- **Instance Group**: группа из 3 ВМ с LAMP и веб-страницей
- **Network Load Balancer**: балансировщик нагрузки для группы ВМ

## Требования

- Terraform >= 1.0
- Yandex Cloud аккаунт
- SSH ключ (ed25519)

## Развертывание

### 1. Клонирование репозитория

```bash
git clone https://github.com/Dun9Dev/clopro-hw2.git
cd clopro-hw2
```

### 2. Настройка переменных

Создайте файл `terraform.tfvars`:

```hcl
yc_token     = "ваш_oauth_токен"
yc_cloud_id  = "ваш_cloud_id"
yc_folder_id = "ваш_folder_id"
zone         = "ru-central1-a"
```

### 3. Инициализация и применение

```bash
terraform init
terraform plan
terraform apply -auto-approve
```

## Результаты

| Вывод | Описание |
|-------|----------|
| `image_url` | URL картинки в Object Storage |
| `instance_group_ips` | Публичные IP адреса ВМ в группе |
| `balancer_name` | Имя сетевого балансировщика |

## Проверка работы

### 1. Получение IP балансировщика

```bash
yc load-balancer network-load-balancer get lamp-load-balancer --format json | grep "address"
```

### 2. Проверка веб-страницы

```bash
curl http://<IP_балансировщика>
```

Ожидаемый результат: HTML страница с именем хоста (инстанса) и картинкой из бакета.

### 3. Проверка отказоустойчивости

```bash
# Список ВМ в группе
yc compute instance-group list-instances lamp-instance-group

# Удаление одной ВМ
yc compute instance delete <ID_ВМ>

# Проверка, что балансировщик переключил трафик
curl http://<IP_балансировщика>
```

## Скриншоты

### Terraform output

![terraform output](https://github.com/Dun9Dev/clopro-hw2/blob/main/img/Screenshot_1.png)

### Веб-страница через балансировщик

![curl balancer](https://github.com/Dun9Dev/clopro-hw2/blob/main/img/Screenshot_2.png)

### Отказоустойчивость: после удаления ВМ

![after delete](https://github.com/Dun9Dev/clopro-hw2/blob/main/img/Screenshot_3.png)

## Структура файлов

| Файл | Назначение |
|------|------------|
| [`provider.tf`](https://github.com/Dun9Dev/clopro-hw2/blob/main/provider.tf) | Настройка провайдера Yandex Cloud |
| [`variables.tf`](https://github.com/Dun9Dev/clopro-hw2/blob/main/variables.tf) | Переменные (токен, cloud_id, folder_id, зона) |
| [`storage.tf`](https://github.com/Dun9Dev/clopro-hw2/blob/main/storage.tf) | Object Storage бакет и загрузка картинки |
| [`instance_group.tf`](https://github.com/Dun9Dev/clopro-hw2/blob/main/instance_group.tf) | Instance Group с LAMP и health check |
| [`load_balancer.tf`](https://github.com/Dun9Dev/clopro-hw2/blob/main/load_balancer.tf) | Network Load Balancer |


