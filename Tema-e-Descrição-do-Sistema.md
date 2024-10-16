# Sistema de Locação de Equipamentos

## Link do Vídeo
https://youtu.be/zqPlqKhtM4k

## Tema do Sistema

Empresas, instituições educacionais e profissionais autônomos frequentemente necessitam alugar equipamentos por períodos limitados. No entanto, o processo de locação é, muitas vezes, desorganizado, resultando em erros como dupla reserva de itens e falta de controle sobre devoluções e manutenções.
O **Sistema de Locação de Equipamentos** resolve o problema de gerenciamento de locações, facilitando o processo de reserva, devolução e manutenção dos equipamentos. Sua relevância está em facilitar o acesso e o controle de recursos, permitindo que empresas e profissionais autônomos otimizem o uso de seus equipamentos. Isso ajuda a evitar perdas financeiras e falhas, sendo particularmente importante para empresas que oferecem serviços de locação de equipamentos.

---

## Descrição do Sistema

### Funcionalidades Principais
O **Sistema de Locação de Equipamentos** será um portal web com as seguintes funcionalidades:

1. **Cadastro de Equipamentos**: Administradores poderão cadastrar novos equipamentos, incluir fotos, descrições e status (disponível, em manutenção, etc.).
2. **Sistema de Reservas**: Usuários visualizarão os equipamentos disponíveis, poderão fazer reservas por período.
3. **Gestão de Devoluções**: O sistema permitirá o controle sobre a devolução de equipamentos, incluindo alertas para devoluções atrasadas e a possibilidade de aplicar penalidades.
4. **Relatórios e Controle**: Relatórios para administradores sobre status das locações.
5. **Validações de Disponibilidade**: Garantia de que equipamentos não sejam reservados por mais de um usuário para o mesmo período.
6. **Acesso sem validação**: Usuários sem validação poderão acessar os equipamentos disponíveis, porém precisarão de cadastro para fazer reserva.

---

## Impacto Esperado

### Benefícios para os Usuários e a Organização
- **Melhor organização e controle**: A organização poderá monitorar e controlar o fluxo de seus equipamentos com maior eficiência, reduzindo perdas e melhorando o gerenciamento de locações.
- **Facilidade de acesso**: Usuários poderão verificar a disponibilidade de equipamentos em tempo real, facilitando o planejamento de suas atividades.
- **Redução de erros humanos**: A automação reduzirá erros como conflitos de reserva ou esquecimentos de devolução, agilizando o processo de locação.
- **Economia de tempo**: Tanto a empresa quanto os usuários economizarão tempo na gestão de locações.
- **Melhoria nas operações**: Empresas que dependem da locação de equipamentos terão uma operação mais ágil e segura, com maior eficiência e satisfação do cliente.

---

## Requisitos Técnicos

### Tecnologias Utilizadas

- **Frontend**: 
  - **HTML5, CSS3(Bootstrap)**: Para uma interface responsiva.
  - **JavaScript**: Para requisições assíncronas e verificações em tempo real de disponibilidade.
  
- **Backend**:
  - **PHP**: Para a lógica de negócios e manipulação do banco de dados.
  
- **Banco de Dados**:
  - **MySQL**: Para armazenamento dos dados, como equipamentos, usuários, reservas e devoluções.
  
- **Testes**:
  - **PHPUnit**: Para garantir a qualidade do código com testes unitários e de integração.
  
- **Servidor Web**:
  - **Nginx**: Para hospedar o sistema e gerenciar as requisições.

- **Setorização**:
  - **Docker**: Devido a sua consistência no ambiente e facilidade de configuração.

### Justificativa das Escolhas
- **PHP e MySQL** são tecnologias amplamente utilizadas, com boa documentação e suporte.
- **Bootstrap** oferece uma interface moderna e responsiva sem a necessidade de desenvolvimento complexo de CSS.
- **PHPUnit** garante que funcionalidades críticas como reservas e devoluções sejam devidamente testadas, evitando falhas no sistema.
