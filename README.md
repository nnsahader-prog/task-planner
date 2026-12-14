# Планировщик задач
Учебный настольный планировщик задач с локальным хранением в H2, календарным представлением и напоминаниями.

Требования
Java: JDK 17+ (в pom.xml задан <maven.compiler.release>17</maven.compiler.release>; сборка совместима с JDK 21). Для запуска достаточно JRE 17+.

Сборка и запуск
Windows, из корня проекта:

mvnw.cmd clean package
run.bat
mvnw.cmd clean package — сборка, готовый JAR: target\task-planner.jar.
run.bat — запуск без сборки (при необходимости соберёт проект через Maven Wrapper).
Запуск JAR: java -jar target\task-planner.jar.

Готовая exe-сборка (jpackage): TaskPlanner\TaskPlanner.exe.

Где данные
через exe: %LOCALAPPDATA%\TaskPlanner\data

напоминания (дата и время)
календарь (День / Неделя / Месяц / Год)
фильтры и сортировка
экспорт/импорт JSON
профили пользователей
возможность создать упоминание через двойное нажатие на дату, через ПКМ в задачах , и в верхней шапке.
рабочие уведомления связанные с windows
