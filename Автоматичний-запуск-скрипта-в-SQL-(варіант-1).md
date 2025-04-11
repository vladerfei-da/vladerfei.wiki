# Автоматичний запуск скрипта в SQL Server без SQL Server Agent
***
## 1. Перевірка чи встановлений sqlcmd

* Відкрити Command Prompt (Windows PowerShell).
* Вводимо команду:
`sqlcmd -?` [_Microsoft Documentation_](https://learn.microsoft.com/en-us/sql/tools/sqlcmd/sqlcmd-utility?view=sql-server-ver16&tabs=go%2Cwindows%2Cwindows-support&pivots=cs1-bash)

  ⚠️ **Увага!** _Якщо відобразилась довідка — перевірка пройдена. Якщо ні — треба встановити утиліту `sqlcmd `([_інструкція_](https://learn.microsoft.com/en-us/sql/tools/sqlcmd/sqlcmd-utility?view=sql-server-ver16&tabs=go%2Cwindows%2Cwindows-support&pivots=cs1-bash))._
***
## 2.  Створити _.sql_ файл із запитом

* Відкрий Блокнот (Notepad), або ж зберегти запит з SQL Server Management Studio. _Наприклад:_

```TRUNCATE TABLE dbo.test;

INSERT INTO dbo.test (country, mnt, revenue, prev_, percent_)
SELECT TOP 10
    [country],
    MONTH([date]) AS mnt,
    SUM([revenue]) AS revenue,
    LAG(SUM([revenue])) OVER (PARTITION BY [country] ORDER BY MONTH([date])) AS prev_,
    CASE 
        WHEN LAG(SUM([revenue])) OVER (PARTITION BY [country] ORDER BY MONTH([date])) = 0 THEN 1
        ELSE ROUND(
            (SUM([revenue]) - LAG(SUM([revenue])) OVER (PARTITION BY [country] ORDER BY MONTH([date])))
            / NULLIF(LAG(SUM([revenue])) OVER (PARTITION BY [country] ORDER BY MONTH([date])), 0),
        2)
    END AS percent_
FROM [dbo].[export_sql2]
GROUP BY [country], MONTH([date]);
```


* Зберегти файл, наприклад як: `C:\Scripts\script_test.sql`

***

## 3. Створити _*.bat_ файл для запуску SQL-запиту
* У цьому файлі буде збережена команда для запуску через `sqlcmd`. _Наприклад:_

`sqlcmd -S .\SQLEXPRESS -d MyDatabase -E -i "C:\Scripts\script_test.sql"`


> `-S` — ім’я сервера (для локального Express часто це .\SQLEXPRESS)

> `-d` — назва бази

> `-E` — використовує Windows-автентифікацію (можна замінити на -U і -P для логіна/пароля)

> `-i` — шлях до SQL-файлу


* Зберігаємо файл як `C:\Scripts\run_day.bat`
![image](https://github.com/user-attachments/assets/7d23dbf9-b2ca-4d8d-a8e5-d9ca28492650)

***

## 4. Налаштовуємо запуск через ![image](https://github.com/user-attachments/assets/0d4c7e27-1b98-4e66-a1aa-b54dffbe12e0)_(Windows Task Scheduler)_

* Відкрити Task Scheduler (Планувальник завдань).

![image](https://github.com/user-attachments/assets/fbfe7c06-7d05-4bce-a6ad-a99f4a91ca22)



* Обрати _Create Basic Task_.
<!--- скрін вікна 1 ----->
![image](https://github.com/user-attachments/assets/2481d526-73bd-4800-b291-99018f342ffc)

* Назва: Daily SQL Update
* Обрати період запуску скрипта (в даному випадку Daily), виставляємо час (наприклад, 2:50:00).
<!--- скрін вікна 2 ----->
![image](https://github.com/user-attachments/assets/c9ac78f6-c3be-45e1-942b-c61cadec3f03)


* Start a program > знайди свій run_day.bat
* Finish.

