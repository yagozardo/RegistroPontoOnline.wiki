|Identificador|Descrição|
|:--:|--|
|RF01|O sistema deverá registrar data e horário para cada ponto batido.|
|RF02|O sistema deverá permitir a alteração, exclusão e inclusão de pontos pelo acesso de administrador.|
|RF03|O sistema deverá permitir o cadastro, alteração e exclusão de usuários e funcionários.|
|RF04|O sistema deverá permitir a consulta dos pontos batidos pelos usuários.|
|RF05|O sistema deverá permitir a solicitação de justificativa pelo usuário.|
|RF06|O sistema deverá permitir a avaliação de justificativa pelo administrador.|
|RF07|O sistema deverá processar e verificar pontos batidos diariamente, realizando cálculo de tempo trabalhado por funcionário.|
|RF08|O sistema deverá gerar relatórios para históricos de um funcionário ou todos.|  
  

# CASOS DE USO
## UC01
### 1. Nome
UC01
### 2. Referência
RF01
### 3. Importância
Risco alto e prioridade alta
### 4. Sumário
N/A
### 5. Ator Primário
Ator primário:
1. Usuário cadastrado no sistema Atores Secundários:
### 6. Pré-condições
O usuário que fará uso do sistemas deverá estar devidamente cadastrado.
### 7. Fluxo Principal
1.  O usuário devidamente cadastrado irá acessar a interface inicial do sistema;  
2.  O sistema irá receber a requisição do usuário e responder, com a tela de login; 
3.  O usuário irá fornecer sua matrícula e senha;
4.  O sistema irá processar os dados informados e mostrar a tela de ponto;
5.  O usuário irá bater o ponto para determinado dia e hora;
6.  O sistema irá validar e registar a data e hora da ação realizada pelo usuário.
### 8. Fluxos Alternativos
N/A
### #9. Fluxos de Exceção
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4.  O sistema irá processar os dados informados e alertar sobre divergência nos dados;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 5.  O fluxo é encerrado.
### 10.Pós-condições
O sistema irá gerar novos dados(hora, data, matricula) em relação ao ponto efetuado pelo usuário.

## UC02
### 1. Nome
UC02
### 2. Referência
RF02
### 3. Importância
Risco alto e prioridade alta
### 4. Sumário
O Objetivo é fazer correções nos pontos registrados que possam apresentar alguma irregularidade.
### 5. Ator Primário
Ator primário:
1. Administrador
6. Pré-condições
--- O usuário logado no sistema deve ter permissões de administrador.
### 7. Fluxo Principal
1.  O usuário irá fornecer seus dados para efetuar o login;
2.  O sistema irá processar os dados informados e validar a conta de administrador;
3.  O usuário irá acessar os dados de outro usuário, editá-los e confirmar;
4.  O sistema salvará as alterações
### 8. Fluxos Alternativos
4.  O sistema irá adverti-lo que o número de pontos não pode ser um número ímpar;
5.  O usuário irá corrigir o erro e confirmar;
6.  O sistema salvará as alterações.
### 9. Fluxos de Exceção
2.  O sistema irá processar os dados informados e alertar sobre divergência nos dados;
3.  O fluxo é encerrado.
### 10. Pós-condições
N/A
## UC03
### 1. Nome
UC03
### 2. Referência
RF04
### 3. Importância
Risco baixo e prioridade média
### 4. Sumário
O sistema permite o ator usuário consultar os pontos que foram batidos, por meio de um relatório emitido pelo sistema.
### 5. Ator Primário
* Ator primário:
* Administrador
* Usuário
### 6. Pré-condições
Para se consultar os pontos batidos, o usuário deve estar logado em sua conta como usuário ou administrador.
### 7. Fluxo Principal
1.  O ator administrador irá gerar relatório do histórico de pontos batidos de um funcionário em específico ou todos os usuários cadastrados no sistema;
2.  O sistema exibirá relatório.
### 8. Fluxos Alternativos
1.  O ator usuário irá consultar seu histórico de pontos batidos.
2.  O sistema exibirá relatório.
### 9. Fluxos de Exceção
2.  O usuário não possui histórico.
### 10.Pós-condições
N/A
## UC04
### 1. Nome
UC04
### 2. Referência
RF05
### 3. Importância
Risco médio e prioridade alta
### 4. Sumário
O ator usuário poderá justificar a sua ausência na batida do ponto.
### 5. Ator Primário
Usuário
### 6. Pré-condições
Para que o usuário possa solicitar a justificativa, ele deverá se encaixar em uma dessas causas: ponto faltante, ponto excedente ou ponto errado.
### 7. Fluxo Principal
1.  O ator deverá logar no sistema;
2.  O ator irá em justificar ponto;
3.  O sistema exibirá a tela de justificativa;
4.  O ator irá preencher o formulário e confirmar;
5.  O sistema gravará a justificativa e enviará ao administrador.
### 8. Fluxos Alternativos
N/A
### 9. Fluxos de Exceção
N/A
### 10.Pós-condições
O ponto constará uma justificativa sob análise.

