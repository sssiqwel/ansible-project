# Ansible Project

## Структура проекта
- `ansible.cfg` - конфигурация Ansible
- `hosts` - список серверов
- `group_vars/` - переменные для групп
- `playbooks/` - сценарии автоматизации
- `roles/` - роли Ansible


```bash
ansible-playbook playbooks/01_nginx_install.yml --syntax-check
# Удалите все файлы и создадим заново
cd /workspaces/ansible-project
rm -f playbooks/02_user_management.yml
rm -f README.md
# Удалите все файлы и создадим заново
cd /workspaces/ansible-project
rm -f playbooks/02_user_management.yml
rm -f README.md
cd /workspaces/ansible-project
rm -f playbooks/02_user_management.yml
rm -f README.md
cd /workspaces/ansible-project && rm -f playbooks/02_user_management.yml && cat > playbooks/02_user_management.yml << 'EOF'
---
- name: "Управление пользователями"
  hosts: all
  become: yes
  vars:
    users:
      - name: "newadmin"
        groups: "sudo"
        password: "{{ '123' | password_hash('sha512') }}"
  
  tasks:
    - name: "Создание пользователя"
      user:
        name: "{{ item.name }}"
        groups: "{{ item.groups }}"
        password: "{{ item.password }}"
        shell: /bin/bash
        create_home: yes
      loop: "{{ users }}"
