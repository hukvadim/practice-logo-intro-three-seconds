# AGENTS.md — Коротка заставка з логотипом для YouTube-каналу

Завдання DevGuide: https://devguide.com.ua/practice/logo-intro-three-seconds · starter v1.0.0 · категорія: video

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- duration: Заставка триває не більше трьох секунд і має потрібну роздільність.
- logo-motion: Логотип чіткий, з’являється плавно й не перекриває наступний кадр.
- alpha-export: Прозорий WebM справді показує фон під логотипом.
- sound: Звуковий акцент тихий, його походження записано.
- transition: Перехід до наступного відео без зайвого чорного кадру.

Паспорт: `task.slug` = `logo-intro-three-seconds`, `task.version` = `1.0.0`.
