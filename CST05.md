# Caso de Uso
E5 - Buscar Professor

# Descrição
Pesquisa por professores cadastrados no sistema

# Ator(es)
Primário: Secretário

# Prioridade
Alta

# Risco
Baixo

# Pre-condições / Suposições
1. Já existem professores cadastrados no sistema;
2. O secretário já sabe qual professor vai buscar e algumas dados sobre ele;
3. O secretário está com o sistema iniciado na tela principal.

# Trigger
O Secretário necessecita dos dados de um professor; Atualização de professor;
Fluxo de Eventos
1. O Secretário seleciona a opção “Pesquisar Professor” no sistema;
2. O Sistema exibe a tela de busca de professores;
3. O Secretário fornece ao sistema os dados que ele já sabe sobre o professor;
4. O Secretário seleciona a opção “Buscar”;
5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis professores que o Secretário estava procurando.

# Fluxo Alternativo
4.a O Sistema não encontrou nenhum Professor com os dados informados
4.a.1 O Sistema informa que nenhum professor foi encontrado com os dados fornecidos;
4.a.2 Retorna para o passo 2.

# Pós-condições

# Requisitos não-funcionais relacionados
E1-1. Performance


