# Handout 0
### Explorando a AWS
1)
- Abrimos o primeiro link desta página e clicamos em login. Utilizamos os dados de conta, usuário e senha contidas na 1ª folha entregue.
- Clicamos na opção secofficer do menu e em seguida em My Security Credentials
- Clicamos em Groups, depois Create New Group e escolhemos um nome.
- Selecionamos as opções Administrador Access e IamfullAccess e avançamos.
- Em seguida fomos na seção "Users" e clicamos em Add User, adicionamos mais um campo de preenchimento e colocamos nossos nomes. Escolhemos nossas senhas.
- Selecionamos as duas opções em Access Type e não selecionamos "Require Password Reset".
- Selecionamos o grupo criado anteriormente e criamos os usuários.
- Fizemos o log out da conta e tentamos entrar com nossos novos usuários e a mesma conta.

2) Uma empresa possuir uma policy significa informar os usuários/clientes sobre os possíveis riscos que a utilização do serviço em nuvem proporciona, quais são as suas limitações, qual(quais) a(s) principal(is) funcionalidade(s) do serviço oferecido. Um exemplo seria como os serviços serão implantados, privada ou publicamente, ou quais os tipos de serviço em nuvem, se ele será utilizado para armazenar dados apenas, hostear softwares ou máquinas virtuais. É importante para que o usuário que desejar usufruir do produto possa saber exatamente o que ele vai adquirir, se essa é realmente a melhor opção para ele e caso algum cliente reclame ou tente entrar com um processo contra a empresa eles possam estar protegidos garantindo que com as Policies o cliente estava ciente das especificações do serviço.


### Primeira Instância
1) 
- Clicamos em services no menu e em seguida em ECL.
- Mudamos a região para NOrth Virginia no Menu e clicamos em Launch Instance.
- Selecionamos a opção Ubuntu Server 16.04, clicamos em Review and Launch e conferimos se havia 8Gb de disco e clicamos em Launch.
- No pop-up selecionamos a opção create a new key pair, cada um deu um nome e fez o download. Clicamos em Launch Instances em seguida.
- Mudei a privacidade da minha senha usando chmod 400 *NOME DA KEY* para não ser possível que outra pessoa tenha acesso à minha senha pelo meu computador.
- Na seção instances cliquei em connect e abri um cliente SSH e usando o Id do meu computador adicionei minha chave privada pelo terminal do Ubuntu, com o código:
SSH Ubuntu@*ID DO PC* -i *NOME DA CHAVE PRIVADA*.

2)
Instance: Instância em Cloud significa uma máquina ou servidor composto de 1 ou mais máquinas de uma rede pública ou privada

Image: Imagem é basicamente um esqueleto do sistema operacional que será instalado no seu servidor (instância), é um estado de um sistema operacional que pode ser instalado em qualquer máquina

Region: Region é o local físico onde os servidores de uma empresa estão instalados, uma region pode conter uma ou mais zonas, as quais são como sub-regions.

VPC: É uma rede privada onde você pode controlar as suas intâncias. Ela provém de uma public cloud, sendo criada a partir de software, e não de hardware. O problema dessa rede é que ela não é exatamente privada, pois o fornecedor ainda possui acesso físico aos dados dos clientes

Subnet: É um conjunto de IP's, um grupo de computadores/VM's podem estar dentro de um mesmo subnet, tendo o mesmo grupo de bits mais significativos.

Security group: Esses grupos agem como firewalls virtuais onde você pode criar regras para tráfico inbound e outbound (fluxo de dados de entrada e saída).

3) vCPU ou processadores virtuais são procesadores originados do processador que está "hosting" máquinas virtuais. Essas máquinas virtuais tratam esse vCPU como sendo uma CPU normal.

### Primeiro Deploy - Ghost Blog Plataform

