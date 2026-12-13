### Софронов Алексей(гей), ожидаемое количество баллов 8


### 4 балла
Зарегистрировался в яндекс клауде и получил грант 4000, скриншот в logs/ (вообще все скриншоты в logs/)

### 6 баллов
Создал сеть ipr-hw4 с подсетью subnet-1

Создал вм с минимальной кфг и подключил к subnet-1

Подключился к вм по ssh и выполнил 
```bash
hostname
ip -brief address
```
Получил
```bash
ipr-hw4-vm
lo               UNKNOWN        127.0.0.1/8 ::1/128 
eth0             UP             10.10.0.7/24 metric 100 fe80::d20d:a9ff:fec3:fc4b/64 
```
Диапазон подсети: 10.10.0.0/24

Внутренний ip: 10.10.0.7

Внешний ip: динамический, в этом запуске 153.51.184.138

### 8 баллов
Создал две вм - vm-1, vm-2, скачал на них докер и образ базового веб приложения из примера, засунул его в автозагрузку и авторестарт(в контейнер передал --hostname vm-i) 

Создал network load balancer, в нем выбрал таргет vm-1 и vm-2

healthchecks оставил стандартными

В настройках группы безопасности для vm-1 и vm-2 разрешил входящий http трафик только от healthcheck балансировщика, моего айпи(кажется это ни на что не влияет) и ssh для ipr-hw4-vm, у самих вм нет публичных ip, так что можно считать что приложение доступно только через балансировщик

Отправил 10 запросов на балансировщик
```bash
for i in {1..10}; do curl http://51.250.90.203;echo ""; done
```
Получил
```bash
{"message": "Hello from vm-2", "hostname": "vm-2"}
{"message": "Hello from vm-1", "hostname": "vm-1"}
{"message": "Hello from vm-1", "hostname": "vm-1"}
{"message": "Hello from vm-2", "hostname": "vm-2"}
{"message": "Hello from vm-2", "hostname": "vm-2"}
{"message": "Hello from vm-1", "hostname": "vm-1"}
{"message": "Hello from vm-2", "hostname": "vm-2"}
{"message": "Hello from vm-1", "hostname": "vm-1"}
{"message": "Hello from vm-2", "hostname": "vm-2"}
{"message": "Hello from vm-2", "hostname": "vm-2"}
```
Балансировщик работает, обе вм пашут

Специально роняем сервис на vm-1
```bash
sudo docker stop web 
```
В яндекс клауде видим, что сервис на вм-1 умер, хелсчек работает

Снова отправил 10 запросов на балансировщик
```bash
for i in {1..10}; do curl http://51.250.90.203;echo ""; done
```
Получил как и ожидалось
```bash
{"message": "Hello from vm-2", "hostname": "vm-2"}
{"message": "Hello from vm-2", "hostname": "vm-2"}
{"message": "Hello from vm-2", "hostname": "vm-2"}
{"message": "Hello from vm-2", "hostname": "vm-2"}
{"message": "Hello from vm-2", "hostname": "vm-2"}
{"message": "Hello from vm-2", "hostname": "vm-2"}
{"message": "Hello from vm-2", "hostname": "vm-2"}
{"message": "Hello from vm-2", "hostname": "vm-2"}
{"message": "Hello from vm-2", "hostname": "vm-2"}
{"message": "Hello from vm-2", "hostname": "vm-2"}
```

Подключился по ssh к ipr-hw4-vm, отправил от него http запрос к vm-2
```bash
curl --connect-timeout 10 10.10.0.14
```
Получил
```bash
curl: (28) Connection timed out after 10002 milliseconds
```

Бекенд недоступен даже из вм в той же сети

На схеме инфраструктуры изобразил возможные взаимодействия и немножко невозможных для справки
