# Промпт: ревью архитектуры backend

```text
Проведи архитектурное ревью backend на ASP.NET Core:
- где добавить Redis cache;
- какие операции вынести в async workers;
- какие лимиты и circuit breakers поставить на внешние интеграции;
- как организовать health checks и readiness probes в k8s.
Вывод:
1) список проблем по severity;
2) целевая схема потоков;
3) пошаговый план внедрения;
4) список метрик наблюдаемости (latency, errors, saturation).
```
