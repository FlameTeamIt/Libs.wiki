# Протокол обмена (схема Ubjson)

[Спецификация Ubjson](https://ubjson.org/)

# База

Что точно должно быть в сообщении:
1. Заголовок:
    1. Размер полезной нагрузки в байтах
    2. Контрольная сумма
2. Полезная нагрузка

## Схема сообщения

В С++-структурках:
```cpp
template<typename HashSum, typename Payload>
struct Message
{
    std::int32_t size;
    HashSum hashsum;
    Payload payload;
};
```
В нотации Ubjson:
```
[[]
    [l][size]
    [H][I][?][<hashsum>]
    [{][<payload>][}]
[]]
```