# Caso de Uso
E7 - Adicionar Entidade

# Descrição
Registra uma Entidade no sistema

# Ator(es)
Primário: Secretário

# Prioridade
Alta

# Risco
Baixo

# Pre-condições / Suposições
1. O secretário está com o sistema iniciado na tela principal.

# Trigger
Uma nova entidade oferecer prática de Judô;

# Fluxo de Eventos
1. O Professor informa que ministra aulas em uma entidade que ainda não está cadastrada no sistema e fornece-lhe os dados sobre a Entidade;
2. O Secretário seleciona a opção “Cadastrar Entidade” no sistema;
3. O Sistema exibe a tela de cadastro de entidades;
4. O Secretário insere os dados da Entidade no Sistema;
5. O Secretário seleciona a opção “Confirmar Cadastro”;
6. O Sistema confirma o cadastro da Entidade.

# Fluxo Alternativo
5.a Dados inválidos foram fornecidos
5.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrijidos;
5.a.2 Retorna para o passo 3.
5.b Dados obrigatórios não foram fornecidos
5.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;
5.b.2 Retorna para o passo 3.

# Pós-condições

# Requisitos não-funcionais relacionados
E1-1. Usabilidade
E1-2. Confiabilidade
