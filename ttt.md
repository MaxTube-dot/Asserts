Илья, я проверил исходники Microsoft.AspNetCore.HttpLogging в ветках release/9.0 и release/10.0, а также реализацию Serilog и Serilog.Extensions.Logging.

Твои выводы относительно ограничений IHttpLoggingInterceptor верны. Причём в .NET 10 принципиально ничего не изменилось.

Но есть несколько нюансов, которые позволяют реализовать маскирование через Serilog. Один из них особенно важен с точки зрения утечки ПДн.

1. Краткие ответы на вопросы

Вопрос	Ответ
Получить буферизованный ResponseBody внутри OnResponseAsync	❌ Нет
Получить callback после формирования всего ответа	❌ Нет
Подменить встроенный ResponseBody через интерцептор	❌ Нет
Отключить логирование ResponseBody через интерцептор	✅ Да
Замаскировать JSON встроенными средствами HttpLogging	❌ Нет
Замаскировать строковый JSON через IDestructuringPolicy	❌ Напрямую нельзя
Замаскировать строковый JSON через ILogEventEnricher	✅ Да
Изменить свойства до передачи в Serilog sinks	✅ Да
Удалить EventId через enricher	✅ Да
Изменить SourceContext через enricher	✅ Да
Отфильтровать EventId через LoggerFilterRule	❌ Нет
Отфильтровать EventId через Serilog Filter	✅ Да
Сохранить две отдельные записи Request и Response с телами исключительно встроенными средствами	❌ Нет

2. Почему невозможно получить ResponseBody в интерцепторе

Проверенные исходники:

Класс	.NET 9	.NET 10
HttpLoggingMiddleware	GitHub⁠￼	GitHub⁠￼
ResponseBufferingStream	GitHub⁠￼	GitHub⁠￼
HttpLoggingInterceptorContext	GitHub⁠￼	GitHub⁠￼
HttpLoggingExtensions	GitHub⁠￼	GitHub⁠￼

Исходное содержимое HttpLoggingMiddleware.cs в проверенных ветках 9.0 и 10.0 полностью совпадает.

Порядок выполнения

sequenceDiagram
    participant M as HttpLoggingMiddleware
    participant I as Interceptor
    participant C as Controller
    participant B as ResponseBufferingStream
    participant S as Serilog
    M->>I: OnRequestAsync
    M->>S: Request
    M->>C: Invoke next
    C->>B: WriteAsync
    B->>I: OnResponseAsync
    Note over I: Тела ответа ещё нет
    B->>S: Response
    B->>B: Буферизация тела
    B-->>C: Запись ответа
    C-->>M: Завершение
    M->>S: ResponseBody

В ResponseBufferingStream.OnFirstWriteAsync() сначала вызывается LogResponseHeadersAsync(), внутри которого выполняются интерцепторы.

Только после этого OnFirstWriteCore() определяет, требуется ли буферизация тела ответа.

Это подтверждается как реализацией, так и документацией Microsoft. 

Следовательно, даже если написать собственный интерцептор и зарегистрировать его последним, это ничего не изменит.

Что всё-таки можно сделать

Можно отключить сбор тела до начала буферизации.

public ValueTask OnResponseAsync(
    HttpLoggingInterceptorContext context)
{
    context.Disable(HttpLoggingFields.ResponseBody);
    return ValueTask.CompletedTask;
}

Или изменить лимит.

context.ResponseBodyLogLimit = 4096;

Это позволяет реализовать условное логирование в зависимости от:

* HTTP-статуса;
* Content-Type;
* пути запроса;
* метаданных endpoint;
* заголовков ответа.

Однако содержимое самого тела в этот момент недоступно.

3. Что на самом деле меняет CombineLogs

Здесь есть важный нюанс для твоего существующего enricher.

CombineLogs = false

Встроенная middleware потенциально формирует следующие события.

EventId	EventName	Свойства
1	RequestLog	Method, Path, QueryString и другие
2	ResponseLog	StatusCode, заголовки
3	RequestBody	Body, Status
4	ResponseBody	Body
8	Duration	Duration

Обрати внимание, что в EventId 3 и 4 свойство называется именно Body.

В исходниках шаблоны определены следующим образом.

"RequestBody: {Body}{Status}"
"ResponseBody: {Body}"

Это подтверждается исходным кодом HttpLoggingExtensions. 

Поэтому твой текущий enricher, обрабатывающий исключительно RequestBody и ResponseBody, такие события пропустит.

