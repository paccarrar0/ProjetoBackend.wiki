# Sistema de Locação de Equipamentos

## Link do Vídeo

https://youtu.be/SZG3X15sZ0E

## Modelagem do banco

![image](https://github.com/user-attachments/assets/bc3390cf-0f7d-46ad-848b-943f93756049)

---

## Descrição

### 1. Estrutura para Gerenciar Usuários e Permissões
A tabela users armazena informações sobre cada usuário, incluindo seu papel (role), que distingue administradores de usuários comuns. Isso permite controlar o acesso a diferentes áreas e funcionalidades do sistema, como a geração de relatórios (restrita aos administradores).
### 2. Cadastro Completo de Equipamentos
A tabela equipments contém todos os dados essenciais para um equipamento, como name, description, category, status, e rental_price. Além disso, o campo image_path permite associar uma imagem a cada equipamento, atendendo à necessidade de exibir fotos aos usuários.
Informações adicionais como serial_number e location ajudam na organização física e controle detalhado dos itens, o que é crucial para o gerenciamento de um estoque de equipamentos.
### 3. Controle de Reservas (CRUD Completo e Relacionamento NxN)
A tabela reservations permite a criação, leitura, atualização e exclusão de reservas (CRUD). Cada reserva está associada a um user e a um equipment por meio de chaves estrangeiras (user_id e equipment_id), formando o relacionamento NxN entre users e equipments.
Esse relacionamento permite que múltiplos usuários reservem vários equipamentos em diferentes períodos, proporcionando flexibilidade para operações de locação.
### 4. Controle de Manutenção de Equipamentos
A tabela maintenances rastreia manutenções, com informações como description, start_date, end_date, e status. Esse controle permite que o sistema gerencie e registre as manutenções necessárias, alterando o status de um equipamento para "maintenance" sempre que necessário.
O relacionamento 1xN
entre equipments e maintenances assegura que cada equipamento possa ter múltiplas manutenções registradas ao longo do tempo.
### 5. Relatórios para Administração e Análise de Dados
A tabela reports oferece suporte à emissão de relatórios, com tipos como reservation, maintenance e financial, gerados por administradores. Esse registro facilita o monitoramento da atividade do sistema e gera uma base para análise de dados.
A opção de armazenar o generated_at ajuda a manter o histórico dos relatórios, permitindo auditorias e rastreamento de dados.
### 6. Gestão de Penalidades por Atraso ou Danos
A tabela penalties permite associar penalidades a reservas específicas, ajudando a gerenciar multas por atrasos ou danos nos equipamentos.
O relacionamento 1xN
entre reservations e penalties garante que cada reserva possa ter várias penalidades, conforme necessário, e permite o controle financeiro e operacional das locações.
### 7. Relacionamento 1xN e NxN
O sistema implementa 1xN entre equipments e maintenances, e NxN entre users e equipments via reservations. Isso atende à necessidade de representar relacionamentos complexos no sistema, como o uso compartilhado de equipamentos e seu histórico de manutenção.


