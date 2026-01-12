1 - Inicializar o projeto

nest new project-name

2 - Deletar todos os arquivos de testes com jest

3 - Configurar o .eslintignore

4 - Setup do Docker Compose
1 - criar o arquivo docker-compose.yml
2 - adicionar:

    ```
    version: '3.8'

    services:
    postgres:
        container_name: nest-clean-pg
        image: postgres
        ports:
        - 5432:5432
        environment:
        POSTGRES_USER: postgres
        POSTGRES_PASSWORD: docker
        POSTGRES_DB: nest-clean
        volumes:
        - ./data/pg:/data/postgres
    ```
    3 -  rodar o comando: docker-compose up -d
    4 - docker ps

5 - Setup do Prisma

- Instalar o prisma pnpm i prisma -D
- Instalar o @prisma/client: pnpm i @prisma/client
- Executar pnpm primsa init
- Configurar o schema.prisma
- Configurar o DATABASE_URL = DATABASE_URL="postgresql://postgres:docker@localhost:5432/nest-clean?schema=public" onde DATABASE_URL="postgresql://USER:PASSWORD@HOST:PORT/DATABASE?schema=SCHEMA"
- Executar: pnpm prisma migrate dev / npx prisma migrate dev --name init
- Executar o prisma adapter pnpm install @prisma/adapter-pg
- Executar o npx prisma generate

6 - Configurar o prisma service

7 - Configurar o rest client(Para saber todas as requisições que existem)

8 - Configurar o nest config

9 - Configurar autenticação JWT
instalar: pnpm i @nestjs/passport @nestjs/jwt

passport: automatiza fluxo de autentição que são comuns em aplicações web

10 - Gerar token JWT

- openssl genpkey -algorithm RSA -out private_key.pem -pkeyopt rsa_keygen_bits:2048
- openssl rsa -pubout -in private_key.pem -out public_key.pem

- Generate rsa256 private and public keys on macos
- Gerar a chave privada (RSA 2048 bits): openssl genpkey -algorithm RSA -out private_key.pem -pkeyopt rsa_keygen_bits:2048
- Gerar a chave pública a partir da privada: openssl rsa -pubout -in private_key.pem -out public_key.pem
- Converter o conteúdo do arquivo para base64
- base64 -i private_key.pem -o private_key-base64.txt

11 - Protegendo rotas com Guards
- Instalar o passport-jwt:
- pnpm i passport-jwt
- pnpm i @types/passport-jwt -D

12 - Configurando Vitest com SWC

- pnpm i vitest unplugin-swc @swc/core @vitest/coverage-v8 -D
- pnpm i vite-tsconfig-paths -D
- Configurar o vitest.config.mts e vitest.config.e2e.mts
- Configurar package.json

- https://github.com/microsoft/TypeScript/wiki/Node-Target-Mapping (Node Target Mapping)

13 - Configurar banco de dados isolados nos testes
- Configurar setup-e2e
- instalar: pnpm i supertest -D
- instalar: pnpm i @types/supertest -D
- REPO: (https://github.com/matheushdmoreira/ignite-nodejs-05-nest-clean)

14 - Adicionar DDD
- pnpm i -D @faker-js/faker
- pnpm i dayjs

15 - Criar Infra tudo que é especifico da camada externa

16 - Após alterar o schema.prisma rodar: 
- pnpm prisma migrate dev