CombineLogs = true

Формируется одно событие.

EventId	EventName
9	RequestResponseLog

В нём уже присутствуют свойства:

{
  "Method": "POST",
  "Path": "/api/users",
  "StatusCode": 200,
  "RequestBody": "{\"password\":\"123456\"}",
  "RequestBodyStatus": "[Completed]",
  "ResponseBody": "{\"phone\":\"79991234567\"}",
  "Duration": 123.45
}

Добавление тел происходит в finally после выполнения _next(context) и интерцепторов. 

CombineLogs не меняет момент вызова OnResponseAsync. Он меняет момент публикации и состав события.

4. Можно ли использовать IDestructuringPolicy

Напрямую для встроенных тел — нет.

Твой текущий механизм работает примерно следующим образом.

context.AddParameter(
    "@RequestBody",
    JToken.Parse(body));

Мост Serilog.Extensions.Logging обнаруживает @ и передаёт объект на деструктуризацию.

В результате вызывается твоя политика.

flowchart TD
    A["@RequestBody + JToken"] --> B[SerilogLogger]
    B --> C[Destructuring]
    C --> D[IDestructuringPolicy]
    D --> E[Маскирование]
    E --> F[Stringify Enricher]
    F --> G[Sink]

Встроенный HttpLogging передаёт обычный string.

Для Serilog это уже скалярное значение ScalarValue. Пользовательская политика деструктуризации JSON-объектов здесь не вызывается.

Поведение обработки @, {OriginalFormat} и формирования свойств можно посмотреть непосредственно в SerilogLogger.PrepareWrite(). 

При этом существующую политику можно переиспользовать, если внутри enricher преобразовать строку обратно в JToken и передать его в ILogEventPropertyFactory.

5. Маскирование через ILogEventEnricher

Это поддерживаемый механизм Serilog для изменения события перед передачей в sinks.

В реализации Serilog.Core.Logger⁠￼ метод Dispatch() сначала выполняет enrichment, затем передаёт событие в _sink.Emit().

flowchart TD
    A[HttpLoggingMiddleware] --> B[Microsoft ILogger]
    B --> C[SerilogLogger]
    C --> D[Создание LogEvent]
    D --> E[Masking Enricher]
    E --> F[Stringify Enricher]
    F --> G[Filters]
    G --> H[Console]
    G --> I[Elasticsearch]
    G --> J[Seq]

Пример реализации с переиспользованием твоего IDestructuringPolicy

using Newtonsoft.Json.Linq;
using Serilog.Core;
using Serilog.Events;
public sealed class HttpBodyMaskingEnricher
    : ILogEventEnricher
{
    private const string HttpLoggingSource =
        "Microsoft.AspNetCore.HttpLogging.HttpLoggingMiddleware";
    private const string Redacted = "[REDACTED]";
    public void Enrich(
        LogEvent logEvent,
        ILogEventPropertyFactory propertyFactory)
    {
        if (!logEvent.Properties.TryGetValue(
                "SourceContext", out var source)
            || source is not ScalarValue { Value: string category }
            || category != HttpLoggingSource)
        {
            return;
        }
        // Возможная копия отформатированного сообщения.
        logEvent.RemovePropertyIfPresent("HttpLog");
        Mask(logEvent, propertyFactory, "RequestBody");
        Mask(logEvent, propertyFactory, "ResponseBody");
        Mask(logEvent, propertyFactory, "Body");
    }
    private static void Mask(
        LogEvent logEvent,
        ILogEventPropertyFactory propertyFactory,
        string propertyName)
    {
        if (!logEvent.Properties.TryGetValue(
                propertyName, out var value))
        {
            return;
        }
        if (value is not ScalarValue { Value: string rawBody })
        {
            return;
        }
        // Сначала убираем исходное значение.
        logEvent.AddOrUpdateProperty(
            new LogEventProperty(
                propertyName,
                new ScalarValue(Redacted)));
        if (string.IsNullOrWhiteSpace(rawBody))
        {
            return;
        }
        try
        {
            var token = JToken.Parse(rawBody);
            var maskedProperty = propertyFactory.CreateProperty(
                propertyName,
                token,
                destructureObjects: true);
            logEvent.AddOrUpdateProperty(maskedProperty);
        }
        catch (Exception)
        {
            // Оставляем [REDACTED].
            // Исходное тело и текст исключения не логируем.
        }
    }
}

