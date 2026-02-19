### Arquitetura de Segurança

Visão Geral

A segurança da GestaoLaFemme API é implementada através de múltiplas camadas técnicas que garantem confidencialidade, integridade e controle de acesso.

A proteção é aplicada nos seguintes níveis:

- Transporte (HTTPS)
- Autenticação
- Armazenamento de credenciais
- Validação de entrada
- Acesso ao banco de dados
- Controle de execução
- Proteção contra exploração
- Controle de headers HTTP
- Isolamento estrutural

O sistema segue o modelo Defense in Depth.

Segurança de Transporte (HTTPS)

Toda comunicação com a API é realizada exclusivamente através de HTTPS.

Isso garante:

- Criptografia de dados em trânsito
- Proteção contra Man-in-the-Middle (MITM)
- Integridade da comunicação
- Confidencialidade de credenciais e tokens

A API rejeita conexões não seguras em ambientes de produção.

Headers de Segurança HTTP

X-Content-Type-Options

X-Content-Type-Options: nosniff

Previne MIME sniffing e impede interpretação incorreta de conteúdo.

X-Frame-Options

X-Frame-Options: DENY

Impede que a API seja carregada em iframes e protege contra Clickjacking.

Strict-Transport-Security (HSTS)

Strict-Transport-Security: max-age=31536000; includeSubDomains

Força uso exclusivo de HTTPS e impede downgrade attacks.

Armazenamento Seguro de Senhas

As senhas nunca são armazenadas em texto puro.

A API utiliza Argon2id.

Características:

- Algoritmo moderno e resistente a ataques de força bruta
- Proteção contra ataques com GPU e ASIC
- Uso automático de salt
- Memory-hard hashing

Fluxo:

Senha original → Argon2id → Hash seguro armazenado

Verificação de Senha

Senha fornecida → Argon2 Verify → Comparação segura

Proteção contra timing attacks.

Proteção de Credenciais

Credenciais nunca são:

- Logadas
- Expostas em responses
- Armazenadas em formato reversível

Autenticação

A autenticação é baseada em tokens com expiração.

Características:

- Validação em cada requisição
- Tokens inválidos são rejeitados imediatamente
- Nenhum acesso é permitido sem autenticação válida

Validação Estrutural de Entrada

Toda entrada é validada antes de qualquer processamento.

Inclui:

- Tipo
- Tamanho
- Formato
- Estrutura
- Campos obrigatórios

Proteção contra SQL Injection

A API utiliza:

- Queries parametrizadas
- Binding seguro de parâmetros
- Nenhuma concatenação manual de SQL

Isolamento entre Camadas

Separação clara entre:

- Controllers
- Services
- Domain
- Infrastructure

Controle de Exposição de Dados

A API nunca expõe:

- Hashes
- Estrutura interna
- Informações sensíveis

Controle de Erros

Mensagens de erro não expõem:

- Stack traces
- Queries internas
- Informações sensíveis

