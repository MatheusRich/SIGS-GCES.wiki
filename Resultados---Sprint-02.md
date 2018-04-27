# Resultados Sprint 02
Nesta sprint boa parte do time estava focada em reconfigurar o ambiente de desenvolvimento para utilizar o banco de dados Postgres. Isso se deu devido a uma inconsistência entre o sistema em produção e o sistema de desenvolvimento (pois havia um bug apenas em desenvolvimento).

Assim, foram criadas 3 issues: 
* [#21 - Reconfigurar o banco de dados de desenvolvimento como Postgres](https://github.com/MatheusRich/SIGS-GCES/issues/21)
* [#24 - Atualizar Docker para Postgres](https://github.com/MatheusRich/SIGS-GCES/issues/24)
* [#28 - Atualizar Travis para Postgres](https://github.com/MatheusRich/SIGS-GCES/issues/28)


Entretanto, durante a refatoração do Travis, notou-se que não havia nenhuma referência à Postgres na seção de deploy. Investigando mais profundamente não foi possível encontrar nenhum arquivo no projeto que referenciasse este banco. Então, gerou-se a dúvida se o banco de produção era realmente diferente do de desenvolvimento. 

O grupo acreditava que o banco era Postgres devido a inconsistência encontrada, e ao fato do db padrão do Heroku ser Postgres. Nossas pesquisas não nos direcionaram a nenhum resultado, portanto consultamos os antigos mantenedores do projeto. Após isso, constatou-se que o banco de dados de produção era realmente MySQL, portanto nossas suspeitas mostraram-se infundadas.

Infelizmente isso só foi identificado ao fim da sprint, após muito tempo ser demandado na reconfiguração do ambiente. Aos membros que estavas alocados para as histórias citadas anteriormente coube fechar quaisquer issues disponíveis.

# Issues
:x: [**#21 Configurar o banco de dados de desenvolvimento como Postgres**](https://github.com/MatheusRich/SIGS-GCES/pull/27/files)

:x: [**#24 Refatorar Docker para Postgres**](https://github.com/MatheusRich/SIGS-GCES/issues/24)

:x: [**#28 Refatorar .travis.yml para Postgres**](https://github.com/MatheusRich/SIGS-GCES/pull/27/files)


:white_check_mark: [**#17 Corrigir problema com server.pid**](https://github.com/MatheusRich/SIGS-GCES/pull/23)

:white_check_mark: [**#26 Criar página de 'not found'**](https://github.com/MatheusRich/SIGS-GCES/pull/26)

:white_check_mark: [**#29 Melhorar tela de Alocação**](https://github.com/MatheusRich/SIGS-GCES/pull/34)

:white_check_mark: [**#31 Melhorar tela de apresentação das Salas**](https://github.com/MatheusRich/SIGS-GCES/pull/36)

# Pendências e Problemas Identificados
A falha da equipe relacionada ao banco de dados de produção desperdiçou muito do tempo dos integrantes. Este fato reduziu bastante a produtividade da equipe, visto que poderia ter investido seu tempo em outras issues.

Outro impedimento foi a impossibilidade marcar reuniões com o cliente, visto que a reitoria da UnB encontra-se ocupada. Os emails enviados não foram respondidos, e a ligações feitas resultavam apenas em _ocupado_. As reuniões com o cliente poderiam ajudar a tirar dúvidas e levantar demandas. Como paliativo o time irá fazer algumas refatorações conforme achar correto, validando com o professor da disciplina possíveis dúvidas.