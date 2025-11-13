📧 Microserviço de E-mail com Spring Boot
Este é um microserviço simples construído em Java com Spring Boot, projetado para atuar como um serviço centralizado de envio de e-mails.

O serviço expõe uma API RESTful que recebe uma solicitação de e-mail (destinatário, assunto, corpo, etc.), tenta enviá-la usando o Spring Mail e, em seguida, salva o status da transação (seja SENT ou ERROR) em um banco de dados.

✨ Funcionalidades
API REST: Um endpoint simples para solicitar o envio de e-mails.

Envio de E-mail: Utiliza o JavaMailSender (Spring Mail) para lidar com o envio.

Persistência: Salva um registro de cada tentativa de envio em um banco de dados usando Spring Data JPA.

Tratamento de Erros: Captura exceções de envio (como falhas de autenticação) e atualiza o status do e-mail para ERROR no banco.

🛠️ Tecnologias Utilizadas
Java 17+

Spring Boot

Spring Data JPA (Para persistência de dados)

Spring Mail (Para envio de e-mail)

Lombok (Para reduzir código boilerplate)

Maven (Gerenciador de dependências)

Banco de Dados (Ex: H2, PostgreSQL, MySQL)

🚀 Como Executar
1. Pré-requisitos
JDK 17 ou superior

Maven 3.2+

Um servidor de banco de dados (como PostgreSQL) ou um banco em memória (como H2).

2. Clone o Repositório
Bash

git clone https://github.com/seu-usuario/seu-repositorio.git
cd seu-repositorio
3. Configuração do application.properties
Este é o passo mais importante. Você precisa configurar o acesso ao seu servidor de e-mail e ao seu banco de dados.

Crie um arquivo application.properties dentro de src/main/resources/.

⚠️ Configuração de E-mail (Exemplo com Gmail)
NUNCA use sua senha normal do Google. Você deve gerar uma "Senha de App" específica.

Vá para a Segurança da sua Conta Google.

Ative a Verificação em duas etapas.

Na mesma página, vá para "Senhas de app".

Gere uma nova senha para "E-mail" em "Outro (nome personalizado...)".

Use a senha de 16 letras gerada abaixo.

Properties

# ===============================================
# CONFIGURAÇÃO DO SERVIDOR DE E-MAIL (Ex: Gmail)
# ===============================================
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=seu-email-aqui@gmail.com
# COLOQUE A SENHA DE APP DE 16 LETRAS GERADA AQUI
spring.mail.password=suasenhaappde16letras 

spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true

# ===============================================
# CONFIGURAÇÃO DO BANCO DE DADOS (Ex: PostgreSQL)
# ===============================================
spring.datasource.url=jdbc:postgresql://localhost:5432/nome_do_seu_banco
spring.datasource.username=seu_usuario_postgres
spring.datasource.password=sua_senha_postgres

spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
4. Execute a Aplicação
Bash

mvn spring-boot:run
A aplicação estará disponível em http://localhost:8080.

Usage (API)
Para enviar um e-mail, faça uma requisição POST para o endpoint de envio.

Endpoint: POST /sending-email

Body (JSON):

JSON

{
    "ownerRef": "NomeDoRemetenteOuApp",
    "emailFrom": "email-de-origem@gmail.com",
    "emailTo": "email-de-destino@exemplo.com",
    "subject": "Assunto do E-mail",
    "text": "Este é o corpo de texto do e-mail."
}
Exemplo de Resposta (Sucesso)
O serviço responderá com o objeto EmailModel que foi salvo no banco de dados, incluindo o status SENT.

JSON

{
    "emailId": 1,
    "ownerRef": "NomeDoRemetenteOuApp",
    "emailFrom": "email-de-origem@gmail.com",
    "emailTo": "email-de-destino@exemplo.com",
    "subject": "Assunto do E-mail",
    "text": "Este é o corpo de texto do e-mail.",
    "sendDateEmail": "2025-11-13T01:30:05.123456",
    "statusEmail": "SENT"
}
Exemplo de Resposta (Erro)
Se o envio falhar (ex: e-mail de destino não existe), o status será ERROR.

JSON

{
    "emailId": 2,
    "ownerRef": "NomeDoRemetenteOuApp",
    "emailFrom": "email-de-origem@gmail.com",
    "emailTo": "email-invalido@exemplo.com",
    "subject": "Teste de Falha",
    "text": "Este e-mail vai falhar.",
    "sendDateEmail": "2025-11-13T01:32:15.654321",
    "statusEmail": "ERROR"
}
