# Лабораторная #2
Выполнил: Шмаль Константин Иванович ИЭ-25

<div align="center">
  
  # 1. Создание пользователей и групп:
  <p> o	Создал трех новых пользователей: admin, user1, user2 </p>
  <div display="flex">
    <img width="50%" height="50%" alt="image" src="Лаба 2/lab2_1.png" />
    <img width="40%" height="40%" alt="image" src="Лаба 2/lab2_2.png" />
  </div>
  <p> o	Создал две группы: developers и testers. Добавил в них соответствующих пользователей. </p>
  <img width="70%" height="70%" alt="image" src="Лаба 2/lab2_3.png" />

  
  # 2. Настройка прав доступа:
  <p> o	Создал каталог /home/admin/data и /home/admin/logs. </p>
  <p> o	Настроил права доступа к этим каталогам: </p>
  <p> -Может редактировать файлы в data (только admin) </p>
  <p> -Может читать и писать в logs (группа developers) </p>
  <div display="flex">
    <img width="45%" height="45%" alt="image" src="Лаба 2/lab2_4.png" />
    <img width="45%" height="45%" alt="image" src="Лаба 2/lab2_5.png" />
  </div>
  
  # 3. Изучение команд для работы с пользователями:
  <p> o	Изучил команды: useradd, usermod, groupadd, passwd, chown, chmod. </p>
  <p> o	Изменил пароль для пользователя user1. </p>
  <p> o	Заблокировал учетную запись пользователя user2. </p>
  <img width="70%" height="70%" alt="image" src="Лаба 2/lab2_6.png" />
  
  # 4. Мониторинг активности пользователей:
  <p> o	Использовал команды who, w, last для мониторинга активности пользователей. </p>
  <img width="70%" height="70%" alt="image" src="Лаба 2/lab2_7.png" />
  <div align="left">
    <p> FROM - откуда подключен пользователь (локально, сеть) </p>
    <p> TTY - где проходит ссесия (ВМ, рабочий стол, SSH) </p>
    <p> IDLE - время простоя </p>
    <p> @LOGIN - время входа </p>
    <p> WHAT — команда или программа, которую пользователь выполняет прямо сейчас </p>
    <p> JCPU — общее процессорное время, которое потратили все процессы, запущенные в этой сессии с момента входа (включая фоновые) </p>
    <p> PCPU — процессорное время, которое потратил текущий процесс. (? = ОЧЕНЬ мало) </p>
    
  </div>

  # 5. Автоматизация управления пользователями:
  <p> o	Создал bash-скрипт, который автоматически создает пользователей и группы из текстового файла с заранее заданными именами. </p>
  <img width="70%" height="70%" alt="image" src="Лаба 2/lab2_8.png" />
  <img width="70%" height="70%" alt="image" src="Лаба 2/lab2_9.png" />
  <img width="70%" height="70%" alt="image" src="Лаба 2/lab2_10.png" />
  <img width="70%" height="70%" alt="image" src="Лаба 2/lab2_11.png" />
  <img width="70%" height="70%" alt="image" src="Лаба 2/lab2_12.png" />
</div>