Здесь ключевой участок:

propertyFactory.CreateProperty(
    propertyName,
    token,
    destructureObjects: true);

Он позволяет повторно задействовать зарегистрированные политики деструктуризации.

Далее твой существующий StringifyEnricher может преобразовать полученную структуру обратно в строку. Для режима CombineLogs = false ему потребуется также поддержка свойства Body.

Важное ограничение

Этот пример предполагает, что твоя политика гарантированно обрабатывает все передаваемые типы JToken.

Если политика вернёт false, Serilog может применить стандартную деструктуризацию и сохранить незамаскированные значения.

Для банковского приложения я бы вынес сам алгоритм маскирования в отдельный сервис.

public interface IJsonMaskingService
{
    JToken Mask(JToken token);
}

И использовал его в обеих реализациях.

flowchart TD
    A[IDestructuringPolicy] --> C[IJsonMaskingService]
    B[ILogEventEnricher] --> C
    C --> D[Единые правила маскирования]

Так можно явно контролировать результат маскирования независимо от fallback-поведения Serilog.

6. Обнаруженный риск утечки через HttpLog

Это особенно важный момент, который легко пропустить.

Я проверил реализацию двух классов:

* Microsoft.AspNetCore.HttpLogging.HttpLog⁠￼
* SerilogLogger⁠￼

Встроенный HttpLog реализует:

IReadOnlyList<KeyValuePair<string, object?>>

При этом его ToString() формирует текстовое представление всех параметров события.

Serilog.Extensions.Logging при отсутствии {OriginalFormat} для такого негeneric-типа может создать дополнительное свойство с именем типа и результатом форматирования. 

В итоге теоретически можно получить следующее событие.

{
  "RequestBody": "{\"password\":\"***\"}",
  "ResponseBody": "{\"phone\":\"***\"}",
  "HttpLog": "Request and Response:\nRequestBody: {\"password\":\"123456\"}\nResponseBody: {\"phone\":\"79991234567\"}"
}

Ты замаскировал оба свойства, но исходные данные остались в HttpLog.

Поэтому твой подход с {OriginalFormat} полезен ещё и с этой точки зрения.

context.AddParameter(
    "{OriginalFormat}",
    "HTTP {Method} {Path} responded {StatusCode}");

Для проверенной реализации моста это предотвращает создание дополнительного форматированного свойства.

Но я бы всё равно проверял полное сериализованное событие интеграционным тестом на установленной у тебя версии Serilog.Extensions.Logging.

7. Как это совместить с ReadFrom.Configuration

Никакого конфликта здесь нет.

var logger = new LoggerConfiguration()
    .ReadFrom.Configuration(builder.Configuration)
    .Destructure.With<JsonDestructuringPolicy>()
    .Enrich.With<HttpBodyMaskingEnricher>()
    .Enrich.With<HttpBodyStringifyEnricher>()
    .CreateLogger();
builder.Logging.ClearProviders();
builder.Logging.AddSerilog(
    logger,
    dispose: true);

ReadFrom.Configuration() добавляет настройки в тот же объект LoggerConfiguration. 

Даже если в appsettings.json уже определены sinks, зарегистрированный после ReadFrom.Configuration() корневой enricher будет выполнен до передачи события этим sinks.

Например, конфигурацию можно оставить такой.

{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "Microsoft.AspNetCore.HttpLogging.HttpLoggingMiddleware": "Information"
      }
    },
    "Enrich": [
      "FromLogContext"
    ],
    "WriteTo": [
      {
        "Name": "Console"
      }
    ]
  }
}

Где важен порядок

.Enrich.With<HttpBodyMaskingEnricher>()
.Enrich.With<HttpBodyStringifyEnricher>()

Сначала маскирование, затем преобразование в строку.

Если существующий StringifyEnricher уже регистрируется через appsettings.json, потребуется изменить порядок его регистрации.

8. Почему enricher не даёт абсолютной гарантии отсутствия утечки ПДн

Есть три проблемы.

8.1. Другие провайдеры Microsoft.Extensions.Logging

При использовании Serilog.Extensions.Logging возможна следующая конфигурация.

flowchart TD
    A[HttpLoggingMiddleware] --> B[ILogger]
    B --> C[ConsoleLoggerProvider]
    B --> D[DebugLoggerProvider]
    B --> E[SerilogLoggerProvider]
    C --> F[Исходные ПДн]
    D --> G[Исходные ПДн]
    E --> H[Masking Enricher]
    H --> I[Замаскированные данные]

