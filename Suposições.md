### Desafio
- Desenvolver uma aplicação web responsável por gerenciar processos.
- *Soluções parcias serão aceitas.*
- Visão de administrador
	- Incluir, excluir, atualizar e visualizar usuários,
- Visão de usuário-triador
	- Incluir e visualizar processos,
	- Atribuir um ou mais usuários a realizar um parecer sobre um processo,
- Visão de usuário-finalizador
	- Visualizar processos pendentes de parecer.
	- Incluir o parecer sobre o processo.

### Suposições
- O sistema necessitará de login e definição de perfis de acesso aos usuários.
- Os perfis de acesso serão: 'ADMIN', 'TRIADOR', 'FINALIZADOR'
- Visão de administrador
   - Só poderá ser acessada pelo usuário que possuir o perfil 'ADMIN'
   - Terá que gerênciar senhas e perfis de todos os usuários
   - Pode ser vinculado um ou mais perfis em um usuário
- Visão de usuário-triador
   - Só poderá ser acessada pelo usuário que possuir o perfil 'TRIADOR'
   - Visualizará somente os processos que o usuário logado cadastrou
   - Poderá atribuir somente usuários que possuem o perfil 'FINALIZADOR' e que ainda não estão atribuídos ao processo para realizarem os pareceres
   - Poderá desvincular usuários que já estão vinculados ao processo e não realizaram o parecer ainda
   - Se um usuário já deu o parecer, ele pode ser atribuído novamente ao processo
   - Além de incluir e visualizar processos o usuário 'TRIADOR' pode editar o processo.
- Visão de usuário-finalizador
   - Só poderá ser acessada pelo usuário que possuir o perfil 'FINALIZADOR'
   - Visualizará somente os processos em que o usuário logado foi atribuído para dar um parecer
   - Além de incluir o parecer o usuário poderá visualizar os pareceres anteriores daquele processo