# 📘 Swagger — Документация API

Swagger используется в проекте KnowNet для автоматической генерации документации REST API.  

---

# Структура API:

```
[host]/api/docs/
  speed      — документация speed теста
  geolocation — документация геолокации
```

# Описание реализация создания API:

1.Существует отдельный swagger модуль '/swagger/swagger.module.ts'. 
2.'/swagger/swagger.module.ts' подлючается в main.ts с вызовом метода ```onApplication(app)```

```
async function bootstrap() {
	const app = await NestFactory.create(AppModule);

	ModuleSwagger.onApplication(app);
}
```

Этот onApplication инициализируют конфиги модулей endpoints. То есть на каждый endpont билдится документ свагера.


