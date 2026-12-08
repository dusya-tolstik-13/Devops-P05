# Devops-P05
Практическая работа №5. Работа с переменными в Ansible

Цель работы: изучение работы с переменными в Ansible, автоматизация установки NMAP, сканирования заданных целей, сбора и вывода результатов сканирования.

Ход выполнения работы

1. На управляющей виртуальной машине server-1 создала рабочий каталог ansible-lab5. Скопировала файл inventory.ini из предыдущей практической работы и проверила подключение к управляемой машине.

<img width="1162" height="768" alt="image" src="https://github.com/user-attachments/assets/9eec2c31-710b-42eb-8007-51ac142b2bdc" />


2. Создала файл targets.txt со списком целей для сканирования согласно заданию преподавателя. Проверила содержимое файла.

<img width="765" height="195" alt="image" src="https://github.com/user-attachments/assets/7cc066af-1b24-4b73-8158-819ab9534162" />


3. Создала первый вариант плейбука playbook.yml для установки NMAP, копирования файла со списком целей, запуска сканирования и сохранения результатов в переменную nmap_result. Для вывода результатов использовала модуль debug. Проверила синтаксис плейбука.

<img width="1768" height="835" alt="image" src="https://github.com/user-attachments/assets/08627824-d61e-436b-959d-2f9dd0a0e4c8" />

<img width="1183" height="122" alt="image" src="https://github.com/user-attachments/assets/618ef5f4-c0c8-4b99-be0b-e8442c1e1110" />


4. Для выполнения сканирования с трёх управляемых машин создала две дополнительные виртуальные машины в Yandex Cloud — server-3 и server-4. На каждой машине создала пользователя runner и настроила права sudo без пароля.

<img width="831" height="205" alt="image" src="https://github.com/user-attachments/assets/5e8dc92a-ccc2-4b86-af88-1250514e2ceb" />

<img width="708" height="113" alt="image" src="https://github.com/user-attachments/assets/6e862a90-dce5-4772-ab06-7f8c35f93149" />

<img width="835" height="226" alt="image" src="https://github.com/user-attachments/assets/6e1840de-e948-4be8-b99d-1fcee1c8b614" />

<img width="788" height="123" alt="image" src="https://github.com/user-attachments/assets/1c573ef9-4617-4008-a30c-6827973e43a6" />


5. Добавила IP-адреса новых виртуальных машин в файл inventory.ini. Проверила доступность всех трёх управляемых машин с помощью модуля Ansible ping. От всех машин получила ответ pong.

<img width="698" height="199" alt="image" src="https://github.com/user-attachments/assets/e74b1346-af36-4415-ba59-fdab023b4a86" />

<img width="992" height="631" alt="image" src="https://github.com/user-attachments/assets/a75e2af4-ed6f-4e52-9845-4bf9bed20217" />


6. Выполнила первый вариант плейбука на трёх управляемых виртуальных машинах. На всех машинах был установлен NMAP, скопирован список целей и выполнено сканирование порта 80. Получила результаты сканирования. Все задачи выполнены без ошибок.

<img width="1791" height="634" alt="image" src="https://github.com/user-attachments/assets/06871b8d-983a-4726-8688-2e2e7a6546ac" />

<img width="1789" height="801" alt="image" src="https://github.com/user-attachments/assets/23945069-42e6-4311-a62e-bb0719366ef3" />


7. Создала второй вариант плейбука playbook2.yml. Для чтения списка целей использовала функцию lookup, а для последовательного сканирования — цикл loop. Результаты сохранила в переменную scan_results.

8. Выполнила второй вариант плейбука на трёх управляемых виртуальных машинах. Получила отдельные результаты сканирования для каждой цели. Все задачи выполнены успешно.

<img width="1765" height="807" alt="image" src="https://github.com/user-attachments/assets/00af5988-b0d3-4a3b-bf77-eb8da7162b61" />

<img width="1536" height="685" alt="image" src="https://github.com/user-attachments/assets/d55b6ce3-0e74-4cc3-ad18-91638419e19f" />

<img width="1536" height="695" alt="image" src="https://github.com/user-attachments/assets/5418ca35-4e2d-4234-b570-a7b42defae70" />

9. Сравнила два варианта плейбука. В первом варианте файл со списком целей копируется на управляемые машины, после чего выполняется сканирование всего списка. Во втором варианте список целей считывается на управляющей машине, а цели передаются в качестве параметров с помощью цикла loop. Второй вариант не требует копирования файла на удалённые машины и позволяет отдельно обрабатывать результаты сканирования каждой цели.

Вывод: в ходе практической работы изучила работу с переменными, циклами и функцией lookup в Ansible. Научилась автоматизировать установку NMAP, запуск сканирования, сохранение и вывод его результатов. Реализовала и сравнила два варианта плейбука. Оба варианта успешно выполнены на трёх управляемых виртуальных машинах.
