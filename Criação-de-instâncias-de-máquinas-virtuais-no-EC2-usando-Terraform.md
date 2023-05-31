# Criação de instâncias de máquinas virtuais no EC2 usando Terraform

## Introdução

Terraform é uma ferramenta de infraestrutura como código (IaC) desenvolvida pela HashiCorp, que permite gerenciar, provisionar e atualizar recursos de infraestrutura em nuvens públicas, privadas e híbridas. Nesse roteiro serão abordados os conceitos básicos do Terraform e como começar a usá-lo para provisonar instâncias EC2 na AWS.

## Instalação do Terraform

Antes de começar, você deve instalar o Terraform em seu computador. 

```
sudo apt install terraform
```

Ou siga as instruções oficiais para instalar o Terraform no seu sistema operacional: [https://www.terraform.io/downloads.html](https://www.terraform.io/downloads.html)

## Configuração do ambiente

### Configurar as credenciais de acesso AWS

Configurar AWS CLI usando as credencias disponibilizadas no ambiente do [AWS Academy](https://www.awsacademy.com/LMS_Login).

```
sudo apt-get install awscli
aws configure
```

Aternativamente, pode-se configurar através de variáveis de ambiente no terminal:
```
export AWS_ACCESS_KEY_ID="my-access-key"
export AWS_SECRET_ACCESS_KEY="my-secret-key"
export AWS_SESSION_TOKEN="my-session-token"
export AWS_REGION="us-east-1"
```

Para começar, crie uma pasta para armazenar seus arquivos de configuração do Terraform. Neste exemplo, criaremos uma pasta chamada "projeto_terraform":

### Criar repositório de projeto

```
mkdir projeto_terraform
cd projeto_terraform
```

Iniciar repostório Git para versionar a infraestrutura:
```
git init
```

## Criando um arquivo de configuração Terraform

Os arquivos de configuração do Terraform têm a extensão ".tf". Crie um arquivo chamado "main.tf" com o seguinte conteúdo:

```
provider "aws" {
  region = "us-east-1"
}

resource "aws_key_pair" "tf-key-pair" {
  key_name = "tf-key-pair"
  public_key = tls_private_key.rsa.public_key_openssh
}

resource "tls_private_key" "rsa" {
  algorithm = "RSA"
  rsa_bits  = 4096
}

resource "local_file" "tf-key" {
  content  = tls_private_key.rsa.private_key_pem
  filename = "tf-key-pair.pem"
}

resource "aws_instance" "example" {
  ami           = "ami-007855ac798b5175e" # Ubuntu 22.04 LTS
  instance_type = "t2.micro"
  key_name = "tf-key-pair"

  tags = {
    Name = "terraform-example-instance"
  }
}
```

Neste exemplo, estamos usando o provedor AWS (Amazon Web Services) e criando uma instância EC2 (Elastic Compute Cloud) na região "us-east-1" com o tipo "t2.micro".
 
## Inicializando o Terraform

No diretório do projeto, execute o seguinte comando para inicializar o Terraform:

```
terraform init
```

Este comando baixa o provedor necessário (neste caso, o provedor AWS) e cria um diretório chamado ".terraform".

## Verificando a configuração do Terraform

A qualquer momento você pode validar o conteúdo dos arquivos de descrição da infraestrutura utilizando o comando `terraform validate`.

```
terraform validate
```

Depois validado, pode-se commitar o arquivo no repositório Git:
```
git add main.tf
git commit -m "Initial commit"
```

Antes de aplicar as mudanças, você pode verificar o plano de execução do Terraform com o comando `terraform plan`. Isso exibirá as mudanças que serão feitas na sua infraestrutura:

```
terraform plan
```

## Aplicando a configuração do Terraform

Para aplicar as mudanças, execute o comando `terraform apply`. Este comando criará a instância EC2 na sua conta AWS:

```
terraform apply
```

Confirme a ação digitando "yes" quando solicitado.

Verificar os arquivos que foram criados no diretório local:
```
ls -la
```

## Verificando os recursos criados

Você pode verificar os recursos criados no console AWS ou executando o seguinte comando:

```
terraform show
```

Será criado um arquivo `tf-key-pair.pem` no diretório local. Você pode utilizá-lo para conectar na VM criada da seguinte forma:
```
ssh -i tf-key-pair.pem ubuntu@public_ip
```

Substituia public_ip pelo IP publico da VM. Para obter o endereço IP publico da VM criada, utilize o comando:
```
terraform show | grep public_ip
```

## Destruindo a infraestrutura criada

Para destruir os recursos criados, execute o comando `terraform destroy`. Isso excluirá a instância EC2 e quaisquer outros recursos criados:

```
terraform destroy
```

Confirme a ação digitando "yes" quando solicitado.
