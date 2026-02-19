# 🛡️ Arquitetura de Segurança

A segurança da **GestaoLaFemme API** é fundamentada no modelo **Defense in Depth** (Defesa em Profundidade), implementando camadas redundantes de proteção para garantir a confidencialidade, integridade e disponibilidade dos dados.

---

## 1. Segurança de Transporte (Network)
Toda a comunicação com a API é realizada obrigatoriamente através de túneis criptografados.

* **HTTPS Exclusivo:** Rejeição de qualquer conexão `HTTP` em ambiente de produção.
* **HSTS (Strict-Transport-Security):** Implementação de `max-age=31536000; includeSubDomains`, mitigando ataques de *downgrade* e garantindo o uso de TLS.
* **Criptografia em Trânsito:** Proteção contra interceptações (*Man-in-the-Middle*).

## 2. Hardening de Headers HTTP
Configurações de cabeçalhos para mitigar vetores de ataque comuns baseados no navegador:

| Header | Valor | Propósito |
| :--- | :--- | :--- |
| `X-Content-Type-Options` | `nosniff` | Previne *MIME sniffing* e interpretação incorreta de conteúdo. |
| `X-Frame-Options` | `DENY` | Impede que a API seja carregada em iframes (proteção contra *Clickjacking*). |
| `X-XSS-Protection` | `1; mode=block` | Filtro adicional contra ataques de *Cross-Site Scripting*. |

## 3. Gestão de Identidade e Credenciais
O sistema adota os padrões mais rigorosos da indústria para o tratamento de segredos.

### 🔐 Armazenamento Seguro de Senhas (Argon2id)
Não armazenamos senhas em texto puro. Utilizamos o algoritmo **Argon2id**, vencedor da *Password Hashing Competition*.
* **Resistência:** Proteção nativa contra ataques de força bruta, GPU e ASIC.
* **Memory-hard:** Dificulta a paralelização de ataques em larga escala.
* **Workflow:** `Senha Original` → `Argon2id + Salt` → `Hash Seguro`.

### 🔑 Autenticação e Autorização
* **Tokens com Expiração:** Validação rigorosa em cada requisição.
* **Proteção contra Timing Attacks:** Comparação de credenciais em tempo constante para evitar vazamento de informações por latência.
* **Sanitização de Respostas:** Credenciais e hashes nunca são registrados em logs ou expostos em payloads de resposta.

## 4. Validação de Dados e Persistência
Proteção contra injeções e corrupção de dados através de validação estrutural.

* **Prevenção contra SQL Injection:** Uso mandatório de **Queries Parametrizadas** e *Binding* seguro de parâmetros. Concatenação manual de SQL é estritamente proibida.
* **Validação Estrutural:** Toda entrada de dados é verificada quanto ao tipo, tamanho, formato e campos obrigatórios antes do processamento.
* **Princípio do Privilégio Mínimo:** O acesso ao banco de dados é restrito apenas às operações necessárias para a execução da rotina.

## 5. Isolamento e Tratamento de Exceções
A arquitetura garante que falhas internas não exponham a infraestrutura.

* **Isolamento de Camadas:** Separação clara entre *Controllers*, *Services*, *Domain* e *Infrastructure*.
* **Gestão de Erros Protegida:** Mensagens de erro em produção são genéricas. *Stack traces*, queries internas e detalhes de infraestrutura são omitidos para o cliente e registrados apenas em ambiente de monitoramento seguro.