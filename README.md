# tms-lesson2
1. Создал себе виртуальную машину на Ubuntu в системе виртуализации Proxmox с адресом 192.168.1.35
2. Подключился по SSH с помощью клиента MobaxTerm - от рута.
3. Установил утилиту `tree` командой `apt install tree`

    <img width="964" height="515" alt="Screenshot 2026-03-12 141411" src="https://github.com/user-attachments/assets/3a411aad-c2f1-43f8-820e-71dcd12d5833" />

4. Проверил, что  она установлена и где

   <img width="408" height="92" alt="Screenshot 2026-03-12 160853" src="https://github.com/user-attachments/assets/341db14a-f41a-4e0f-a2eb-f6602ca74de1" />

5. Вывел корневое дерево каталогов

   <img width="281" height="483" alt="Screenshot 2026-03-12 141500" src="https://github.com/user-attachments/assets/fc81719e-00cc-4b7c-a255-88cc4a640a63" />

6. Переключился на пользователя neurobotanica
7. В домашней директории этого пользователя создал каталог `dvps-tasks` командой `mkdir ~/dvps-tasks`
8. В каталоге `dvps-tasks` создал еще каталог `linux_01`
9. В каталоге `~/dvps-tasks/linux_01` создал файл `text-00`
    
   <img width="2180" height="1243" alt="Screenshot 2026-03-12 154521" src="https://github.com/user-attachments/assets/8f93a19b-9279-4b38-ba9d-03d2eb4ceaae" />

10. - Осмотрелся в текущей директории
    - Перешел в корневую директорию, убедился, что я там
    - Вернулся в доманюю директорию пользователя
    - Перешел в директорию `/var/log/`, осмотрелся там
    - Перешел в `/tmp` по относительному пути
    - Вернулся в доманюю директорию пользователя
    - Перешел в `/usr/share` по относительному пути, затем также по относительному пути в `/etc/ssh`
    - Перешел в `/usr/bin` по относительному пути
    - Вернулся в доманюю директорию пользователя

      <img width="604" height="827" alt="Screenshot 2026-03-12 155223" src="https://github.com/user-attachments/assets/ac5161bf-5514-4245-b1c0-a9cc362dfcfc" />
