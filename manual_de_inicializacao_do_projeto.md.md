# 🛠️ Manual de Inicialização do Projeto — ProfessionalSphere

Este documento descreve passo a passo como configurar o ambiente de desenvolvimento do **ProfessionalSphere**, garantindo que novos desenvolvedores consigam rodar o projeto localmente ou em um servidor de teste.

---

## 1. Pré-requisitos

- Sistema: Linux (Ubuntu/Debian) ou WSL2 no Windows  
- Docker e Docker Compose instalados  
- Git instalado  
- Acesso ao terminal com permissões de sudo  
- Conexão com a internet  

---

## 2. Configuração do Node.js via NVM

O projeto utiliza **Node.js v20**. Execute:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.8/install.sh | bash
source ~/.bashrc
nvm install 20
nvm use 20
nvm alias default 20
node -v   # Deve exibir v20.x.x
npm -v    # Deve exibir versão compatível
```
## 3. Clonando o repositório

```git clone git@github.com:nandosilveiradev/professionalsphere.git
cd professionalsphere```

## 4. Configuração do Git

git config --global user.name "Fernando"
git config --global user.email "fernandosilveiradev@gmail.com"
git config --global --list

## 5. Estrutura de Pastas

professionalsphere/
├─ app/                 # Next.js App
├─ docker/              # Dockerfile e scripts
├─ nginx/               # Configuração Nginx Proxy Manager
├─ postgresql/          # Dados locais do PostgreSQL
├─ docker-compose.yml   # Configuração dos serviços
├─ .env                 # Variáveis de ambiente reais
├─ .env_example         # Exemplo de variáveis de ambiente
├─ README.md
├─ .gitignore

## 6. Variáveis de ambiente

Crie um arquivo .env_example na raiz do projeto como referência:

### Ambiente
NODE_ENV=development
APP_PORT=3000

### PostgreSQL
POSTGRES_USER=ps_user
POSTGRES_PASSWORD=ps_pass
POSTGRES_DB=professionalsphere
POSTGRES_HOST=db
POSTGRES_PORT=5432

DATABASE_URL=postgresql://ps_user:ps_pass@db:5432/professionalsphere

# URLs públicas
NEXT_PUBLIC_APP_URL=https://professionalsphere.duckdns.org
NEXTAUTH_URL=https://professionalsphere.duckdns.org
NODE_ENV=production

    ⚠️ Nunca versionar arquivos .env reais. Este arquivo serve apenas como referência.

## 7. Configuração do Docker

Certifique-se de que docker-compose.yml e Dockerfile estão na pasta correta.

Build e startup do projeto:

docker compose down -v
docker compose up -d --build
docker ps

    Verifique se os containers estão ativos:

        ps_app → Next.js

        ps_db → PostgreSQL

        ps_proxy → Nginx Proxy Manager

## 8. Configuração do Nginx Proxy Manager

    Acesse a interface web (geralmente http://<IP_LOCAL>:81)

    Configure um Proxy Host:

        Hostname: professionalsphere.duckdns.org

        Forward Hostname / IP: app

        Forward Port: 3000

        SSL: Gere ou selecione o certificado Let's Encrypt

    Certifique-se de que as portas externas 80, 81, 443 e 3000 estão redirecionadas no roteador e liberadas no firewall.

9. Verificando o projeto

    Acesse https://professionalsphere.duckdns.org/ em um navegador.

    O Next.js deve estar rodando e respondendo.

    Teste o acesso via internet pública para confirmar.

10. Commit da infraestrutura

git add .
git commit -m "Commit da infraestrutura e configuração inicial do projeto"
git push origin main

11. Considerações Finais

    O arquivo .gitignore já ignora:

        Node modules, builds, logs

        Dados locais do PostgreSQL e Nginx

        IDEs (.vscode, .idea)

        Arquivos de ambiente reais (.env)

    Esse manual garante que qualquer novo desenvolvedor consiga rodar o projeto do zero no mesmo estado que está funcionando no servidor de teste.