## UC05  
### 1. Nome
UC05
### 2. Referência
RF06
### 3. Importância
Risco médio e prioridade médio
### 4. Sumário
O ator administrador poderá avaliar a justificativa solicitada.
### 5. Ator Primário
Administrador
### 6. Pré-condições
Para que o usuário possa avaliar a justificativa, um funcionário deverá ter solicitado alguma justificativa.
### 7. Fluxo Principal
1.  O ator usuário deverá logar no sistema, ir em avaliar solicitações;
2.  O sistema exibirá a solicitação de justificativa;
3.  O ator aprova a justificativa;
4.  O sistema irá gravar a aprovação e notificar o usuário solicitante.
### 8. Fluxos Alternativos
3.  ator reprova a justificativa;
4.  O sistema irá gravar a reprovação e notificar o usuário solicitante.
### 9. Fluxos de Exceção
N/A
### 10. Pós-condições
O sistema deverá recalcular caso seja aprovada a solicitação, a quantidade de horas trabalhadas e notificar o usuário.
## UC06
### 1. Nome
UC06
### 2. Referência
RF07
### 3. Importância
Risco alto e prioridade alta
### 4. Sumário
O ator irá ter suas horas diárias calculadas ao fim da jornada de trabalho.
### 5. Ator Primário
Usuário
### 6. Pré-condições
O usuário deverá ter registrado o ponto no dia.
### 7. Fluxo Principal
1.  O ator registra os pontos no dia
2.  No término do dia o sistema calcula as horas trabalhadas, baseados nos registros de ponto do usuário.
### 8. Fluxos Alternativos
N/A
### 9. Fluxos de Exceção
Caso o sistema não tenha registro da quantidade de pontos suficientes para o cálculo, o mesmo notificará o administrador.
### 10. Pós-condições
N/A
## UC07
### 1. Nome
UC07
### 2. Referência
RF08
### 3. Importância
Risco baixo e prioridade baixa
### 4. Sumário
O ator irá ter suas horas diárias, semanais, mensais, trimestrais ou semestrais.
### 5. Ator Primário
Administrador
### 6. Pré-condições
O usuário deverá ter registrado o ponto no dia. O sistema ter realizado o cálculo de horas trabalhadas.
### 7. Fluxo Principal
1.  O ator deve logado no sistema irá gerar relatório;
2.  O sistema irá solicitar matrícula ou todos os funcionários;
3.  O ator irá escolher selecionar e preencher sua opção desejada e o período pelo qual deseja consultar o histórico de pontos;
4.  O sistema irá gerar o relatório para o ator.
### 8. Fluxos Alternativos
N/A
### 9. Fluxos de Exceção
N/A
### 10.Pós-condições
N/A