# BeeGFS 8.2 — Руководство по проверке и тестированию

## Быстрая проверка через Ansible

```bash
ansible-playbook -i inventory.ini playbook-verify.yml
```

Проверяет: сервисы активны → `/mnt/beegfs` смонтирован → файл создан на одном клиенте → виден на всех клиентах → файл удалён.

---

## Ручная проверка с узлов

### Подключение

```bash
ssh -i ~/.ssh/beegfs admin@192.168.0.100   # nodeA
ssh -i ~/.ssh/beegfs admin@192.168.0.101   # nodeB
```

### 1. Сервисы

```bash
# На nodeA (mgmtd + meta + storage + client)
systemctl is-active beegfs-mgmtd beegfs-meta beegfs-storage beegfs-client

# На nodeB (storage + client)
systemctl is-active beegfs-storage beegfs-client

# Подробный статус
systemctl status beegfs-mgmtd --no-pager
```

Ожидаемый результат: `active` для каждого сервиса.

### 2. Монтирование

```bash
grep beegfs /proc/mounts
df -h /mnt/beegfs
```

Ожидаемый результат:
```
beegfs_nodev /mnt/beegfs beegfs rw,...,sysMgmtdHost=192.168.0.100 0 0
Filesystem    Size  Used Avail Use% Mounted on
beegfs_nodev   25G  ...        ...  /mnt/beegfs
```

### 3. Запись и чтение

```bash
# Корень /mnt/beegfs принадлежит root — создать рабочую директорию
sudo mkdir -p /mnt/beegfs/shared
sudo chmod 1777 /mnt/beegfs/shared

# Записать файл без sudo
echo "test from $(hostname)" > /mnt/beegfs/shared/$(hostname).txt

# Прочитать
cat /mnt/beegfs/shared/$(hostname).txt
```

### 4. Видимость файлов между узлами

```bash
# На nodeA — создать файл
echo "written on nodeA at $(date)" > /mnt/beegfs/shared/nodeA.txt

# На nodeB — прочитать файл, созданный на nodeA
cat /mnt/beegfs/shared/nodeA.txt

# Список файлов должен быть одинаковым на обоих узлах
ls -la /mnt/beegfs/shared/
```

---

## Тестовые сценарии

### Сценарий 1: Параллельная запись с двух узлов

```bash
# Запустить одновременно на nodeA и nodeB
# На nodeA:
for i in $(seq 1 10); do echo "nodeA line $i" >> /mnt/beegfs/shared/parallel_test.txt; done

# На nodeB (параллельно):
for i in $(seq 1 10); do echo "nodeB line $i" >> /mnt/beegfs/shared/parallel_test.txt; done

# Проверить — файл должен содержать строки от обоих узлов
wc -l /mnt/beegfs/shared/parallel_test.txt
cat /mnt/beegfs/shared/parallel_test.txt
```

### Сценарий 2: Запись большого файла

```bash
# Записать 1 ГБ нулей (проверка пропускной способности)
time dd if=/dev/zero of=/mnt/beegfs/shared/bigfile.bin bs=1M count=1024 conv=fsync

# Прочитать с другого узла
time dd if=/mnt/beegfs/shared/bigfile.bin of=/dev/null bs=1M

# Удалить
rm /mnt/beegfs/shared/bigfile.bin
```

### Сценарий 3: Перезапуск storage и проверка доступности

```bash
# На nodeA — перезапустить storage
sudo systemctl restart beegfs-storage

# Убедиться что сервис поднялся
systemctl is-active beegfs-storage

# Проверить что файлы всё ещё доступны (с nodeB)
ls /mnt/beegfs/shared/
cat /mnt/beegfs/shared/nodeA.txt
```

### Сценарий 4: Перезапуск клиента и повторное монтирование

```bash
# На nodeB — перезапустить клиент (размонтирует и смонтирует заново)
sudo systemctl restart beegfs-client
sleep 5

# Проверить что /mnt/beegfs снова смонтирован
grep -q ' /mnt/beegfs beegfs ' /proc/mounts && echo "MOUNTED" || echo "NOT MOUNTED"

# Файлы должны быть на месте
ls /mnt/beegfs/shared/
```

### Сценарий 5: Проверка после перезагрузки ВМ

```bash
# Перезагрузить узел
sudo reboot

# После перезагрузки — все сервисы должны подняться автоматически (enabled)
systemctl is-active beegfs-mgmtd beegfs-meta beegfs-storage beegfs-client

# /mnt/beegfs должен быть смонтирован
grep -q ' /mnt/beegfs beegfs ' /proc/mounts && echo "MOUNTED" || echo "NOT MOUNTED"
```

---

## Диагностика при проблемах

### Сервис не запускается

```bash
journalctl -u beegfs-storage -n 50 --no-pager
journalctl -u beegfs-meta -n 50 --no-pager
journalctl -u beegfs-mgmtd -n 50 --no-pager
```

### Клиент смонтирован но запись не работает

```bash
# Проверить connDisableAuthentication — должно быть false
grep connDisableAuthentication /etc/beegfs/beegfs-client.conf

# Проверить connAuthFile — путь должен существовать
grep connAuthFile /etc/beegfs/beegfs-client.conf
ls -la /etc/beegfs/connauthfile
```

### auth-ошибки в логах mgmtd

```bash
journalctl -u beegfs-mgmtd -n 30 --no-pager | grep -i auth
```

Если видите `Stream is not authenticated` — на одном из узлов `connDisableAuthentication=true`.
Запустите плейбук — он исправит автоматически:

```bash
ansible-playbook -i inventory.ini playbook.yml
```

### Проверить совпадение auth-файлов на всех узлах

```bash
ansible all -i inventory.ini -b -m shell -a "md5sum /etc/beegfs/connauthfile"
```

Все md5-суммы должны совпадать.
