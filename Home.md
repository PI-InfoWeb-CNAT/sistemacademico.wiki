# Documento de Visão - Colônia de Férias do IFRN

## Histórico da Revisão

| Data       | Versão     | Descrição      | Autor                                 |
| :--------- | :--------- | :------------- | :------------------------------------ |
| 30/08/2021 | **`1.00`** | Versão Inicial | Alison, Antony, Bruno, Kleber, Minora |

## 1. Objetivo do Projeto

O projeto **Colônia de férias** tem como objetivo prover uma solução simples, acessível e padronizada para o o sorteio de vagas de uma temporada da colônia de férias bem como fazer o acompanhamento das turmas como uma aplicativo web.

## 2. Descrição do Problema

| \_\_                        | \_\_                                                                                                                                                                                                                                                                                                                                                    |
| :-------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **_O problema_**            | Os responsáveis de crianças desejam inscrever em uma temporada de colônia de férias e acompanhar o desenvolvimento de suas crianças durante as dinâmicas.                                                                                                                                                                                               |
| **_afetando_**              | O IFRN promove temporadas de colônia de férias para crianças e os recreadores são alunos do curso de _alguma coisa e lazer_ do campus cidade alta.                                                                                                                                                                                                      |
| **_cujo impacto é_**        | Dificuldade no sorteio das vagas, acompanhamento das inscrições e pagamentos destas, divulgação de da agenda de dinâmicas bem como as fotos feitas, acompanhamento administrativo, etc                                                                                                                                                                  |
| **_uma boa solução seria_** | Um sistema na Internet que permita o coordenador da colônia de féria abrir uma temporada, definir os recreadores, definir calendário de dinâmicas, registrar fotos da temporada. Aos responsáveis permitir inscrever e acompanhar sorteio, acompanhar a agenda do dia, ver fotos da turma de suas crianças, notificar à coordenação algum evento... etc |

## 3. Descrição dos Usuários

| Nome        | Descrição   | Responsabilidades |
| :---------- | :---------- | :---------------- |
| Coordenador | (Nome)      | (Atribuição)      |
| Recreador   | (Nome)      | (Atribuição)      |
| Criança     | (Nome)      | (Atribuição)      |
| Responsável | (Nome)      | (Atribuição)      |

## 4. Descrição do Ambiente dos Usuários

Desta forma, a ideia central do sistema é permitir que o coordenador lance uma temporada definindo a quantidade e faixa etária das crianças, defina com os recreadores a agenda diária das dinâmicas, modifique a agenda antes e durante a temporada, registre alguma ocorrência com crianças e recreadores, registre fotos da temporada marcando pessoas, etc.

Os recreadores tenham mecanismo de comunicação que permita informar ao coordenador e a outros recreadores, registrar foto de temporada, e registrar ocorrência com crianças e recreadores.

Os responsáveis inscrevam suas crianças para sorteio de vaga na temporada bem como acompanharem e auditarem o processo, inscrevam as suas crianças na temporada, ou notifiquem a desistência desta, acompanhem fotos, informações, ocorrências e agenda do dia da temporada.

## 5. Principais Necessidades dos Usuários

Para a coordenação é abrir e planejar uma temporada além de administrar durante a temporada as informações e ocorrências.

Para os recrutadores é ter um mecanismo de conversação integrado ao aplicativo web que posssa registrar fotos, ocorrências, e informações da temporada.

Para os responsáveis, inscrever no sorteio de vagas, inscrever na temporada, acompanhar a temporada de colônia de férias.

## 6. Alternativas Concorrentes

Criação de um grupo em alguma rede social (What's App ou Telegram) com os responsáveis das crianças para divulgação das fotos das atividades; a alternativa seria melhor em termos de praticidade e interação. O mesmo também serviria para a necessidade dos recrutadores.

## 7. Visão Geral do Produto

Em resumo, o sistema de **colônia de férias** é uma aplicação web que permite coordenadores, recrutadores e reponsáveis por crianças promoverem temporadas de colônia de férias para crianças com dinâmicas pré-planejadas na agenda do dia.

O sistema deve ter uma interface web amigável e responsiva além de permitir o acesso concorrente de coordenadores, recreadores e responsáves aos recursos de uma determinada temporada de colônia de férias.

## 8. Requisitos Funcionais

| Código | Nome                      | Descrição                                                                                     |
| :----- | :------------------------ | :-------------------------------------------------------------------------------------------- |
| RF01   | Entrar no sistema         | Usuários devem logar no sistema para acessar as funcionalidades relacionadas ao agendamento   |
| RF02   | Auto cadastro             | Os usuários devem se auto cadastrar no sistema                                                |
| RF03   | Sorteio de vaga           | Coordenador deve listar todos os interessados e realizar um sorteio através do sistema        |
| RF04   | Gerenciamento da Agenda   | Coordenador e recreadores devem planejar e registrar os horários e dinâmicas da agenda do dia |
| RF05   | Cadastro de coordenadores | Um coordenador pode cadastrar novos coordenadores                                             |

## 9. Requisitos Não-funcionais

| Código | Nome                  | Descrição                                                                                                                                        | Categoria   | Classificação |
| :----- | :-------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------- | :---------- | :------------ |
| RNF01  | Design responsivo     | O sistema deve adaptar-se a qualquer dispositivo e consequentemente ao tamanho da tela do dispositivo, seja, computador, tablets ou smartphones. | Usabilidade | Obrigatório   |
| RNF02  | Criptografia de dados | Senhas de usuários devem ser gravadas de forma criptografada no banco de dados.                                                                  | Segurança   | Obrigatório   |
| RNF03  | Controle de acesso    | Só usuários autenticados podem ter acesso ao sistema, com exceção ao auto cadastramento do usuário.                                              | Segurança   | Obrigatório   |
| RNF04  | Tempo de resposta     | A comunicação entre o servidor e o cliente deve ocorrer em tempo hábil                                                                           | Performance | Desejável     |
| RNF05  | Sistema Web           | A aplicação deve ser um site.                                                                                                                    | Arquitetura | Obrigatório   |

## 10. Casos de uso

