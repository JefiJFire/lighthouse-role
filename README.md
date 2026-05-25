# Ansible Role: Vector

Устанавливает Lighouse и Nginx, и производит их первичную настройку. 

## Requirements

- Ansible 2.20 или новее.
- Целевая система: Debian/Ubuntu.

## Role Variables

Отсутствуют.

## Dependencies

Роль не зависит от других ролей. Требуется только стандартный набор модулей Ansible: `apt`, `git`, `file`, `template` и `systemd`.

## Example Playbook

```ansible
- name: Install Lighthouse
  hosts: lighthouse
  roles:
    - lighthouse-role
  tags: lighthouse
```

## License

MIT

## Author Information

Creater: Korobeynikov Vladislav

