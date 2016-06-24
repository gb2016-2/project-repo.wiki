Данный интерфейс позволяет пользователям получать общую и ежедневную статистику.
Пример url: http://site.ru/webapi.php
Вызовы для интерфейса пользователя:
 1.Для вывода всех записей используется метод GET с параметрами: site.
  Например http://site.ru/webapi?site=lenta.ru
 2.Для вывода по критериям используется метод GET с параметрами: site, date, person.
  Например http://site.ru/webapi?site=lenta.ru&date=date&person=медведев
Вызовы для интерфейса администратора:
 1.Для добавления записей используется метод POST с параметрами: site || person, action.
  Например site = lenta.ru  person = "медведев"  action = create
 2.Для удаления записей используется метод POST с параметрами: site || person, action, id.
  Например site = lenta.ru  person = "медведев"  action = delete  id = 4
 3.Для изменения записей используется метод POST с параметрами: site || person, action, id.
  Например site = lenta.ru  person = "медведев"  action = put  id = 4