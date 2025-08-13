Atualização do Agente do Control-M servidor Linux 9.0.21.100





Para os recursos do servidor no Control-M


<img width="808" height="238" alt="image" src="https://github.com/user-attachments/assets/fbce9ccd-f807-4b63-ae6c-c15a9aeeb46a" />



Exportar as Connect Profile no CCM para o servidor que está sendo atualizado para Spobrsft01:

<img width="886" height="271" alt="image" src="https://github.com/user-attachments/assets/5dbf9627-298f-48cb-a4b8-d8cfe7d05c71" />



4) Adicionar 2 GB memórias e 2 CPU via Cockpit ([Cockpit DevSecOps (experian.eeca)](https://cockpit-container-front-prod.devsecops-paas-prd.br.experian.eeca/home);
Criar um Snapshot do servidor ([Cockpit DevSecOps (experian.eeca)](https://cockpit-container-front-prod.devsecops-paas-prd.br.experian.eeca/home);
Copiar o instalador do Java penjdk-17.0.2_linux-x64_bin.tar para o servidor /tmp.
Avaliar o espaço em disco comando df -kh.
Mover o arquivo para /tmp com o usuário ctamg630.
Descompactar o arquivo; tar -xvf openjdk-17.0.2_linux-x64_bin.tar.
<img width="886" height="30" alt="image" src="https://github.com/user-attachments/assets/6ddca374-3f03-4b0d-9778-aab1bbf2717f" />

Alterar a variável no do Java no CCM.
<img width="886" height="431" alt="image" src="https://github.com/user-attachments/assets/f745350c-423d-42da-b67d-41e36e0f624d" />


Transfere o DRFZ4.9.0.21.100_Linux-x86_64.tar para o servidor /tmp.
Cria uma pasta para descompactar o arquivo “/opt/ctmage/ DRFZ4”, (exemplo DRFZ4) e mover DRFZ4.9.0.21.100_Linux-x86_64.tar para ela.
13) Descompactar o arquivo tar -xvf DRFZ4.9.0.21.100_Linux-x86_64.tar.

12) Parar o serviço do Control-M “sudo /opt/ctmage/ctm/scripts/shut-ag -u ctmag630 -p ALL”.

13) Executar o comando setup.sh “. /opt/ctmage/ DRFZ4/setup.sh”. (Executar com o usuário do ControL-M ctmag630).

14) Transferir o DRAFT.9.0.21.100_Linux-x86_64.tar.Z para pasta \tmp.

15) Cria uma pasta para descompactar o arquivo “/opt/ctmage/ MFT/”, (exemplo MFT) e mover DRAFT.9.0.21.100_Linux-x86_64.tar.Z para ela.

16) Executar o comando setup.sh “. /opt/ctmage/ MFT/setup.sh”. (Executar com o usuário do ControL-M ctmag630).

14) Iniciar serviços do Control-M sudo /opt/ctmage/ctm/scripts/start-ag -u ctmag630 -p ALL.

15) Verificar a comunicação do agente com o servidor do Control-M, ag_diag_comm;

