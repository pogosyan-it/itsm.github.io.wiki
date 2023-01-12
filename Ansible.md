# Ansible
1. [Установка](#install)
2. [Ad-hoc commands](#adhoc)
3. [Ansible-vault](#vault)
## Ansible-vault <a name="vault"></a>
&nbsp;&nbsp;&nbsp; Для хранения паролей аутентификации в плейбуках необходимо использовать шифрование. Для этой цели существует Ansible-Vault. Кратко опишем использование шифрованных паролей при выполении плейбуков: <br/>
1. Создаем файл с логином и паролем для доступа к хосту: <br/>
**`ansible-vault create cred`** <br/>
После введения пароля для защиты файла <br/>
`New Vault password:` <br/>
 `Confirm New Vault password:` <br/>
открывается файл, в который мы вводим логин и пароль: <br/>
`ansible_ssh_user: username`<br/>
`ansible_ssh_pass: mypasswd`<br/>

2. Чтобы посмотреть или изменить данные: <br/>
**`ansible-vault view cred`** <br/>
**`ansible-vault edit cred`** <br/>

3. В сам файл плейбука добавляем следующие строки (выделены жирным): <br/>
   `- hosts: all` <br/>
  `gather_facts: true` <br/>
  **`vars_files:`** <br/>
&nbsp;&nbsp;&nbsp;    **`- cred`** <br/>

4. Дале запускаем плейбук: <br/>
  **`ansible-playbook playbook.yml --ask-vault-pass`** <br/>
При запуске попросит ввести пароль, колторый был введен при создании файла `cred` (см. пункт 1). <br/>
5. Можно сделать так, чтобы не приходилось вводить пароль от vault-файла. Для этого сперва нужно создать зашифрованный плейбук: <br/>
`ansible-vault create playbook.yml`  <br/>
затем, пароль от vault файла поместить в текстовый файл vault_pass.txt и дать права ему `root:root 600`. После чего запустить командой: <br/>
**`ansible-playbook --vault-password-file=vault_pass.txt playbook.yml`**



