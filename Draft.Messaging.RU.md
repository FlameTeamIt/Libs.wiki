# Протокол обмена (схема Ubjson)

[Спецификация Ubjson](https://ubjson.org/)

# База

Что точно должно быть в сообщении:
1. Заголовок:
    1. Размер полезной нагрузки в байтах
    2. Контрольная сумма
2. Полезная нагрузка

В С++-структурках:
```cpp
template<typename HashSum, typename Payload>
struct Message
{
    std::uint32_t size;
    HashSum sum;
    Payload payload;
};
```