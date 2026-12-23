# DictionaryControllerModule

![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1.2-brightgreen)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-336791)
![Maven](https://img.shields.io/badge/Maven-Build-C71A36)
![Flyway](https://img.shields.io/badge/Flyway-Migrations-CC0200)

**DictionaryControllerModule** — Java-библиотека для автоматизации загрузки и актуализации нормативно-справочной информации (НСИ) из федерального реестра Министерства здравоохранения Российской Федерации.

Модуль встраивается в Spring Boot-приложение, проверяет актуальность локальных справочников, получает данные из внешнего источника, выполняет их валидацию и сохраняет в PostgreSQL.

Конфигурация справочников вынесена в YAML-файл, что позволяет использовать единый механизм загрузки для справочников с различной структурой данных.

## Содержание

- [Возможности](#возможности)
- [Технологический стек](#технологический-стек)
- [Архитектура](#архитектура)
- [Алгоритм загрузки](#алгоритм-загрузки)
- [Требования](#требования)
- [Установка и подключение](#установка-и-подключение)
- [Конфигурация](#конфигурация)
- [Использование](#использование)
- [Структура базы данных](#структура-базы-данных)
- [Миграции](#миграции)
- [Добавление нового справочника](#добавление-нового-справочника)
- [Тестирование](#тестирование)
- [Ограничения](#ограничения)

## Возможности

- Получение паспортов справочников по OID.
- Сравнение версий локальных и внешних справочников.
- Пропуск загрузки при совпадении версий.
- Постраничное получение данных через REST API НСИ Минздрава.
- Проверка целостности и полноты полученных данных.
- Обнаружение дублирующихся ключей.
- Проверка изменения версии справочника во время загрузки.
- Преобразование исходных значений в соответствующие типы данных.
- Проверка структуры таблиц PostgreSQL.
- Пакетная запись данных через JDBC.
- Транзакционное применение загруженных данных.
- Ограничение количества одновременных загрузок.
- Защита от конкурентного обновления одного справочника.
- Ведение истории загрузок и статистики обработки записей.
- Управление структурой базы данных через Flyway.

Каталог содержит **64 определения справочников**. Для трёх из них требуется дополнительная проверка сопоставления полей с паспортами НСИ.

## Технологический стек

| Технология | Назначение |
|---|---|
| Java 21 | Основной язык разработки |
| Spring Boot 4.1.2 | Конфигурация и интеграция компонентов |
| Spring WebClient | Взаимодействие с REST API |
| Reactor Netty | HTTP-клиент и управление соединениями |
| BoringSSL | Защищённое TLS-соединение |
| Spring JDBC | Взаимодействие с базой данных |
| PostgreSQL | Хранение и обработка справочной информации |
| PL/pgSQL | Реализация процедур загрузки |
| Flyway | Управление миграциями базы данных |
| Maven | Сборка проекта и управление зависимостями |
| JUnit | Тестирование |

## Архитектура

Модуль состоит из компонентов интеграции с внешним источником, управления загрузкой, преобразования данных и взаимодействия с PostgreSQL.

```mermaid
flowchart TD
    A["Spring Boot Application"] --> B["DictionaryImportService"]

    B --> C["DictionaryRegistry"]
    C --> D["nsi-dictionaries.yaml"]

    B --> E["DictionaryImportCoordinator"]
    B --> F["DictionarySchemaValidator"]

    B --> G["NsiMizdravClient"]
    G --> H["REST API НСИ Минздрава"]

    B --> I["LoadedVersionJdbcRepository"]
    I --> J[("PostgreSQL")]

    B --> K["DictionaryApplyService"]
    K --> L["DictionaryRowMapper"]
    K --> M["Промежуточные таблицы"]
    K --> N["DictionaryProcedureService"]

    M --> J
    N --> O["Хранимые процедуры"]
    O --> J
```

### Основные компоненты

| Компонент | Ответственность |
|---|---|
| `DictionaryLoaderConfiguration` | Регистрация компонентов библиотеки |
| `WebClientConfig` | Настройка HTTP-клиента и TLS |
| `NsiMizdravClient` | Взаимодействие с API НСИ Минздрава |
| `DictionaryRegistry` | Хранение и проверка конфигураций справочников |
| `DictionaryLoadProperties` | Управление параметрами загрузки |
| `DictionaryImportService` | Управление процессом импорта |
| `DictionaryImportCoordinator` | Контроль параллельных загрузок |
| `DictionarySchemaValidator` | Проверка структуры базы данных |
| `DictionaryRowMapper` | Преобразование значений полученных записей |
| `DictionaryApplyService` | Транзакционное применение данных |
| `DictionaryProcedureService` | Вызов хранимых процедур |
| `LoadedVersionJdbcRepository` | Получение последней загруженной версии |
| `DictionaryLoadResultDTO` | Представление результата загрузки |

## Алгоритм загрузки

1. Принимающее приложение передаёт OID справочника и идентификатор пользователя.
2. Модуль находит конфигурацию справочника в `DictionaryRegistry`.
3. Проверяется возможность запуска новой загрузки.
4. Выполняется проверка структуры таблиц PostgreSQL.
5. Из базы данных извлекается последняя успешно загруженная версия.
6. Запрашивается актуальный паспорт справочника из НСИ Минздрава.
7. Выполняется сравнение версий.
8. При совпадении версий загрузка завершается без изменения данных.
9. При отсутствии версии или её изменении выполняется постраничное получение записей.
10. Проверяются количество записей, уникальность ключей и целостность данных.
11. Повторно запрашивается паспорт справочника для проверки неизменности версии.
12. Открывается транзакция применения данных.
13. Выполняется блокировка справочника и повторная проверка локальной версии.
14. Промежуточная таблица очищается и заполняется полученными данными.
15. Вызывается соответствующая хранимая процедура PostgreSQL.
16. Результат загрузки возвращается принимающему приложению.

```mermaid
flowchart TD
    A["Начало загрузки"] --> B["Получение конфигурации по OID"]
    B --> C["Проверка структуры БД"]
    C --> D["Получение локальной версии"]
    D --> E["Получение паспорта НСИ"]
    E --> F{"Версии совпадают?"}

    F -- Да --> G["Загрузка пропущена"]
    F -- Нет --> H["Получение страниц данных"]

    H --> I["Проверка полноты и уникальности"]
    I --> J["Повторное получение паспорта"]
    J --> K{"Паспорт изменился?"}

    K -- Да --> L["Прерывание загрузки"]
    K -- Нет --> M["Начало транзакции"]

    M --> N["Блокировка и проверка версии"]
    N --> O["Заполнение промежуточной таблицы"]
    O --> P["Вызов хранимой процедуры"]
    P --> Q["Сохранение результата"]
    Q --> R["Завершение загрузки"]
```

Получение данных из внешнего источника выполняется до открытия транзакции применения. Это сокращает время удержания блокировок PostgreSQL во время сетевых запросов.

## Требования

Для сборки и использования библиотеки необходимы:

- JDK 21.
- Maven или Maven Wrapper.
- Spring Boot 4.1.2.
- PostgreSQL с подготовленными схемами и таблицами.
- API-ключ НСИ Минздрава.
- Доступ к `https://nsi.rosminzdrav.ru/port`.
- Хранилище доверенных сертификатов формата PKCS12.
- Поддержка нативного TLS-провайдера BoringSSL при использовании стандартного HTTP-клиента.

## Установка и подключение

### 1. Клонирование репозитория

```bash
git clone https://github.com/Yeaoke/DictionaryControllerModule.git
cd DictionaryControllerModule
```

### 2. Сборка библиотеки

Windows:

```powershell
.\mvnw.cmd clean install
```

Linux / macOS:

```bash
./mvnw clean install
```

После успешной сборки библиотека будет установлена в локальный Maven-репозиторий.

### 3. Добавление зависимости

Добавьте зависимость в `pom.xml` принимающего приложения.

```xml
<dependency>
    <groupId>com.example.app</groupId>
    <artifactId>conrollerversion</artifactId>
    <version>0.0.1-SNAPSHOT</version>
</dependency>
```

Для использования библиотеки на других машинах необходимо установить её локально или опубликовать в доступном Maven-репозитории.

### 4. Импорт конфигурации

```java
import com.example.app.config.DictionaryLoaderConfiguration;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Import;

@Configuration(proxyBeanMethods = false)
@Import(DictionaryLoaderConfiguration.class)
public class DictionariesConfiguration {
}
```

Принимающее приложение должно предоставлять следующие компоненты:

- `DataSource`
- `JdbcTemplate`
- JDBC-менеджер транзакций
- `WebClient.Builder`

Компоненты могут быть зарегистрированы средствами автоконфигурации Spring Boot.

## Конфигурация

### Настройка application.yaml

Пример конфигурации принимающего приложения:

```yaml
spring:
  config:
    import: classpath:nsi-dictionaries.yaml

  datasource:
    url: ${POSTGRES_URL}
    username: ${POSTGRES_USERNAME}
    password: ${POSTGRES_PASSWORD}
    driver-class-name: org.postgresql.Driver

nsi:
  minzdrav:
    base-url: https://nsi.rosminzdrav.ru/port
    user-key: ${NSI_USER_KEY}
    trust-store: ${NSI_TRUST_STORE:certs/nsi-truststore.p12}
    trust-store-password: ${NSI_TRUST_STORE_PASSWORD}

dictionary:
  loading:
    page-size: 500
    jdbc-batch-size: 500
    max-concurrent-imports: 2
```

### Переменные окружения

| Переменная | Назначение |
|---|---|
| `POSTGRES_URL` | JDBC URL базы данных |
| `POSTGRES_USERNAME` | Имя пользователя PostgreSQL |
| `POSTGRES_PASSWORD` | Пароль пользователя PostgreSQL |
| `NSI_USER_KEY` | API-ключ НСИ Минздрава |
| `NSI_TRUST_STORE` | Путь к хранилищу сертификатов |
| `NSI_TRUST_STORE_PASSWORD` | Пароль хранилища сертификатов |

Пример настройки переменных окружения в PowerShell:

```powershell
$env:POSTGRES_URL="jdbc:postgresql://localhost:5432/dsa"
$env:POSTGRES_USERNAME="postgres"
$env:POSTGRES_PASSWORD="<database-password>"

$env:NSI_USER_KEY="<api-key>"
$env:NSI_TRUST_STORE="certs/nsi-truststore.p12"
$env:NSI_TRUST_STORE_PASSWORD="<truststore-password>"
```

Библиотека самостоятельно не загружает переменные из `.env`. Они должны быть переданы через окружение процесса, IDE или средства развёртывания.

Не сохраняйте действующие API-ключи, пароли и закрытые сертификаты в репозитории.

### Параметры загрузки

| Параметр | По умолчанию | Допустимые значения |
|---|---:|---:|
| `page-size` | 500 | 1–500 |
| `jdbc-batch-size` | 500 | 1–10 000 |
| `max-concurrent-imports` | 2 | 1–64 |

- `page-size` — количество записей, запрашиваемых за один HTTP-запрос.
- `jdbc-batch-size` — количество записей в одном пакете JDBC.
- `max-concurrent-imports` — максимальное количество одновременно выполняемых импортов в рамках одного экземпляра координатора.

### Настройка HTTP-клиента

Стандартный HTTP-клиент использует Spring WebClient и Reactor Netty.

| Параметр | Значение |
|---|---:|
| Тайм-аут подключения | 10 секунд |
| Тайм-аут ответа | 100 секунд |
| Тайм-аут TLS-рукопожатия | 10 секунд |
| Максимальный размер буфера декодирования | 32 МБ |
| Формат хранилища сертификатов | PKCS12 |
| TLS-провайдер | BoringSSL |

Путь к хранилищу сертификатов указывается относительно рабочей директории приложения либо в абсолютном формате.

При необходимости принимающее приложение может предоставить собственный бин `WebClient` с именем `minzdravWebClient`. В этом случае стандартный HTTP-клиент библиотеки не создаётся.

## Использование

Основной точкой входа является `DictionaryImportService`.

Сигнатура метода загрузки:

```java
public Optional<DictionaryLoadResultDTO> load(
    String oid,
    Long userId
)
```

### Пример загрузки справочника

```java
import com.example.app.loading.dto.DictionaryLoadResultDTO;
import com.example.app.loading.services.DictionaryImportService;
import org.springframework.stereotype.Service;

import java.util.Optional;

@Service
public class DictionaryService {

    private final DictionaryImportService importService;

    public DictionaryService(DictionaryImportService importService) {
        this.importService = importService;
    }

    public Optional<DictionaryLoadResultDTO> loadDirectionType(Long userId) {
        return importService.load(
            "1.2.643.5.1.13.13.11.1009",
            userId
        );
    }
}
```

### Параметры метода

| Параметр | Тип | Описание |
|---|---|---|
| `oid` | `String` | Уникальный идентификатор справочника НСИ |
| `userId` | `Long` | Идентификатор пользователя, инициировавшего загрузку |

Пользователь должен существовать в `access_work.users_v`.

Метод выполняется синхронно и должен вызываться вне активной Spring-транзакции, поскольку использует `Propagation.NEVER`.

### Обработка результата

```java
var result = importService.load(
    "1.2.643.5.1.13.13.11.1009",
    userId
);

result.ifPresentOrElse(
    batch -> {
        System.out.println("Статус: " + batch.status());
        System.out.println("Версия: " + batch.newVersion());
        System.out.println("Получено: " + batch.rowsExtracted());
        System.out.println("Добавлено: " + batch.rowsInserted());
        System.out.println("Обновлено: " + batch.rowsUpdated());
        System.out.println("Удалено: " + batch.rowsDeleted());
        System.out.println("Отклонено: " + batch.rowsRejected());
    },
    () -> System.out.println("Справочник уже актуален")
);
```

### Статусы загрузки

| Результат | Описание |
|---|---|
| `Optional.empty()` | Требуемая версия уже загружена |
| `success` | Загрузка успешно завершена |
| `partial` | Загрузка завершена частично |
| `error` | Процедура зарегистрировала ошибку |

Ошибки конфигурации, сетевого взаимодействия, валидации и выполнения SQL также могут приводить к выбросу исключений.

### Структура результата

Объект `DictionaryLoadResultDTO` содержит информацию о выполненной загрузке.

| Поле | Описание |
|---|---|
| `batchId` | Идентификатор партии загрузки |
| `entityName` | Имя справочника |
| `dataSource` | Источник данных |
| `currentVersion` | Предыдущая версия |
| `newVersion` | Загружаемая версия |
| `status` | Статус выполнения |
| `startedAt` | Время начала загрузки |
| `finishedAt` | Время завершения загрузки |
| `rowsCurrent` | Количество записей до загрузки |
| `rowsCurrentDeleted` | Количество удалённых записей до загрузки |
| `rowsExtracted` | Количество извлечённых записей |
| `rowsRejected` | Количество отклонённых записей |
| `rowsInserted` | Количество добавленных записей |
| `rowsUpdated` | Количество обновлённых записей |
| `rowsDeleted` | Количество удалённых записей |
| `rowsNew` | Количество записей после загрузки |
| `rowsNewDeleted` | Количество удалённых записей после загрузки |
| `errorMessage` | Описание ошибки |

## Структура базы данных

Для хранения и обработки данных используется PostgreSQL.

Каждый справочник имеет промежуточную таблицу, целевую таблицу и соответствующую хранимую процедуру.

```mermaid
flowchart LR
    A["НСИ Минздрава"] --> B["Java-модуль"]
    B --> C[("Промежуточная таблица")]
    C --> D["Хранимая процедура"]

    D --> E[("Целевая таблица")]
    D --> F[("История загрузок")]
    D --> G[("Версии справочников")]
```

### Основные объекты

| Объект | Назначение |
|---|---|
| `data.dsa_raw_<entity>` | Промежуточное хранение полученных данных |
| `data.<entity>` | Хранение данных справочника |
| `data.dsa_loaded_version` | Хранение последних успешно загруженных версий |
| `data.dsa_load_batch` | История и статистика загрузок |
| `dsa_data_load.load_<entity>` | Процедура применения данных |

### Примеры справочников

| Справочник | Промежуточная таблица | Целевая таблица |
|---|---|---|
| Виды медицинских направлений | `data.dsa_raw_direction_type` | `data.direction_type` |
| Пол пациента | `data.dsa_raw_patient_sex` | `data.patient_sex` |
| Методы высокотехнологичного лечения | `data.dsa_raw_high_tech_treatment_method` | `data.high_tech_treatment_method` |

### Внешние зависимости базы данных

Принимающая информационная система должна предоставлять следующие объекты:

| Объект | Обязательные поля |
|---|---|
| `access_work.users_v` | `id`, `full_name` |
| `data.log_level` | `id`, `sys_name` |
| `data.system_log` | `log_date`, `log_level_id`, `record_details` |

В таблице `data.log_level` должны присутствовать уровни журналирования `info` и `warning`.

Для переданного идентификатора пользователя должна существовать ровно одна запись с заполненным полем `full_name`.

### Хранимые процедуры

Пример контракта процедуры загрузки:

```sql
CALL dsa_data_load.load_direction_type(
    7::bigint,
    '1.0'::varchar,
    'https://nsi.rosminzdrav.ru/port/rest/data'::varchar,
    NULL::bigint
);
```

Последний параметр является `INOUT`-параметром и возвращает идентификатор созданной партии загрузки.

Перед вызовом процедуры необходимо подготовить промежуточные данные. При стандартном использовании эту работу выполняет `DictionaryImportService`.

### Просмотр истории загрузок

```sql
SELECT
    id,
    entity_name,
    current_version,
    new_version,
    status,
    started_at,
    finished_at,
    rows_extracted,
    rows_inserted,
    rows_updated,
    rows_deleted,
    rows_rejected,
    error_message
FROM data.dsa_load_batch
ORDER BY started_at DESC
LIMIT 20;
```

### Просмотр загруженных версий

```sql
SELECT
    entity_name,
    version
FROM data.dsa_loaded_version
ORDER BY entity_name;
```

## Миграции

Для управления структурой базы данных используется Flyway.

Миграции расположены в директории [`deployment/migrations`](deployment/migrations).

| Версия | Назначение |
|---|---|
| V1 | Создание служебных таблиц загрузки |
| V2 | Создание целевых таблиц справочников |
| V3 | Подготовка метаданных `direction_type` |
| V4 | Создание процедуры загрузки `direction_type` |
| V5 | Создание промежуточных таблиц |
| V6 | Обновление контракта результата загрузки `direction_type` |
| V7 | Создание процедуры загрузки `patient_sex` |
| V8 | Восстановление процедур загрузки |
| V9 | Добавление процедур остальных справочников |
| V10 | Установка ограничений строковых полей |
| V11 | Уточнение ограничений на основании данных НСИ |

Пример конфигурации Flyway для отдельного запуска миграций:

```yaml
spring:
  flyway:
    enabled: true
    locations: filesystem:deployment/migrations
    default-schema: data
    schemas: data,dsa_data_load
    baseline-on-migrate: false
```

SQL-миграции расположены вне стандартной директории ресурсов JAR и должны поставляться отдельно.

При интеграции в приложение с существующей конфигурацией Flyway необходимо согласовать версии миграций и таблицу истории.

Изменения структуры базы данных следует оформлять новыми миграциями. Редактирование уже применённых миграций может привести к ошибкам проверки контрольных сумм.

Директория `deployment/reference-sql` содержит вспомогательные SQL-скрипты.

## Добавление нового справочника

Конфигурации справочников расположены в файле [`nsi-dictionaries.yaml`](src/main/resources/nsi-dictionaries.yaml).

Пример определения справочника:

```yaml
dictionaries:
  definitions:
    - oid: "1.2.643.5.1.13.13.11.1009"
      entity-name: direction_type
      staging-table: data.dsa_raw_direction_type
      target-table: data.direction_type
      procedure: dsa_data_load.load_direction_type
      key-columns: [id]
      sorting: ID

      columns:
        - source: ID
          target: id
          type: LONG
          required: true

        - source: NAME
          target: name
          type: STRING
          required: true
          max-length: 500

        - source: DOC
          target: doc
          type: STRING
          max-length: 5000

        - source: SORT
          target: sort
          type: DECIMAL
          precision: 10
          scale: 0
```

### Параметры определения

| Параметр | Описание |
|---|---|
| `oid` | Идентификатор справочника во внешней системе |
| `entity-name` | Внутреннее имя справочника |
| `staging-table` | Промежуточная таблица |
| `target-table` | Целевая таблица |
| `procedure` | Хранимая процедура загрузки |
| `key-columns` | Поля, определяющие уникальность записи |
| `sorting` | Поле сортировки при получении данных |
| `columns` | Сопоставление полей источника и базы данных |
| `source` | Имя поля в ответе НСИ |
| `target` | Имя столбца в PostgreSQL |
| `type` | Тип преобразуемого значения |
| `required` | Обязательность заполнения |
| `max-length` | Максимальная длина строки |
| `precision` | Общее количество цифр числового значения |
| `scale` | Количество цифр после десятичного разделителя |

### Порядок добавления

1. Получить паспорт нового справочника из НСИ.
2. Определить OID, ключевые поля и типы данных.
3. Добавить определение в `nsi-dictionaries.yaml`.
4. Создать Flyway-миграцию для промежуточной и целевой таблиц.
5. Реализовать хранимую процедуру применения данных.
6. Проверить соответствие конфигурации структуре PostgreSQL.
7. Выполнить тестовую загрузку.
8. Проверить результат и историю загрузок.

Если справочник использует уже поддерживаемые типы и правила преобразования, изменение Java-кода механизма загрузки не требуется.

## Тестирование

### Запуск модульных тестов

```bash
./mvnw clean test
```

### Запуск интеграционных тестов

```bash
./mvnw clean verify -Pintegration
```

### Запуск тестов в Windows

```powershell
.\mvnw.cmd clean test
```

```powershell
.\mvnw.cmd clean verify -Pintegration
```

Для выполнения интеграционных тестов, взаимодействующих с внешними системами, необходимо предварительно подготовить соответствующее окружение, подключение к PostgreSQL и параметры доступа к НСИ.

## Ограничения

- Источником данных является REST API НСИ Минздрава.
- Максимальный размер одного справочника составляет 100 000 записей.
- Справочники с нулевым количеством записей отклоняются при проверке паспорта.
- Полученный набор записей хранится в оперативной памяти до начала применения данных.
- По умолчанию допускается одновременная загрузка двух различных справочников на один экземпляр координатора.
- Повторный запуск загрузки одного OID в рамках одного координатора отклоняется.
- Метод импорта выполняется синхронно.
- Для работы необходимы внешние объекты базы данных принимающей системы.

### Справочники, требующие уточнения конфигурации

В следующих определениях присутствуют поля с префиксом `VERIFY_SOURCE_`:

| Справочник | OID |
|---|---|
| `foms_classification_criterion` | `1.2.643.5.1.13.13.99.3.6` |
| `foms_consilium_purpose` | `1.2.643.5.1.13.13.99.3.55` |
| `foms_payment_organization_details` | `1.2.643.5.1.13.13.99.3.43` |

Загрузка этих справочников блокируется на уровне `DictionaryRegistry` до подтверждения имён исходных полей по соответствующим паспортам НСИ.

## Источник данных

[Федеральный реестр нормативно-справочной информации Министерства здравоохранения Российской Федерации](https://nsi.rosminzdrav.ru/)
