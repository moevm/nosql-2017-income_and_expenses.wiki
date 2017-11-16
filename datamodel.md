## Модель данных
### a.	Нереляционная модель данных (для вашей СУБД)
### I. Графическое представление

![](https://pp.userapi.com/c841637/v841637047/358e4/22SQBejPEc8.jpg)

### II. Описание назначений коллекций, типов данных и сущностей
В данной БД коллекции представляют собой годы , состоящие из месяцев, и месяцы, состоящие из дней , ожидаемого дохода за месяц(income) и суммы, которую необходимо накопить(sum_to_acum). Дни имеют 4 поля – дата(date), ожидаемый расход за день(exp_expence), непредвиденный расход за день(unexp_expence) и непредвиденный доход за день(unexp_income). Дата имеет тип date, все виды расходов и доходов имеют тип integer. 
### III. Оценка удельного объема информации, хранимой в модели



    {
       “date” : 20 байт
       “exp_expence” : 8 байт
       “unexp_expence” : 8 байт
       “unexp_income” : 8 байт
    }

    {
       “income” : 8 байт
       “sum_to_acum” : 8 байт
    }
Итого 44 байта на день. В среднем месяц займет 44 * 31 + 16 = 940 байт.


### IV. Запросы к модели, с помощью которых реализуются сценарии использования
Внесение информации о доходах

    var collection = database.GetCollection<BsonDocument>("months");
    var result = await collection.ReplaceOneAsync(new BsonDocument("income", "20000"),new BsonDocument
    {
       ("income", "30000"
    };

Внесение информации о расходах

    var collection = database.GetCollection<BsonDocument>("months");
                var result = await collection.ReplaceOneAsync(new BsonDocument("date", "*today*"),
                    new BsonDocument
                    {
                        ("exp_expence", "3000")
                    };


Просмотр статистики

    var filter = new BsonDocument("date", "*today*");
                var month = await collection.Find(filter).ToListAsync();

Просмотр статистики за период

    var filter = new BsonDocument("$and", new BsonArray{
        new BsonDocument("date",new BsonDocument("$gt", 31.03.2013)),
        new BsonDocument("date",new BsonDocument("$lt", 31.04.13))
    });
    var month = await collection.Find(filter).ToListAsync();


## SQL модель
### На примере СУБД Access.
 
![](https://pp.userapi.com/c841637/v841637047/358ed/WMU38gQXdkU.jpg)

### Внесение информации о доходах

    UPDATE ‘month’ SET ‘income’ = 10000 WHERE ‘id’ = 1015
### Внесение информации о расходах

    UPDATE ‘day’ SET ‘exp_expence’ = 100 WHERE ‘date’ = 10.10.2017

### Просмотр статистики

    SELECT * FROM ‘day’ WHERE ‘date’ = 10.10.2017

### Просмотр статистики за период

    SELECT * FROM ‘day’ WHERE ‘date’ BETWEEN 20.10.2017 AND 25.10.2017  

### Сравнение моделей
Удельный объем информации - где данные занимают больший объем при прочих равных
При прочих равных условиях реляционная модель занимает больший объем данных.

### Вывод - что лучше, SQL или NoSQL модель
Нереляционная модель имеет преимущество по времени выполнения и объему запросов перед реляционной и, в рамка данной задачи, занимает меньший объем данных. Хотя превышение объема данных можно считать несущественным в условиях текущей производительности.
