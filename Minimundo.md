# Sistema de matricula de alunos e profissionais com presenças monitoradas por catraca biométrica

A Faculdade Salesiana Maria Auxiliadora precisa de um novo sistema de matrículas de alunos na qual deve estar integrado com um sistema catraca biométrica, assim, possa monitorar a presença dos alunos no ambiente educacional. O sistema irá cadastrar informações básicas do aluno para realização da matrícula, onde o mesmo passará por uma análise superficial da estrutura de dados pertinentes a informações. Após isso, um login de acesso será disponibilizado ao aluno para que possa realizar registros em cursos disponibilizados.

A aplicação de matrícula do aluno deverá registrar dados biométricos (PENSAR EM ALTERNATIVAS DE HARDWARE) do aluno matriculado, onde o mesmo tem como uma informação obrigatória. Além disso, o sistema de catraca irá controlar a entrada e saída de alunos, professores e profissionais no ambiente institucional. Enquanto o aluno estiver presente na instituição, ele receberá presença nas aulas matriculadas naquele dia e horário. Durante o uso da catraca, o hardware emitirá alertas para o usuário através dos LEDs. Logo:

* Verde: Aluno ativo
* Amarelo: Aluno inativo
* Vermelho: Aluno não cadastrado

O sistema de matrícula de alunos deve conter uma logística essencial para efetivação da mesma. A princípio o aluno deve estar registrado na instituição através de um profissional, onde o mesmo ira selecionar a graduação do aluno. Posteriormente, o aluno deverá encontrar selecionar cursos disponíveis a sua graduação e nível de conhecimento. Assim, a matrícula é efetivada após o aluno concluir todo o processo, uma grade de horários é disponibilizada, bem como um calendário acadêmico, contendo abertura e fechamento do período semestral da instituição. Neste calendário, será levado em conta feriados, recessos e faltas do professores. Em fim, no final de cada semestre, um relatório é emitido informando a aprovação ou não aprovação do aluno através da presença, que deve ser no mínimo de 75% das aulas.

Assim como o sistema de matricula dos alunos, a aplicação de controle deve ser desenvolvida usando recursos Web, com login de acesso de segurança para usuários (Funcionário) específicos dentro do sistema. O sistema irá emitir relatórios pertinentes aos acessos capturados pela catraca.

Os relatórios são:
* Lista de alunos ativos com biometria cadastrada
* Lista de alunos que entraram no ambiente educacional
* Lista de alunos que ainda não saíram do ambiente educacional
* Lista de presença dos alunos
* Listar Alunos por cursos específicos e exibindo filtros pertinentes a presença

A catrata biométrica pode conter algumas falhas, como:
* Falta de energia
* Deficientes físicos
* Acidentes na área da digital
* Falha de equipamento

Cada um dos acidentes moldam comportamentos que geram uma política de acesso alternativo. Logo, um profissional (porteiro) irá realizar alguns procedimentos em auxílio ao controle de acesso a instituição.

## Falta de energia
Em caso de falta de energia, os alunos não podem entrar na instituição até que a energia volte a ser normalizada. O mesmo pode ser uma política de segurança da instituição.

## Deficientes Físicos ou Acidentes na área da digital
Em caso de algum indivíduo que possuí limites de acesso a catraca, o funcionário (porteiro) ira realizar uma pesquisa com o nome do aluno, ao confirmamento, um página com a descrição do aluno sera exibida, e nela o acesso pode ser permitido e registrado pelo funcionário.

## Falha de equipamento
Em caso de falha de equipamento (Caiu parte do sistema), os alunos devem realizar assinatura manual e apresentar carteira de identificação. Quando o sistema voltar, algum funcionário deverá realizar o cadastro manual do registro dos alunos. Logo, o sistema deve reconhecer e marcar a presença dos alunos posteriormente.