Serilog не может изменить данные, которые Microsoft.Extensions.Logging передаёт другим провайдерам.

Поэтому необходимо проверить состав провайдеров и при необходимости использовать:

builder.Logging.ClearProviders();

8.2. Исключения внутри enricher

Serilog перехватывает исключения enrichment и может продолжить передачу события в sink. Более того, диагностический SelfLog способен включить представление проблемного события.

Поэтому такой код потенциально опасен.

var token = JToken.Parse(rawBody);
logEvent.AddOrUpdateProperty(
    CreateMaskedProperty(token));

Если парсинг упадёт, исходная строка останется в событии.

Именно поэтому в примере выше я сначала устанавливаю [REDACTED].

8.3. Ограничения размера тела

Например:

options.ResponseBodyLogLimit = 4096;

При ответе размером 20 КБ middleware может передать обрезанный JSON.

{
  "phone": "79991234567",
  "password": "secret",
  "items": [

Такой JSON невозможно нормально распарсить.

Ситуация	Безопасное поведение
Валидный JSON	Маскировать
Обрезанный JSON	[REDACTED]
Некорректный JSON	[REDACTED]
Неизвестный формат	[REDACTED]
Ошибка маскирования	[REDACTED]
Неизвестная структура с потенциальными ПДн	Отбросить либо применить строгий список разрешённых полей

Для банковского сервиса я бы придерживался принципа fail closed. Если безопасность содержимого нельзя подтвердить, тело не логируется.

9. Можно ли удалить EventId и заменить SourceContext

Да, внутри Serilog это обычные свойства события.

logEvent.RemovePropertyIfPresent("EventId");

Для изменения SourceContext:

logEvent.AddOrUpdateProperty(
    new LogEventProperty(
        "SourceContext",
        new ScalarValue("MyCompany.HttpLogging")));

Можно также удалить ненужные свойства.

logEvent.RemovePropertyIfPresent("RequestBodyStatus");
logEvent.RemovePropertyIfPresent("PathBase");
logEvent.RemovePropertyIfPresent("Method");

Или переименовать существующие.

if (logEvent.Properties.TryGetValue(
        "StatusCode", out var statusCode))
{
    logEvent.AddOrUpdateProperty(
        new LogEventProperty(
            "ResponseStatusCode",
            statusCode));
    logEvent.RemovePropertyIfPresent("StatusCode");
}

При этом изменение SourceContext не повлияет на уже выполненную проверку минимального уровня логирования.

Также не стоит удалять свойства, которые используются в шаблоне сообщения, без соответствующей корректировки шаблона.

10. Можно ли отфильтровать EventId 4 через LoggerFilterRule

Нет.

Сигнатура делегата LoggerFilterRule.Filter выглядит следующим образом.

Func<string?, string?, LogLevel, bool>

Он получает:

* имя провайдера;
* категорию логирования;
* уровень логирования.

EventId в сигнатуре отсутствует. Это ограничение самого Microsoft.Extensions.Logging. 

Причина в том, что проверка возможности логирования выполняется ещё до передачи конкретного события в ILogger.Log().

Вариант через Serilog

.Filter.ByExcluding(logEvent =>
{
    const string category =
        "Microsoft.AspNetCore.HttpLogging.HttpLoggingMiddleware";
    if (!logEvent.Properties.TryGetValue(
            "SourceContext", out var source)
        || source is not ScalarValue { Value: string name }
        || name != category)
    {
        return false;
    }
    return logEvent.Properties.TryGetValue(
               "EventId", out var eventId)
           && eventId is StructureValue structure
           && structure.Properties.Any(p =>
               p.Name == "Id"
               && p.Value is ScalarValue { Value: 4 });
})

Для твоего формата EventId:

{
  "EventId": {
    "Id": 4,
    "Name": "ResponseBody"
  }
}

такой фильтр подходит.

Вариант через appsettings.json

При использовании пакета Serilog.Expressions:

{
  "Serilog": {
    "Using": [
      "Serilog.Expressions"
    ],
    "Filter": [
      {
        "Name": "ByExcluding",
        "Args": {
          "expression": "SourceContext = 'Microsoft.AspNetCore.HttpLogging.HttpLoggingMiddleware' and EventId.Id = 4"
        }
      }
    ]
  }
}

Но здесь есть два ограничения.

* Фильтр влияет только на соответствующий Serilog pipeline.
* Если enricher ранее удалил EventId или изменил SourceContext, выражение перестанет срабатывать.

Кроме того, если ты хочешь полностью исключить EventId 4, проще вообще не включать HttpLoggingFields.ResponseBody.

11. Какие архитектурные варианты у тебя есть

Я бы рассматривал четыре варианта.

Критерий	Встроенный HttpLogging + Enricher	HttpLogging + собственный захват ответа	Собственная middleware	Собственный ILoggerProvider
Встроенный HttpLogging	✅	✅	❌	✅
Две записи Request/Response с телами	❌	✅*	✅	Требуется объединение
Переиспользование маскирования	✅	✅	✅	✅
Сохранение старых шаблонов	Частично	✅	✅	✅
Сохранение EventHash	Зависит от шаблона	✅	✅	✅
ПДн не попадают в ILogger до маскирования	❌	✅*	✅*	❌
Отсутствие собственной работы с потоками	✅	❌	❌	✅
Сложность сопровождения	Низкая	Средняя	Средняя	Высокая

* При условии, что маскирование выполняется до вызова логирования, а запись ответа создаётся после захвата тела.

12. Что я бы рекомендовал конкретно тебе

Учитывая, что это банковский сервис, у тебя есть существующее маскирование, ELK, требования к шаблонам сообщений и EventHash, я вижу два разумных варианта.

Вариант A. Если можно изменить формат логов

Использовать встроенный HttpLogging.

builder.Services.AddHttpLogging(options =>
{
    options.LoggingFields =
        HttpLoggingFields.RequestMethod |
        HttpLoggingFields.RequestPath |
        HttpLoggingFields.ResponseStatusCode |
        HttpLoggingFields.RequestBody |
        HttpLoggingFields.ResponseBody;
    options.CombineLogs = true;
    options.RequestBodyLogLimit = 16 * 1024;
    options.ResponseBodyLogLimit = 16 * 1024;
});
builder.Services
    .AddHttpLoggingInterceptor<CustomHttpLoggingInterceptor>();

Далее:

* единое событие EventId 9;
* собственный {OriginalFormat};
* маскирование через Serilog enricher;
* преобразование структур в строки;
* удаление лишних свойств;
* проверка всех зарегистрированных провайдеров.

Это позволяет действительно отказаться от собственной middleware.

Недостаток — исходные ПДн всё равно проходят через Microsoft.Extensions.Logging и попадают в первоначальный объект LogEvent.

Вариант B. Если требования к безопасности и совместимости обязательны

Отключить встроенное логирование тел.

builder.Services.AddHttpLogging(options =>
{
    options.LoggingFields =
        HttpLoggingFields.RequestMethod |
        HttpLoggingFields.RequestPath |
        HttpLoggingFields.ResponseStatusCode;
    options.CombineLogs = false;
});

Сохранить собственный механизм захвата ответа с ограниченным буфером и отдельной публикацией замаскированного события после выполнения следующего компонента pipeline.

При таком подходе нужно также подавить раннюю встроенную запись ответа, если требуется ровно одна запись Response.

Однако возникает закономерный вопрос, сколько пользы остаётся от перехода на встроенную middleware, если основную логику захвата, маскирования и формирования ответа всё равно приходится поддерживать самостоятельно.

⸻

Мой итоговый вывод

Я бы в твоём случае не заменял существующую middleware на встроенную, если обязательны все текущие требования.

У вас одновременно нужны:

1. Две отдельные записи Request и Response.
2. Тела внутри соответствующих записей.
3. Маскирование до передачи данных в логирование.
4. Сохранение MessageTemplate и EventHash.
5. Сохранение существующего состава свойств.
6. Отсутствие дополнительных событий.
7. Контролируемое поведение при ошибках маскирования.

Встроенный HttpLogging в ASP.NET Core 9 и 10 не предоставляет необходимых точек расширения для выполнения всех этих требований.

Если цель задачи — сократить количество собственного кода, я бы оставил небольшую специализированную middleware для захвата тел, вынес маскирование в общий сервис и сохранил существующий Serilog pipeline.

Если же допустим переход на одно объединённое событие и маскирование непосредственно перед sinks, тогда CombineLogs = true + собственный ILogEventEnricher — наиболее практичный вариант миграции.

Выводы основаны на проверке исходников. Предложенные примеры я не запускал с твоей конкретной реализацией IDestructuringPolicy и установленными версиями пакетов.