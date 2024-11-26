Описание асинхронной обработки сетевого трафика в библиотеке
========================

# Примитивы

Библиотечные примитивы:
- `flame_ide::os::async::network::Registrar` ([header](https://github.com/FlameTeamIt/Libs/blob/master/include/FlameIDE/Os/Async/Network/Registrar.hpp)) - регистратор событий от сокетов; асинхронно от зарегистированных сокетов получает события и кладёт их в соответствующую очередь.
- `flame_ide::os::network::UdpServer` ([header](https://github.com/FlameTeamIt/Libs/blob/master/include/FlameIDE/Os/Network/UdpServer.hpp)) - реализация синхронного UDP-сервера.
- `flame_ide::os::network::UdpClient` ([header](https://github.com/FlameTeamIt/Libs/blob/master/include/FlameIDE/Os/Network/UdpClient.hpp)) - реализация синхронного UDP-клиента.
- `flame_ide::os::network::TcpServer` ([header](https://github.com/FlameTeamIt/Libs/blob/master/include/FlameIDE/Os/Network/TcpServer.hpp)) - реализация синхронного TCP-сервера.
- `flame_ide::os::network::TcpClient` ([header](https://github.com/FlameTeamIt/Libs/blob/master/include/FlameIDE/Os/Network/TcpClient.hpp)) - реализация синхронного TCP-клиента.

Примитивы в обработчике:
- `Internal` - PImpl, содержит хранилище сокетов, потоки-воркеры и регистратор сокетов
- `Worker`
- `udp::Storage`
- `tcp::Storage`

# Реализация (Handler)

## Схема

![Handler](https://github.com/user-attachments/assets/7fa258d2-2456-44a8-b807-ccf004ead697)

## Базовая идея

Handler под капотом реализует многопоточную обработку очередей сокетов:
- Выдаёт клиентам свои высокоуровневые обёртки вокруг сокетов
- Подписывается на уведомления от Registrar
- По уведомлению либо вычитывает данные, либо пишет

## Сценарии работы

### UDP Server

Пользователь:
- Перемещает объект сервера в Handler
- Получает от Handler объект-обёртку и им пользуется

Handler:
- Принимает объект сервера
- Сохраняет в хранилище UDP и подписывает регистратор на события этого сокета
