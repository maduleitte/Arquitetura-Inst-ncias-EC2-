**Descrição do Desafio**
Este laboratório tem como objetivo consolidar conhecimentos em gerenciamento de instâncias EC2 e volumes EBS na AWS.

O cenário fictício proposto é de uma startup de e-commerce sustentável chamada EcoWear, que precisa de uma arquitetura simples, mas com persistência de dados, escalabilidade e segurança.

**Objetivos de Aprendizagem**
Ao concluir este desafio, você será capaz de:

Criar e gerenciar instâncias EC2.

Anexar, formatar e montar volumes EBS.

Realizar snapshots para backup e recuperação.

Documentar processos técnicos de forma clara e organizada.

Utilizar o GitHub como repositório de documentação técnica.

**Arquitetura: EcoWear**

Cenário

Aplicação Web hospedada em instâncias EC2.

Volumes EBS para persistência (arquivos, imagens de produtos e banco de dados MySQL).

Snapshots armazenados no S3 para backup.

Elastic Load Balancer + Auto Scaling para lidar com picos de acessos em promoções.

VPC com subnets públicas (aplicação) e privadas (banco de dados).

Fluxo da Arquitetura

Usuário → Load Balancer → EC2 (com EBS para aplicação) → MySQL no EC2 (EBS dedicado) → Snapshots (S3)

**Etapas Realizadas no Laboratório**

Criação de uma instância EC2 (Amazon Linux 2).

Configuração de Security Groups para acesso via SSH e HTTP.

Anexação de um volume EBS adicional à instância.

Formatação e montagem do volume EBS.

Configuração de um servidor web simples (Apache + página HTML de teste).

Criação de um snapshot do EBS para backup.

Teste de restauração a partir de snapshot.


**Conclusão**

O desafio mostrou como é possível construir uma arquitetura simples baseada em EC2 e EBS para hospedar uma aplicação real.

Além disso, reforçou a importância de boas práticas em:

Persistência de dados

Backup e recuperação

Documentação clara e estruturada

Esse repositório se torna, assim, um guia de referência prática para futuros projetos na AWS.
