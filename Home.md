Welcome to the Mysql-bkp-nas wiki!

Esse Script Realiza o backup de todos os bancos existente em seu mysql

Para que ele funcione em seu ambiente, edite o arquivo bkp-mysql.conf, Os parametros que devem ser editados nesse arquivo são:

USER="root - Configure com usuario root ou outro usuario que tenha permissão para realizar o backup de todos dumps
SENHA="******" - Senha do usuário que vai realizar o backup
MYSQL="/mnt/backup/Diario/mysql"  Diretorio aonde sera armazenado os dumps em seu servidor local
PMONTAGEM="/mnt/NAS ou /mnt/hdexterno" - Lugar aonde serão encaminhados os dumps do mysql, pode ser um compartilhamento nas ou um hd externo. Lembrando que esse ponto de montagem ele tem que já esta montando no servidor. Tem outro script no meu perfil que fica testando compartilhamento de rede caso necessario 