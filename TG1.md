Cenário de Negócio / Concepção:

**Problema/Oportunidade:**
> A crescente necessidade de gerenciar eficientemente as informações de uma biblioteca local, que atualmente utiliza métodos manuais, resultando em lentidão, erros e dificuldade de acesso aos dados.

**Razão/Justificativa:**
> A implementação de um sistema de software para a biblioteca otimizará o gerenciamento de livros, empréstimos, usuários e outras operações, melhorando a qualidade do serviço e a satisfação dos usuários.

**Descrição Sucinta do Produto:**
> Um sistema de gerenciamento de biblioteca que permitirá o cadastro de livros, usuários, empréstimos, devoluções, consultas e geração de relatórios, com uma interface intuitiva e fácil de usar.

**Clientes, Usuários e Impactados:**
> 1. Clientes: A direção da biblioteca.
> 2. Usuários: Bibliotecários, funcionários e usuários da biblioteca.
> 3. Impactados: A comunidade local que utiliza os serviços da biblioteca.

**Critérios de Qualidade:**
> 1. Usabilidade: Interface intuitiva e fácil de usar.
> 2. Desempenho: Respostas rápidas e eficientes às solicitações.
> 3. Segurança: Proteção dos dados dos usuários e da biblioteca.
> 4. Confiabilidade: Sistema estável e livre de erros.
> 5. Disponibilidade: Acesso ao sistema em tempo integral.
> 6. Integridade: Dados consistentes e corretos.


Modelo de Caso de Uso:

**Casos de Uso de Negócio por Ator:**
> * Bibliotecário:
> > * Cadastrar livros.
> > * Cadastrar usuários.
> > * Registrar empréstimos.
> > * Registrar devoluções.
> > * Consultar livros e usuários.
> > * Gerar relatórios.

> * Usuário:
> > * Consultar livros disponíveis.
> > * Realizar reserva de livros.
> > * Consultar seus livros emprestados.
> > * Consultar seu histórico.

> * Descrição Resumida dos Casos de Uso:
> > * Cadastrar Livros: O bibliotecário registra informações sobre um novo livro no sistema.
> > * Cadastrar Usuários: O bibliotecário cadastra informações sobre um novo usuário da biblioteca.
> > * Registrar Empréstimos: O bibliotecário registra o empréstimo de um livro para um usuário.
> > * Registrar Devoluções: O bibliotecário registra a devolução de um livro por um usuário.
> > * Consultar Livros/Usuários: O bibliotecário busca informações sobre livros ou usuários no sistema.
> > * Gerar Relatórios: O bibliotecário gera relatórios sobre livros, usuários ou empréstimos.
> > * Consultar Livros Disponíveis: O usuário verifica quais livros estão disponíveis para empréstimo.
> > * Realizar reserva de livros: O usuário pode reservar um livro que não esteja disponivel no momento.
> > * Consultar seus livros emprestados: O usuário consulta os livros que ele tem emprestado.
> > * Consultar seu histórico: O usuário consulta seu histórico de empréstimos.

> * Descrição Completa do Caso de Uso Crítico: 
> > * Registrar Empréstimos
> > * Ator: Bibliotecário
> > * Pré-condições: O usuário e o livro devem estar cadastrados no sistema.

> * Fluxo Principal:
> > * O bibliotecário seleciona a opção "Registrar Empréstimo".
> > * O sistema solicita a identificação do usuário e do livro.
> > * O bibliotecário informa a identificação do usuário e do livro.
> > * O sistema verifica se o usuário e o livro estão cadastrados e se o livro está disponível.
> > * O sistema registra o empréstimo, informando a data de devolução.
> > * O sistema exibe uma mensagem de confirmação.
> > * Pós-condições: O empréstimo é registrado no sistema, e o status do livro é alterado para "Emprestado".

> * Fluxos Alternativos:
> > * Se o usuário não estiver cadastrado, o sistema exibe uma mensagem de erro.
> > * Se o livro não estiver cadastrado, o sistema exibe uma mensagem de erro.
> > * Se o livro não estiver disponível, o sistema exibe uma mensagem de erro.

**Diagrama de Caso de Uso UML:**
