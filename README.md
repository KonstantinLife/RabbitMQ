# Задание 1

<img width="963" height="384" alt="image" src="https://github.com/user-attachments/assets/083d4132-e4a0-4437-be60-3a34625f2147" />

<img width="1128" height="697" alt="image" src="https://github.com/user-attachments/assets/7070b2bd-1150-42d7-852e-064081e69185" />


# Задание 2

## Зайдите в веб-интерфейс, найдите очередь под названием hello и сделайте скриншот.

<img width="1264" height="560" alt="image" src="https://github.com/user-attachments/assets/607abcef-97e6-4aae-8a4f-d3cce92e2d87" />

## После чего запустите второй скрипт consumer.py и сделайте скриншот результата выполнения скрипта

<img width="1690" height="584" alt="image" src="https://github.com/user-attachments/assets/e4169f32-f509-4ba9-b931-1bf5312fb26c" />


# Задание 3

## Скриншот Ноды в одном кластере Web - Int.

<img width="1600" height="456" alt="image" src="https://github.com/user-attachments/assets/91c08ca4-9797-4923-9ce6-25352e6d420e" />

## Скриншот вместо «включённой политики ha-all

Настройки Virtual Host / с Default queue type: quorum (вместо политики ha-all, удалённой в 4.0.5). -  этих настроек нет в новой версии, и решается через редактирование наших файлов (producer.py | consumer). Данный код, заменяет политику ha-all

<img width="620" height="200" alt="image" src="https://github.com/user-attachments/assets/32ba2d42-eb33-473f-8b35-34cace228d22" />

## Вывод команды sudo rabbitmqctl cluster_status:

1. <img width="478" height="461" alt="image" src="https://github.com/user-attachments/assets/b7d40ad4-d948-484a-bc02-94a5c7039e2a" />
2. <img width="493" height="460" alt="image" src="https://github.com/user-attachments/assets/c163ec94-339a-423a-8133-848516b9473d" />
3. <img width="542" height="463" alt="image" src="https://github.com/user-attachments/assets/03862671-fa03-4dcc-8676-86dcb370b114" />

## Скриншоты выполнения rabbitmqadmin get queue='hello':

1. <img width="964" height="201" alt="image" src="https://github.com/user-attachments/assets/8fd19cd1-df5b-481c-96ed-03e62a54c05f" />
2. <img width="984" height="151" alt="image" src="https://github.com/user-attachments/assets/1e485400-9688-41e2-8276-24cc2e329f57" />
3. <img width="1003" height="200" alt="image" src="https://github.com/user-attachments/assets/6b88beb3-9f27-46c3-9a4f-d8a4c3b0f03c" />

## Скриншот работы consumer.py после отключения первой ноды:

<img width="511" height="113" alt="image" src="https://github.com/user-attachments/assets/4b406b82-6ed3-4a78-89ce-793585f0eee1" />
