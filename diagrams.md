# Диаграммы к задаче R-12

Каждую схему можно открыть в редакторе PlantUML по ссылке под заголовком. Исходный код приведён под ссылкой.

## C2. Контейнеры магазина

[Открыть в PlantUML](https://www.plantuml.com/plantuml/uml/RCan3i8m30NGFQVm4O2MdIwCB9pWgtLBLCUfR5ULE3rY8WFhUpSFMEn5aeyGfYxvcdM3eP2_CDKZwq8pnBcPYMVi4lUgyK1X6Yn3_lyplvdEroO7ithygczAwyJE6_Md1WswVh6xf6Gy1dJvj4a-BGb4KHJVlqznSQssRo4bBIAYFupGfisOKX6OOBi875sqC92WHOk28gZjf0wECpf-XNE_KUSzaupQ-NpdzxjdxWoBvd2lROJQnHYHjWLpP4XudFFF3YAasi-9tvAZUjKq_PCB_zH2JmWnH4WenipTUsUNJRas8glkL-l4O66UhZ887RNPF2TIyw_ygjzoRV3mVtAhR6v-zNxJMzRxn4nxc0X_XCmcBblcenh3nb8ebEmCMPVjIkN0apNPyVRtZXjibccW7K83GIn8a65aRBHOB0dHlyWZunc6Z2ErICPpObiwZ9FOaPHtkClmXrlUZDb8RCgDIYsFCC_xCOyETjFj_aU8jMEei0KMdV52nvXtgTvHGCct_TswjPTVgYDgCsuwHaov1ekmTZLmUlS2DE20_hAhsz7o6MbyPhMfZLc0WYvFV0rM9XZzBCijQc8sweqQl_Ol)

```plantuml
@startuml
scale 3
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 15
skinparam ArrowFontSize 14
skinparam nodesep 40
skinparam ranksep 32

rectangle "Браузер покупателя" as Web
package "Магазин" as Shop {
  rectangle "Сервер магазина" as Api
  database "БД магазина" as DB
}
rectangle "Учебный банк" as Bank

Web --> Api : HTTPS / JSON\nСостав и код
Api ..> Web : HTTPS / JSON\nИтог или отказ
Api --> DB : SQL\nЧтение каталога,\nзаказ и аудит
DB ..> Api : Результат SQL\nЦены, категории,\nстатус и версия
Api --> Bank : HTTPS\nНомер и сумма\nс доставкой
@enduml
```

## C3. Компоненты сервера

[Открыть в PlantUML](https://www.plantuml.com/plantuml/uml/RPHDQzHG58RtzrTSkkw0MdNXGfhwWOBes7QdBgx9RHkQIOOaGwaYE2dOnHIqKX04KH5qcvdfq8oTZxzmxZ_olQSXaqe9BSazpti-tdEPrIHLSTff1I9nLQ3bYaXs_R2jOjMIoOxoeZq_t9PRAaXqBUBfBTK9qeTHc3vLBIsTs5V1rV4D_usMrsyjWe3ZQ6yHkbaBkL6h7OKQeNGVpSJQJLMu7THBXv6d4zsMAtLThC9TFhmjAerSefyqCkzfOFzBcb1EG_oTKK5JofVaMo7b2wVvk45_QKPJau6TqJaUyA-aIgJJzYrJvIbCLreO7vp5z2GL4kyvJf4PyW4BdyMUZXFMVkUit8E59CtnafUSuxewkU1-K6wwvj0ScqmsdUQ3zHlN6Bcd0hS4HZIdcQriCkwXe34ZwxeTCVB97D2f3VEnq_7ybC-_OgO2SimegO_gKziAGqsrBzu9JwNgjKgiPyTqSeLN8E-lNVBsbpb4nhurWSPLLYRNi0q1xsGZzhTtqiRTqWzvHyBA6SRCh0FidRN-L9Jn1b2sXD4Jv1ypFB3TBxyC5qulLpvINbEpMrRxcwVj0GDkCdmDIyiAvE6giCIEK1QOrRAmeJRBbweSDBn2quNgOvrbbm7pViwmW7DpP39R59g2s-H2R6HT2EUjx1jQcTZKzNkKNsXvqJGKxCdbrZwZ_npB7l5r_S0yHk72vi1q1ODGO6_WDvu_0VA7dPXQDwkBEwS2kYF1S_mlmBQeRtgGGIBGiGLulq0URMusDm0jN487C6229nUhElJmi_8F)

```plantuml
@startuml
scale 3
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 15
skinparam ArrowFontSize 14
skinparam componentStyle rectangle
skinparam nodesep 34
skinparam ranksep 36
rectangle "Сервер магазина" {
  [API-контроллер] as Api
  [Сервис корзины и заказов] as Orders
  [Проверка прав] as Access
  [Расчёт PAPER20] as Calc
  [Репозиторий] as Repo
  [Аудит] as Audit
  [Клиент банка] as Pay
}
database "БД магазина" as DB
rectangle "Учебный банк" as Bank
Api -right-> Orders : Состав и код
Orders --> Access : Действие,\nзаказ, права
Orders --> Calc : Цены, категории,\nколичество
Orders --> Repo : Заказ,\nверсия
Orders --> Audit : Результат\nи причина
Orders --> Pay : Номер заказа\nи итог
Access --> Repo : Владелец\nи статус
Repo --> DB : SQL\nЧтение и запись
Audit --> DB : SQL\nСобытие
Pay --> Bank : HTTPS\nЗаказ, сумма
@enduml
```

## As Is. Скидка в смешанной корзине

[Открыть в PlantUML](https://www.plantuml.com/plantuml/uml/VPBBJi9058RtynGdhC5maGik32mqSME8XWSOwI2DfKFQGOqhBeaRJTYmScDyWmAYJONw2cTUWIVnjDLWrBWwa6_Ez_ydQSrLt57zhiNS5hS459XxOTezxl0kk1rko2lJFeSsjrpnZHYYpVkMEfIsEkPT0NN7vDRV_DIy4P0hievf26XBgSxaDUCj9Ht0Hmmnq6DyHq-FS8bl-Xwu2qr65cMsp1wt5QJm0KCzm5VqSOrUAdvnn9gGsQS9UwGXwkCAbyHzFI99ezuuECbd0GF06GMiqCC5Be4a7koMih0PhHajPo97f7Z2W1JF612lvYESXiY58IwWKAea2zl8AO4PIUUVWN7zG0_ZZRc-8nMT4y5a9ic5wl_9kNBsHtIfacpOKWcGbyA1PlhhQWn1Z_MGz67SOu8hG8zQt9BG1o9RCusG7hxWEleJnaMzg3dzclo-U3EOGhaONxt3Qi8sw0Fv0000)

```plantuml
@startuml
scale 3
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 15
hide footbox
actor Покупатель as U
participant "Корзина" as UI
U -> UI : Применить PAPER20 к бумаге за 460 ₽
UI --> U : Скидка 92 ₽, итог 368 ₽
U -> UI : Добавить текстовыделители за 390 ₽
UI --> U : Скидка 170 ₽, итог 680 ₽
note over U, UI : По условиям акции скидка должна остаться 92 ₽, итог — 758 ₽.
@enduml
```

## To Be. Расчёт скидки и оформление заказа

[Открыть в PlantUML](https://www.plantuml.com/plantuml/uml/RCmnhi8m30RWFQVm5PwUsEd21WidCEdVriAn8NO4ulIi7PW_wJj6Si_Hj4Hb1VsNk8izk7EZs7ZsbzXA2sjW9pCM7fedjxnm0qrTM7_xLJwWlyE-nNF0Aiw8u1MJocfKOObUDfb1YtlU_5suflTlNrMtsaGK1k_tAJvwfMWbILkrNeWKRxmkVO3Lzg8WHMWVmAGj5HIbK6WfQ0c-m6cpQpR_hp3d5NmIPpWv92UnlTZDSivyyyrytq0CDnYZxuynWVCjb1ZuRvOVsav6kgFz3_kVyeCZmnL6klMV_GanFTyqOTwbeBO0kDDRrzlPRdwKlyyFzsm5vxWm3E7GuTD5XH7SYb1lj-P9YFpjpzZYbWs_ecVySCJsXRMjBDknrTTiRAyCrnYptPJBK1dwz59al2LcMv0s8KqATxYR0sppddq5kEJLX2o4eV8jUYV6gG83OZiPOQkHxK9If0ibsGYeZ8LV-7chAl96v8qemoHIsX8TbkZmUvP_vCn-4jCo597QdvBJY5Iv8xAqHxYkDnvdPkIFvZTgQyzYCK6EBi_ykNHdHaG0cfI8I7H1YPHFUDJ57vJP7dDdEEVsmsRePoHAjOmTaqcHeWaN38t9HbFefihM6mqgQ_EgGY60rUnlQxGWwrSiVcgIfL5RtUhrW5tG5ROhyKngCyo6IoYKLbM7tuMkcmrHoSdQmqwI-QLU6hKQMQ-c-bvil5no4W_jYQrjHgCnezFn5wmFKIX26EHqFNBDqigXd6XF6CRCTE5c8tuWN1p7gHgbFjif9isrsRt9Je1mQMynyk6un1kpeC_0gb37YV4SNRefoLrXmA8VfZ1h8PQ6fhQfE4yNsrjSIPgTvPagreGhBaD_p88Ge7OuWUEbg36HApYskeoJLU9TN4Z8o_CWBvdas9zA4y7_MKqwIxaOIjeS26v6kNKlACIy6LKdCLd8PJtn87kiBoHmQLpNnik9V6jE2UdUmMwcvmrV_9Fw1m00)

```plantuml
@startuml
scale 3
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 15
skinparam sequenceMessageAlign center
hide footbox
actor Покупатель as U
participant Интерфейс as UI
participant Сервер as S
database "БД магазина" as DB
participant "Учебный банк" as B

U -> UI : Корзина и код
UI -> S : Состав и код
S -> DB : Запросить каталог
DB --> S : Данные или ошибка
S -> S : Проверить категорию
alt Нет данных о товаре (К12)
  S --> UI : 503. Нет расчёта
  UI --> U : Повторите позже
else Бумаги нет (К2)
  S -> DB : Записать отказ
  S --> UI : 422. Скидка 0 ₽
  UI --> U : Отказ, итог 1 110 ₽
else Бумага и текстовыделители. Скидка 92 ₽ (К3)
  S -> DB : Записать расчёт
  S --> UI : 200. Итог 758 ₽
  UI --> U : 758 ₽ + 390 ₽
  U -> UI : Подтвердить 1 148 ₽
  UI -> S : Оформить заказ
  S -> S : Проверить вход
  S -> DB : Сверить каталог
  DB --> S : Данные каталога
  S -> S : Пересчитать итог
  alt Итог изменился (К13)
    S --> UI : 409. Новый расчёт
    UI --> U : Подтвердите сумму
  else Сумма совпала. Заказ на 1 148 ₽ (К6)
    S -> DB : Сохранить заказ
    DB --> S : Номер заказа
    S -> B : Номер заказа и сумма 1 148 ₽
    S --> UI : 201. Заказ создан
    UI --> U : К оплате 1 148 ₽
  end
end
@enduml
```

## To Be. Изменение заказа из двух вкладок

[Открыть в PlantUML](https://www.plantuml.com/plantuml/uml/XLJDQXDH6DtVf_ZerbHIVnQwa2eYkEacTDVDRJAnWybCoKnHN9d48AAWAGNTQEaRJAEZOoQTlC9ttyXpEapCq489cKo-U-Ryd2zaEuhj83xgzqpKjZrFxfhefHySse7jItHWE-4hFtWXNTkBlBMJZjUrHxtuMHZ4ExRloUE1RtlNdxVyDvvitJS7ViUJRXZ6--5hOzjnE10zrKBdRgnBJTn8KytT9x6Hx1gmn7xRFxH1B1jweZDD1PUvvfheBtnc6qBWynfIppHrRu73bSSjqx6ntRUH1vAfdeWkyFXFlFzefXUQa4IUFZ5cLpOVWKqUYdx3uK9J76Tk13zQG11emJpHEH_U2tGccCxSs4tglX8teINHu_MXw1SZv8TAgoPI2caAH4DAvsu8vS-oOpnqVeLeUYFHz2fHq36jrIEdgAWe4LN49MuJZ9A6kA4RSHk8DaJEZ8Cn91PkpCWv26b4V-DBWIwBiXSo511CBeNGAPNEC9gG-d-PJ9a2bsjMBnG1MFMIMTrxfX52wa50krd5-4fLpA79LKeTAhTaYrQgjTvfDc-BVcTmzr7_2ltG_mrsfsKtsLu0U8fb8tSgx4PpSb7CJMg-Zcis26MX84aPhS5EwpkZ6zowqRhVUyq7yFj3pt44dShFgZ43r2LOk54jEEKfOQjmg5le7MuAlCxTXugd49rZSk7USHCwPpgpZTy9_WZ-0G00)

```plantuml
@startuml
scale 3
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 15
hide footbox
actor Покупатель as U
participant "Две вкладки" as UI
participant Сервер as S
database "БД магазина" as DB

U -> UI : Изменить один заказ\nв двух вкладках
par Вкладка А
  UI -> S : Изменение А, версия N
else Вкладка Б
  UI -> S : Изменение Б, версия N
end
S -> S : Проверить права, статус\nи сумму для каждого запроса
S -> DB : Сохранить А, если заказ\nне оплачен и версия N
DB --> S : Записана версия N + 1
S --> UI : 200. Новый итог
S -> DB : Сохранить Б при\nтех же условиях
DB --> S : Версия N устарела,\nизменений нет
S --> UI : 409. Обновить заказ
UI --> U : Показать итог А и\nсообщить о конфликте
@enduml
```
