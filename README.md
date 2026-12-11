# Lab 17 - Lab 180 - Configurando uma VPC na AWS

Documentação do laboratório prático **Configurando uma VPC na AWS**, realizado durante o programa **AWS re/Start** em parceria com a **Escola da Nuvem**.

## 1. Problema / Contexto

Quando uma empresa coloca seus sistemas na nuvem, nem todos os servidores devem ficar abertos para a internet. Se um servidor interno ou banco de dados ficar exposto diretamente na rede pública, aumenta muito o risco de ataques e acessos indevidos.

O desafio era montar uma rede virtual isolada e organizada — como um escritório dividido entre uma **recepção aberta ao público** e uma **sala interna restrita** — onde a equipe técnica conseguisse acessar os servidores internos com segurança e esses servidores pudessem baixar atualizações na internet sem ficarem visíveis para quem está fora.

## 2. Objetivo

Criar do zero uma rede virtual personalizada na AWS (**Amazon VPC**) dividida em uma área pública e uma área privada, garantindo que:
- Apenas um servidor intermediário autorizado (**Bastion Server**) fique acessível pela internet para servir como porta de entrada da administração.
- Servidores internos (**Private Instance**) fiquem totalmente protegidos contra acessos diretos vindos da internet, mas ainda consigam sair para buscar atualizações de sistema com segurança.

## 3. Solução

Foi estruturada uma arquitetura de rede segmentada na região `us-west-2`, separando o tráfego de entrada e de saída por camadas de segurança:

- **Rede Virtual e Sub-redes (`Lab VPC`):** Criação da VPC com o bloco de endereços `10.0.0.0/16` e divisão em duas sub-redes na mesma zona de disponibilidade: a `Public Subnet` (`10.0.0.0/24`) para recursos expostos e a `Private Subnet` (`10.0.2.0/23`) para recursos internos.
- **Portões de Acesso e Rotas:** Configuração do `Lab IGW` (Internet Gateway) associado à `Public Route Table` para permitir tráfego de entrada e saída na sub-rede pública, e do `Lab NAT Gateway` (com Elastic IP) associado à `Private Route Table` para permitir que a sub-rede privada acesse a internet apenas como saída.
- **Controle de Acesso em Camadas:** Lançamento da instância `Bastion Server` na sub-rede pública (liberando SSH apenas para entrada administrativa) e da `Private Instance` na sub-rede privada com um Security Group (`Private Instance SG`) que aceita conexões SSH exclusivamente vindas de dentro da própria VPC (`10.0.0.0/16`).

## 4. Ferramentas

- **Amazon VPC:** Criação da rede isolada (`Lab VPC`), sub-redes pública e privada e tabelas de rotas (`Public Route Table` e `Private Route Table`).
- **Internet Gateway (`Lab IGW`) e NAT Gateway (`Lab NAT Gateway`):** Gateways responsáveis pelo tráfego direto da rede pública e pela saída segura da rede privada.
- **Amazon EC2 e Amazon Linux 2023:** Instâncias virtuais `Bastion Server` (acesso intermediário) e `Private Instance` (servidor interno isolado).
- **Security Groups:** Firewalls virtuais configurados com regras restritivas de porta `22` (SSH) por origem de rede.
- **EC2 Instance Connect, SSH e User Data:** Automação inicial de configuração de acesso no Linux e túnel seguro de administração entre os servidores.

## 5. Resultado

A arquitetura de rede funcionou conforme o planejado:
- O mapa de recursos da VPC confirmou o isolamento correto entre a `Public Subnet` (ligada ao Internet Gateway) e a `Private Subnet` (ligada ao NAT Gateway).
- Apenas o `Bastion Server` recebeu endereço IP público (`52.33.109.228`), enquanto a `Private Instance` permaneceu protegida apenas com IP interno (`10.0.2.10`).
- A partir do terminal do `Bastion Server`, foi possível acessar a `Private Instance` via SSH (`ssh 10.0.2.10`) e validar a resolução de nomes e saída para a internet através do NAT Gateway.

### Evidências

#### Mapa de recursos da Lab VPC, Subnets, Route Tables e Gateways
![Resource map da Lab VPC](images/01_vpc_resource_map_gateways.png)

#### Instâncias EC2 Bastion Server (pública) e Private Instance (privada) em execução
![Instâncias Bastion e Privada](images/02_ec2_bastion_and_private_instances.png)

#### Acesso SSH via Bastion Server e teste de conectividade de saída na instância privada
![Acesso SSH via Bastion e teste de saída](images/03_bastion_ssh_ping_nat_test.png)

## 6. Aprendizados

- **Comportamento do comando `ping` na internet:** Durante o teste final dentro da `Private Instance` (`ping -c 3 amazon.com`), o terminal traduziu o endereço `amazon.com` para o IP real (`98.87.170.71`), mas exibiu `100% packet loss`. Na prática, isso mostrou que o NAT Gateway e a resolução DNS funcionaram perfeitamente para alcançar a internet, porém servidores externos como o da Amazon bloqueiam respostas de `ping` (ICMP) por padrão de segurança.
- **Uma sub-rede não nasce pública:** Criar uma sub-rede com IP público automático não basta para ela acessar a internet; ela só se torna realmente pública quando sua tabela de rotas aponta o tráfego `0.0.0.0/0` para um **Internet Gateway**.
- **Papel do Bastion Server:** Centralizar o acesso administrativo em uma única máquina de entrada reduz a superfície de ataque da infraestrutura, pois evita expor dezenas de servidores internos diretamente na internet.

## 7. Conteúdos Interativos

Acesse a [página do laboratório](https://brunogacarvalho.github.io/lab-180-configurando-uma-vpc-na-aws/) para revisar os principais conceitos por meio de 8 flashcards interativos.

## 8. Créditos

Laboratório realizado durante a formação em Computação em Nuvem (AWS re/Start) da **Escola da Nuvem**.

- Professor: [Raphael Ohlsen](https://br.linkedin.com/in/raphael-ohlsen)
- Instituição: [Escola da Nuvem](https://escoladanuvem.org/) | [LinkedIn da Escola da Nuvem](https://www.linkedin.com/school/escola-da-nuvem/)

Laboratório realizado como parte da formação em Computação em Nuvem AWS.
