Manual Suporte Control-M Serasa
Instalação do Agente do Control-M em Servidores Linux


Introdução;

Esse manual tem por objetivo orientar a equipe de suporte do Control-M a realizar o procedimento de instalação do agente do Control-M em servidores com sistema operacional Linux.
Para conseguir instalar o agente do Control-M, será necessário solicitar permissão de administrador através de requisição aberta no IDC, https://identitycentral-serasa.experian.corp/identityiq/home.jsf .
A permissão pode ser temporária, apenas para o período necessário para a instalação do agente.
Será necessário solicitar o time de GSA que seja feita a criação do usuário ctmag630 no servidor que receberá o agente, através do formulário: https://experian.service-now.com/nav_to.do?uri=%2Fcom.glideapp.servicecatalog_cat_item_view.do%3Fv%3D1%26sysparm_id%3Dbaadfd85dbddbe00de5d3f3ffe961903
Escolhendo as opções: conta de serviço, modificar, daí você vai localizar a conta que precisa ser cadastrada e nas observações você pode colocar onde deseja cadastrá-la, em qual servidor cadastrá-la, no caso.

Procedimento;

Após a liberação da permissão e a criação do usuário, é necessário acessar o servidor utilizando o usuário (-A) do domínio do servidor.
Efetue o comando de dzdo su – ctmag630, para entrar na /home do usuário.
Copie para a pasta home do usuário ctmag630 do servidor o pacote de instalação do agente do Control-M DRKAI.9.0.20.200_Linux-x86_64.z que está no servidor spobrfs02 no diretório G:\ControlM_Cliente\Agentes_DRKAI\Linux\
Caso o servidor que estiver sendo feita a instalação não possua acesso ao compartilhamento no sede03, é possível fazer o download no instalador para o seu desktop e em seguida fazer o upload para o servidor que receberá a instalação.
Obs.: Nesse exemplo estamos usando a versão 9.0.20.200 do agente.
Crie uma sub-pasta dentro da home do usuário, movimente o pacote para dentro dessa sub-pasta, faça a descompactação do pacote dentro da sub-pasta.





Na sub-pasta, execute o ./setup.sh.

Escolha a opção Yes, na mensagem:

Na tela de contrato do Contro-M, marque a opção Next:

Na tela de parâmetros, esolha as opções de servidor primário e servidor autorizado e coloque o  hostname full do servidor do Control-M spobrcmprod01.br.experian.local e altere as portas de comunicação para 8005 e 8006, deixe a opção de JAVA com o padrão Dedicated JRE.

Após a instalação, abra um prompt de comando como administrador e digite o comando ctmagcfg.
Nas configurações do agente, valide se os parâmetros estão corretos:
<img width="1015" height="514" alt="image" src="https://github.com/user-attachments/assets/688f7297-f2c2-45e3-baa5-5eb8e95768de" />

 
Caso não estejam corretos, faça a correção escolhendo a opção numérica correspondente e adicionando o novo valor.
Verifique também o status do serviço do Control-M.
Em aproximadamente 5 minutos o servidor deve aparecer no CCM:
<img width="1015" height="136" alt="image" src="https://github.com/user-attachments/assets/39027d57-67aa-4ce7-8a9b-3fab3a07f50e" />

 
Caso não apareça, execute os comandos abaixo no servidor do Control-M, alterando apenas o hostname do servidor que será utilizado, para forçar a descoberta da máquina:
ctmping -hostid spobrsqlprd01_n -hosttype regular -authorized_hostname spobrcmprod01.br.experian.local
 
ctmping -hostid spobrsqlprd01_n -discover N

Caso haja algum problema, será necessário acionar o suporte da BMC.

Contatos BMC
 
SUP ID: 518137
PIN: ser
E-mail para contato: [customer_support@bmc.com](mailto:customer_support@bmc.com)
Telefone: (11) 2183-6078
Support Central: https://www.bmc.com/support/support-central.html
Versão Atual: 9.0.20.200
Para abertura de caso crítico, atentar-se aos campos abaixo;
https://bmcsites.force.com/casemgmt/apex/CreateNewCase#t=All