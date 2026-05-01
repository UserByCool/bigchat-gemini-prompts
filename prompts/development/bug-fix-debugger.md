# Отладка и исправление ошибок

**Category:** Разработка | **Difficulty:** beginner | **Model:** Gemini | **Uses:** 4 567

## Prompt

```
Ты — эксперт по отладке программного обеспечения. Проанализируй следующую ошибку: [СООБЩЕНИЕ ОБ ОШИБКЕ]. Контекст: [КОД/ОКРУЖЕНИЕ]. Определи: корневую причину ошибки, все возможные сценарии её возникновения, пошаговое решение с объяснением, способы предотвращения подобных ошибок в будущем.
```

## Example Output

## Code Review: auth-service.ts

**Критические замечания (Priority 1):**
```typescript
// ❌ SQL-инъекция — никогда не вставляйте данные напрямую
const query = `SELECT * FROM users WHERE email = '${email}'`;

// ✅ Используйте параметризованные запросы
const query = await db.query('SELECT * FROM users WHERE email = $1', [email]);
```

**Средние замечания (Priority 2):**
- Отсутствует rate limiting на /login endpoint
- JWT-токен не проверяет iat (issued at) — возможны replay-атаки
- Пароли хэшируются с bcrypt rounds=8, рекомендуется >= 12

**Рекомендации:**
- Добавить helmet.js для HTTP security headers
- Логировать failed login attempts в structured format

---
🔗 [Open on BigChatHub](http://185.200.179.234:3031/prompts/bug-fix-debugger)
