&nbsp;&nbsp;&nbsp; Для хранения паролей аутентификации в плейбуках необходимо использовать шифрование для этой цели создан Ansible-Vault. Кратко опишем использование шифрованны[ пароkей при выполении плейбуков: </br>
1. Создаем файл с логином и паролем для доступа к хосту: </br>
`ansible-vault create cred` </br>
После введения пароля для защиты файла </br>
`New Vault password:` </br>
 `Confirm New Vault password:` </br>
открывается файл, в который мы вводим логин и пароль: </br>
`ansible_ssh_user: username`</br>
`ansible_ssh_pass: mypasswd`</br>