1) 5 instâncias foram criadas automaticamente. Criá-las automaticamente é um fator negativo pois ao escolher as máquinas a escolha certas não necessariamente estão sendo tomadas tendo em vista a aplicação que utilizaremos, assim pode acontecer de estarmos pagando um valor mais alto pelo projeto sem necessariamente termos aproveitado de tudo. Outro fator negativo é que por haver um limite no número de instâncias que podem ser criadas, se, por exemplo, tentarmos criar 2 instâncias para rodarem ao mesmo tempo pode ser que um dos processos não possa ser concluído. Um fator positivo é que dessa forma o processo pode acontecer sem que necessariamente haja um profissional presente nessa etapa. Isso evita que, por exemplo, se esse processo fosse acontecer durante uma madrugada inteira e precisasse de uma nova instância, um técnico ou profissional precisasse ser acionado para ir resolver o problema.

2) O preço mensal considerando 1h de uso de cada instância foi de R$ 0,33.

### Limpando a bagunça (força bruta)

1) Compraria as máquinas, cabos, adaptadores e toda a infraestrutura necessária para a montagem do projeto anterior, utilizando uma máquina com grande poder computacional e outras médias e iria particionando elas em máquinas virtuais e disponibilizando para as aplicações de acordo com a demanda. Caso a aplicação demandasse de disponibilidade contínua e sem instabilidades, contrataria um Load Balancer. Selecionaríamos a opção de criação de instâncias automaticamente para descartar a necessidade de um profissional disponível à todo momento para criar novas instâncias quando necessário e utilizaria um agendador de tarefas para garantir uma otimização na execução dos processos.

2) Um Public Cloud tem suas vantagens quando em termos de escalabilidade e versatilidade, sendo muito útil quando a demanda de recursos é bastante instável e também sua utilização garante que caso a tecnologia se torne obsoleta, não vai ser sua responsabilidade renovar toda a infraestrutura e arcar com esse custo. Porém, montar um datacenter próprio também possui suas vantagens, podendo ter custos muito baixos após a sua instalação.

### Escalabilidade
1) Crontab é uma tabela editável complementar ao cron que serve para agendar tarefas. Nele é possível determinar as tarefas que se deseja realizar, o horário, a periodicidade e etc.

### Montando o Autoscaling Group
1) AMI é uma imagem de máquina da Amazon que, como uma iso, fornece as informações necessárias para executar uma instância. Para executar uma instância na Amazon é necessário definir uma AMI de origem.

2) [Fonte](https://kemptechnologies.com/load-balancer/load-balancing-algorithms-techniques/)
O Load Balancer serve para aumentar a disponibilidade de uma aplicação de acordo com o tráfego de dados. Ele faz isso através do monitoramento de alvos selecionados, ao perceber que um alvo não está "saudável" o load balancer automaticamente distribui o tráfego direcionando as novas conexões para os diferentes ip's disponíveis na rede sendo monitorada. Existem várias maneiras de distribuir o tráfego de dados entre diferentes servidores, dentre estes algoritmos estão:
-Round Robin: Este é o método mais clássico e simples, onde vários servidores idênticos são configurados e o tráfego é distribuído entre eles
-Weighted Round Robin: Basicamente idêntico ao Round Robin porém cada instância recebe um peso, quanto maior esse peso maior será o tráfego direcionado para essa instância
-Least Connection: Este algoritmo leva em conta a carga atual de cada instância para direcionar o tráfego, direcionando para a instância com menos conexões no momento

1) Um Auto Scalling Group da AWS organiza algumas instâncias EC2 por similaridades entre elas e as trata como grupo lógico para otimizar a escalabilidade e a administração dessas instâcias.

