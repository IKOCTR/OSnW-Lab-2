# Лабораторная #2
Выполнил: Шмаль Константин Иванович ИЭ-25

<div align="center">
  
  # 1. Создание пользователей и групп:
  <p> o	Создал трех новых пользователей: admin, user1, user2 </p>
  <div display-flex="flex">
    <img width="70%" height="60%" alt="image" src="Лаба 2/lab2_1.png" />
    <img width="70%" height="40%" alt="image" src="Лаба 2/lab2_2.png" />
  </div>
  <p> o	Создал две группы: developers и testers. Добавил в них соответствующих пользователей. </p>
  <img width="70%" height="70%" alt="image" src="Лаба 2/lab2_3.png" />

  
  # 2. Настройка прав доступа:
  <p> o	Создал каталог /home/admin/data и /home/admin/logs. </p>
  <p> o	Настроил права доступа к этим каталогам: </p>
  <p> -Может редактировать файлы в data (только admin) </p>
  <p> -Может читать и писать в logs (группа developers) </p>
  <img width="70%" height="70%" alt="image" src="https://github.com/IKOCTR/Labs_OC_and_Webs/blob/main/Lab1_2.png" />
  
  # 3. Изучение команд для работы с пользователями:
  <p> o	Изучил команды: useradd, usermod, groupadd, passwd, chown, chmod. </p>
  <p> o	Изменил пароль для пользователя user1. </p>
  <img width="70%" height="70%" alt="image" src="https://github.com/IKOCTR/Labs_OC_and_Webs/blob/main/Lab1_6.png" />
  <p> o	Заблокировал учетную запись пользователя user2. </p>
  <img width="70%" height="70%" alt="image" src="https://github.com/IKOCTR/Labs_OC_and_Webs/blob/main/Lab1_6.png" />
  
  # 4. Мониторинг активности пользователей:
  <p> o	Использовал команды who, w, last для мониторинга активности пользователей. </p>
  <img width="70%" height="70%" alt="image" src="https://github.com/IKOCTR/Labs_OC_and_Webs/blob/main/Lab1_6.png" />

  # 5. Автоматизация управления пользователями:
  <p> o	Создал bash-скрипт, который автоматически создает пользователей и группы из текстового файла с заранее заданными именами. </p>
  <img width="70%" height="70%" alt="image" src="https://github.com/IKOCTR/Labs_OC_and_Webs/blob/main/Lab1_6.png" />
</div>
