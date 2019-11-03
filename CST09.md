# Caso de Uso
E9 – Atualizar Entidade

# Descrição
Atualiza os dados de uma Entidade previamente cadastrada no sistema.

# Ator(es)
Primário: Secretário

# Prioridade
Alta

# Risco
Baixo

# Pre-condições / Suposições
1. O Secretário está com o sistema iniciado na tela principal.

# Trigger
Mudanças nos dados da Entidade são notificados ao Secretário.

# Fluxo de Eventos
1. O Secretário seleciona a opção “Atualizar Entidade” no sistema;
2. O Sistema exibe a tela de atualização de entidades;
3. O Secretário fornece ao sistema o número de registro da Entidade a ser atualizada;
4. O Sistema exibe os dados da Entidade a ser atualizada;
5. O Secretário fornece os novos dados da Entidade;
6. O Secretário seleciona a opção “Atualizar Dados”
7. O Sistema confirma a atualização dos dados da Entidade;

# Fluxo Alternativo
3.a. O Secretário não sabe o número de registro da Entidade
3.a.1 O Secretário seleciona a opção “Procurar Entidade”
3.a.2 O Sistema mostra a tela de busca de entidades;
3.a.3 O Secretário fornece ao sistema os dados que ele já sabe sobre a entidade;
3.a.4 O Secretário seleciona a opção “Buscar”;
3.a.5 De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis entidades que o Secretário estava procurando;
3.a.6 O Secretário seleciona a Entidade que está procurando.
6.a Dados inválidos foram fornecidos
6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrijidos;
6.a.2 Retorna para o passo 3.
6.b Dados obrigatórios não foram fornecidos
6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;
6.b.2 Retorna para o passo 3.

# Requisitos não-funcionais relacionados
E1-1. Usabilidade
E1-2. Integridade de Dados