2) [Fonte](https://www.ibm.com/blogs/cloud-computing/2014/04/09/explain-vertical-horizontal-scaling-cloud/)
A principal diferença entre escalabilidade vertical e horizontal consiste no número de serviores disponíveis. Enquanto na escalabilidade vertical, você pode aumentar a capacidade de RAM, vCPU, armazenamento etc, você ainda está limitado à uma máquina apenas, enquanto na escalabilidade horizontal, é possível incluir mais servidores a unidade lógica da instância, podendo aumentar muito suas capacidades.

3)Qualquer serviço pode fazer uso de escalabilidade vertical pois apesar de ser mais caro, isso garante o sincronismo desde em um banco de dados gigante até em uma aplicação com acesso direto do público (um site por exemplo), já a escalabilidade horizontal não pode ser utilizada em todas as aplicações pois por exemplo, em um banco de dados, se um dado fosse modificado em uma máquina demandaria tempo para ser realizado a sincronização em todas as outras e garantir que todas tem as mesmas informações. Dependendo da importância e aplicação desse banco de dados, é fundamental que os seus dados estejam a todo momento sincronizados em todas as máquinas, sem exceções.

### Questões Complementares
1) VPS ou Virtual Private Server é um modo de "alugar" servidores na nuvem. A peculiaridade das VPS é que você pode compartilhar uma mesma máquina (servidor) com outros usuários sendo que o tráfego de dados e processamento são compartilhados com outros usuários. A principal diferença entre instância e uma VPS é no tipo de uso que cada uma delas permite, uma VPS está no nível de Paas, significando que um usuário pode modificar tudo acima do sistema operacional. Já uma instância classifica-se como Iaas, significando que um usuário pode modificar inclusive o sistema operacional, podendo também modificar as capacidades de processamento, armazenamento de suas instâncias, sendo muito mais versátil do que uma VPS.

2) Ambos são uma forma de distribuição e comercialização desses produtos. O PaaS é uma plataforma disponibilizada para os clientes administrarem, desenvolverem e deixarem suas aplicações no ar dentro do mundo de computação em nuvem porém com uma complexidade muito menor do que ter que montar e manter a infraestrutura de tudo isso em seu ambiente de trabalho. 
Já com o SaaS o cliente pode utilizar do software que precisa pagando um valor por isso porém sem se preocupar com toda a estrutura necessária para a disponibilização do sistema pois os fornecedores do software já fazem isso. Em ambos os casos o cliente paga um valor para ter uma parte do serviço feito pelos fornecedores do Saas ou PaaS, facilitando seu trabalho.

3) Uma justificativa para o uso de LoadBalancer numa empresa seria a garantia de disponibilidade do produto dela na rede 24 horas por dia, 7 dias na semana, sem instabilidade. Dependendo da aplicação do produto da empresa, essa segurança é imprescindível. 

### Concluindo
1) Public Cloud é uma maneira de se terceirizar serviços de armazenamento/processamento na nuvem, o que isso quer dizer é que ao invés de uma pessoa armazenar e processar dados localmente na sua empresa, por exemplo, ela pode tercerizar este serviço à uma outra empresa. Com isso é possível obter uma escalabilidade muito maior, muito mais flexibilidade e na maioria dos casos, redução de custos.

2) Iaas ou Infrastructure as a Service é um modelo de terceirização de servidores utilizando a internet. Nesse modelo, o provedor do serviço fornece não apenas máquinas altamente escaláveis e personalizáveis à nível de sistema operacional, mas também toda a infraestrutura de monitoramento e escalabilidade ao usuário, tendo caráter altamente automatizável.

3) Escalabilidade é basicamente a habilidade de ser versátil, quando se trata de cloud computing, significa ter a possibilidade de não só de aumentar a capacidade de armazenamento e processamento mas também ter a capacidade de reduzir quando necessário, sempre com o objetivo da redução de custos seja no aumento ou na redução.

Conclusão: 
Uma instância é na verdade a disponibilização de uma porção da capacidade de processamento, memória e as outras características de uma máquina específica para um uso pontual como máquina virtual. A montagem de um sistema similar à AWS para um datacenter próprio poderia se dar pela criação de máquinas virtuais a partir da máquina que temos disponível de acordo com a demanda, mas sempre deixando algumas de pequeno porte disponíveis para serem usadas quando houver a necessidade.


